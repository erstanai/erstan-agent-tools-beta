# Run lifecycle

## Launch

- `run_agent` starts a published Agent asynchronously.
- Select a lane from `list_agents`; multi-lane Agents require an explicit lane.
- Chat lanes require a message. Structured lanes use their advertised input
  schema.
- Attachments are top-level run arguments and require a name, MIME type, and
  base64 content or an existing Erstan storage key. Local file paths are not
  server-readable. The complete request is limited to 25 MB.
- Reuse the same idempotency key for the same logical launch attempt.

## Skill snapshots

On snapshot-capable deployments, newly admitted runs capture exact immutable
Skill versions. Those runs and their continuations retain the selected packages
after a later Skill save or publication. Do not restart a run just to refresh a
Skill without a new-run request; a restart can repeat external effects. Draft
Skill selections belong only to an explicitly authorized builder preview, not
ordinary `run_agent` business input. For legacy runs without snapshot evidence,
report the limitation instead of assuming the latest Skill package was used.

## Poll and wait

`get_run` is authoritative for lifecycle state. A waiting run may expose a
`pendingInteraction` with a single-use opaque `interactionId`.

- `reply_to_run` answers a current user-input interaction.
- `decide_run_approval` approves or rejects a current approval interaction.
- A later wait has a different interaction ID. Re-read after conflicts or
  status changes.
- A retained/claimed continuation is not permission to submit again.
- Actionability is the top-level `interruptDisposition` returned by `get_run`.
  Submit only when it is exactly `actionable` and `pendingInteraction` is
  present.
- When the user asks to stop a run, use `cancel_run` on its originating
  connection if the tool is available. A `cancelling` response acknowledges
  the request. Poll `get_run` until terminal. On older servers, use the
  cancellation control in Erstan.

## Follow-up turns

A run belongs to one conversation thread; `continue_run` sends the next user
message after the run reaches a terminal status.

- Always poll `get_run` with the run ID **returned by `continue_run`**. A
  completed chat run of an interactive Agent usually continues under the same
  ID with full conversation context. Failed or cancelled chat runs fork a new
  run ID on the same thread. Agents that use post-run continuation
  (non-interactive Agents and graphs with dedicated human-input nodes) fork
  the conversational post-run shell — it answers with the source run's tool
  and Skill capabilities but does not re-execute the authored graph; use it
  for questions and light follow-up work about the run, and start a new
  `run_agent` run when the full graph must run again. Completed structured
  runs of such Agents accept post-run questions this way too.
- Waiting runs keep their exact interaction contract: answer with
  `reply_to_run` or decide with `decide_run_approval`. Never use
  `continue_run` to answer a wait.
- `run_still_active` means a turn is already executing — poll and retry after
  it completes. `run_not_continuable` is durable for that run (draft tests
  and structured runs of interactive Agents); start a new `run_agent` run.
- Reuse one `idempotencyKey` per logical turn so a retry cannot double-send
  the message; a retried key rejoins the same turn and run ID.

## Durable evidence

Use `get_run_trace` for execution mechanism:

1. Request bounded pages and follow each opaque next cursor.
2. Stop on a missing, unchanged, or repeated cursor.
3. Preserve chronological sequence and occurrence identity.
4. Pair each tool call with its result using the persisted call identity.
5. Reconcile one durable terminal event with `get_run`.

For a material write, destination-system readback is stronger evidence than a
tool response. Treat an in-doubt effect as unknown until reconciled.
