# Dual worktree isolation with a single-writer guard

A Run owns one Primary Worktree, and each Worker runs in either `shared` mode (on the Primary Worktree) or `isolated` mode (in a temporary Worker Worktree branched from the Primary Worktree tip). To prevent concurrent edits from corrupting a shared directory without paying worktree setup overhead for serial handoffs, the control plane enforces a single-writer guard on `shared` write Dispatches and rejects conflicting concurrent writes until the Leader switches to `isolated` mode.

## Considered Options

- **Always-isolated worktrees**: every write Worker gets its own worktree, even for serial review-and-fix steps, adding dependency setup and merge friction on large repos.
- **Single worktree only**: disallows parallel code-writing Workers inside a Run, forcing users to split work into separate Runs manually.

## Consequences

- Serial handoffs (implement → review/fix → verify) and read-only Dispatches incur zero extra worktree creation cost.
- Parallel write fan-out requires an explicit integration step to merge each Worker Worktree branch back into the Primary Worktree before cleanup.

ADR-0005 extends the guard to exclusive operations and shared readers. ADR-0006 governs publication after merge-only integration.
