# Integrate a Worker's commit, including conflicts

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §6.2 · [ADR-0004](../docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md) · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md)

## What to build

A Leader merges a finished isolated Worker's exact commit into the Primary Worktree. If the merge conflicts, the Leader can have it resolved or abort it. An interrupted merge can be recovered without merging twice or losing work.

## Acceptance criteria

**Clean integration**

- [ ] `integrate_worker` reserves the Worker Worktree and Primary Worktree together. It needs both to be clean and quiescent, on the expected branches and in the same Git repository.
- [ ] The Worker's assignment must be complete and its branch tip must match `expected_head_sha`. Otherwise the request is refused with the reason.
- [ ] The merge uses `git merge --no-ff` with the pinned commit. Squash and cherry-pick are not offered.
- [ ] The integration record contains the Worker, source base and tip, the primary commit before and after, and author model families.
- [ ] Return the new primary commit and diff summary. Persist the revision transition so ticket 14 can verify invalidation against ticket 11 evidence. Refuse integration in `read_only` Runs.
- [ ] Integrating never removes the Worker, its worktree or its branch.

**Conflicts**

- [ ] A conflict is saved as `integration_conflict` with the affected paths, and both Reservations stay held.
- [ ] Observers can still inspect the Run. Only the designated resolver can write, whether that is the Leader or a dispatched Worker.
- [ ] Continue succeeds only when no conflicts remain and the merge commit has the recorded parents and expected ancestry.
- [ ] Abort succeeds only when the recorded starting point is verified as restored. Conductor never resets the checkout silently.

**Recovery**

- [ ] Failure injection covers interruption before, during and after the merge. Reconciliation identifies the real outcome, and a retry never merges twice.
- [ ] An ambiguous outcome is reported with evidence and must be resolved before a retry.
- [ ] Tests use real temporary Git repositories and cover two Workers integrated in sequence with and without conflicts.

## Blocked by

- `12-run-isolated-workers-in-parallel.md` — `Run isolated Workers in parallel`
