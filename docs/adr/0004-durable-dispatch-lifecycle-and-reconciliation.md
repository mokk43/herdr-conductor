# Durable Dispatch lifecycle and reconciliation

**Decision** · Persist intent before any external mutation. A disconnected MCP client cannot tell whether Herdr accepted a prompt. A local file update cannot commit atomically with a Herdr operation.

## Submission and recovery

1. Under the short controller lock, look up the caller's stable idempotency key. Scope it to the Run and operation, or to the canonical repository and operation for Run creation. Serialize creation through a repository index lock. Persist a normalized request digest, allocated IDs, expected resources, preconditions and reservations before releasing the lock. A matching retry returns the recorded operation and current state. Reject key reuse with different inputs.
2. Persist `submitting` before sending the pointer prompt. Include the Dispatch ID and attempt in the pointer and use a new output directory per attempt. Capture the Herdr session identity, transcript position and Git baseline first. Allow one outstanding assignment per Worker.
3. After the external call, compare the operation ID and state revision under lock before advancing state. Never hold this lock across RPCs, Git execution or polling. An interrupted submission or ambiguous acknowledgement becomes `uncertain`. No automatic replay.
4. On reconnect, reconcile recorded identities with Herdr session, pane and checkout, correlated prompt or result evidence, and actual Git refs and worktrees. An idle screen, changed transcript size or missing pane alone cannot prove rejection. Preserve reservations on disagreement and surface evidence for human resolution. A new attempt requires confirmed non-execution or confirmed termination and inspection of partial changes.

## Transitions

| Current | Next | Condition |
| --- | --- | --- |
| prepared | submitting, cancelled | Send intent recorded or withdrawn before send |
| submitting, uncertain | running, failed, uncertain | Correlated acceptance, confirmed rejection, or insufficient evidence |
| running | blocked, settling, uncertain | Live intervention prompt, idle candidate, or lost identity |
| blocked | running, settling | Intervention resolved or Worker settled |
| settling | running, completed, reported_blocked, failed | Activity resumed, verified READY, verified BLOCKED, or invalid evidence after grace |
| Any possibly active state | timed_out, cancelling | Deadline elapsed or stop requested |
| timed_out | cancelling, uncertain | Begin cancellation or require reconciliation |
| cancelling | cancelled, uncertain | Confirmed stop or ambiguous outcome |

Terminal attempts are immutable. `reported_blocked` means the assignment ended without success. Live `blocked` remains resumable. Release reservations only after confirmed quiescence and recording the checkout state. Quarantine unexpected changes until explicitly reconciled. A wait heartbeat changes neither the deadline nor ownership. Without a connected controller the next observation enforces elapsed deadlines. A strict wall-clock stop requires a live supervisor.

## Other operations

Apply the same intent protocol to creation, launch, integration, target update, push, stop and cleanup. Record each external step separately. Recover by checking exact resource identities and expected before/after refs. Resume only proven pending steps. For example, if the target already advanced to the approved SHA and push failed, report local success and retry only an authorized pending push. Never infer a new authorization from a retry.

Use atomic state snapshots as the authority. Emit redacted events with stable operation and transition IDs for diagnosis. A missing or duplicated log entry cannot authorize replay.

**Alternative considered** · Blind retry improves availability at the cost of duplicate prompts and side effects. We accept an explicit intervention state instead.

Read-only completion atomically seals the verified manifest under the same intent and replay rules. Use the [failure-injection matrix](../../tickets/README.md#failure-injection-matrix) for recovery tests.
