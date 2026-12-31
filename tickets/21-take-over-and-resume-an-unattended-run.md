# Take over and resume an unattended Run

> Source spec/ADR: [SPEC](../SPEC.md) §1.1, §7.2, §8, §10.3 (Phase 4) · [ADR-0004](../docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md) · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md)

## What to build

The user can step into an unattended Run, work with it interactively and let it continue unattended later. They can also resume a Run after a crash, a kill or a reboot. Finished work is kept, and uncertain work is examined before anything new starts.

## Acceptance criteria

**Takeover**

- [ ] The user can attach to the unattended Leader and answer it directly without changing ownership.
- [ ] The user can direct another Leader to take over. The old Leader's requests are refused from then on, and its existing work and Reservations are kept.
- [ ] After takeover, the supervisor doesn't restart the old Leader or compete with the new one. It continues enforcing deadlines.

**Resume**

- [ ] `herdr-conductor run --resume <run_id>` continues a stopped or interrupted Run with the same policy, evidence and history.
- [ ] The unattended Leader's `leader_id` is stored with the Run. If that Leader still owns the Run, resume reclaims with the same identity and needs no approval. If another Leader owns it, resume needs the takeover approval.
- [ ] Resuming reconciles before any new assignment. Workers that are still running are recovered, not duplicated.
- [ ] A Run that already has a live supervisor or a Leader that is still running is not resumed. The response explains the safe options.
- [ ] Resuming doesn't raise limits, extend an expired deadline or grant new permissions. If the Run needs an approval, the response shows the command to use.
- [ ] Work that is uncertain or quarantined is shown and blocks only the operations it affects.
- [ ] A completed or cleaned-up Run is refused with a clear reason.

**End-to-end verification**

- [ ] Automated tests kill the supervisor, Leader and MCP process at different points, then resume. There are no duplicate prompts, merges or pushes.
- [ ] A live unattended Run with at least two isolated Workers is interrupted, taken over, resumed and completed.
- [ ] That Run also shows deadline enforcement, safe kill and cleanup of several worktrees. Evidence is recorded in this ticket.

- [ ] Use ticket 04 approval for an owned handoff. Resume preserves mode and deliverables. A completed read-only Run is inspectable and cannot be resumed.

## Blocked by

- `20-run-a-ticket-unattended.md` — `Run a ticket unattended`
