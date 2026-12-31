# Cancel Dispatches, enforce deadlines and kill a Run

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §7.2, §7.3, §8 · [ADR-0004](../docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md) · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md)

## What to build

The Leader can stop one Dispatch, and overdue work is recognized. The user can stop a whole Run from the terminal even when its Leader is unresponsive. Stopping never discards work, and a checkout is not treated as free until the Worker is confirmed to have stopped.

## Acceptance criteria

**Cancellation and deadlines**

- [ ] `cancel_dispatch` moves active work through `cancelling` to `cancelled` once the stop is confirmed, or to `uncertain` if it can't be confirmed.
- [ ] A Dispatch that was prepared but not sent is cancelled without contacting the Worker.
- [ ] The response states whether the Reservation is still held. It is released only after quiescence is confirmed and the checkout state is recorded.
- [ ] Dispatch and blocked deadlines are absolute and survive reconnects. Without a connected controller, the next authorized observation applies any deadline that has passed.
- [ ] A `timed_out` Dispatch keeps its Reservation until it is cancelled or reconciled.
- [ ] A late result cannot change a terminal Attempt.
- [ ] Interrupting and retrying `cancel_dispatch` is safe at every point in the failure matrix. It never releases a Reservation early or stops a later assignment.

**Kill**

- [ ] `herdr-conductor kill` works without the Leader's cooperation. It saves a stopping state first, which blocks new work from being admitted.
- [ ] It refuses to run from inside any of the Run's own panes.
- [ ] Before closing a pane, it verifies that the pane belongs to this Run and its recorded checkout. A pane that fails the check is left open and reported.
- [ ] Worktrees, branches and Run artifacts are kept.
- [ ] Repeating or interrupting `kill` is safe, and the result reports anything that remains uncertain.
- [ ] Tests race cancellation, settlement, takeover and kill. One live test interrupts a working Codex Worker.

## Blocked by

- `08-reconcile-after-a-disconnect-and-retry-safely.md` — `Reconcile after a disconnect and retry safely`
