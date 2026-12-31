# Run isolated Workers in parallel

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §5.2, §6.1 · [ADR-0002](../docs/adr/0002-dual-worktree-isolation-with-single-writer-guard.md) · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md)

## What to build

A Leader sends code-writing work to two or more Workers at once. Each works on its own branch in its own Worker Worktree, and the Leader collects results as they finish.

## Acceptance criteria

- [ ] `spawn_worker` with `isolated` mode creates a Worker Worktree and a sub-branch of the Run branch from a recorded Primary Worktree commit, then launches the Worker there.
- [ ] The base commit is captured from a clean, committed Primary Worktree under a shared read Reservation. A dirty primary is refused.
- [ ] A stale base is refused unless the Leader explicitly selects an earlier committed revision.
- [ ] Isolated Dispatches take an exclusive Reservation on their own Worker Worktree only, so they can run beside each other and beside work on the Primary Worktree.
- [ ] The concurrent Worker limit is enforced when launches race.
- [ ] Waiting for any returns as soon as one Dispatch finishes or needs attention. Waiting for all returns when every Dispatch finishes, or earlier if one needs intervention or becomes uncertain.
- [ ] Isolated Workers may commit to their own sub-branch. Task instructions forbid pushing or touching target branches. If either is detected, the Attempt fails and is reported.
- [ ] Results include the exact branch tip, commits ahead of the base, changed files and whether the checkout is dirty.
- [ ] Creation, reconciliation, cancellation, deadlines and kill all work for isolated Workers. An interruption never creates a duplicate worktree or branch.
- [ ] Tests run two writers in parallel in a real temporary Git repository. One live run uses two Codex Workers.

- [ ] Refuse isolated writes in `read_only` Runs. With two slots, race three launches, dispatch to both admitted Workers and verify that closing one restores capacity without a policy change.

## Blocked by

- `10-enforce-limits-and-let-the-user-amend-policy.md` — `Enforce execution limits and let the user amend policy`
