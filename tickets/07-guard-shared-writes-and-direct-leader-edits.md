# Guard shared writes and direct Leader edits

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §6.1 · [ADR-0002](../docs/adr/0002-dual-worktree-isolation-with-single-writer-guard.md) · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md)

## What to build

A Leader can dispatch code-writing work on the Primary Worktree or edit it directly, one writer at a time. Readers and writers cannot overlap. Serial handoffs such as implement, review and fix work on the same checkout without creating extra worktrees.

## Acceptance criteria

- [ ] A shared write Dispatch takes an exclusive Reservation on the Primary Worktree. A second writer is refused with the blocking operation ID and a suggestion to use `isolated` mode.
- [ ] Readers are refused while an exclusive Reservation exists, and writers are refused while readers are active.
- [ ] All Reservations an operation needs are taken together under the controller lock. A conflict leaves none of them behind.
- [ ] Reservations survive the death of the MCP process. Reclaiming a dead controller lock never clears them.
- [ ] `reserve_primary` lets the Leader edit directly. `release_primary` records the checkout before and after and returns the resulting changes.
- [ ] Shared writers may not commit by default. An unexpected commit fails the Attempt. `allow_commit=true` permits commits for that Dispatch only.
- [ ] After a write settles, Conductor records the actual changed files and HEAD independently of the Worker's report, then releases the Reservation.
- [ ] A changed branch, wrong checkout identity or other unexpected change fails the Attempt and quarantines the checkout. New writes are refused until it is explicitly reconciled.
- [ ] The same Worker can receive a follow-up fix when its grants allow it. If its grants can't be changed safely, the response asks for a fresh Worker.
- [ ] Tests use real temporary Git repositories and race readers, writers and Leader reservations.

- [ ] `read_only` Runs reject write Dispatches, commit permission and direct edit Reservations, including after takeover.

## Blocked by

- `06-dispatch-a-read-only-task-and-collect-a-verified-result.md` — `Dispatch a read-only task and collect a verified result`
