# Validation evidence and finalization policy

**Decision** · Capture a user-approved Run policy at creation. Pin the required validation steps and working directory, review requirements, allowed target and remote, and independent permissions for merge, push and cleanup. Default to no publication or cleanup. A Leader may request a permitted action. Only the user can widen permissions or record a scoped exception with a reason.

## Evidence

- Record validation ID, Run, checkout identity and scope, commit and tree SHA, policy digest, command, working directory, start/end times, pre/post cleanliness, exit status and log path. Compute the digest from the resolved required commands, validation settings and relevant environment identifiers. Exclude secrets.
- Required validation runs the complete approved policy under exclusive access. Require a clean Primary Worktree and unchanged HEAD, index and tracked/untracked state through completion as observed at both ends. A missing command, skipped step or failed check cannot pass. Command overrides and Worker checks are exploratory.
- Record a fresh review against the exact integrated SHA with reviewer Profile, model family, author families, verdict and unresolved findings. Require a different family from the authors and zero unresolved non-trivial findings. Unknown family or missing review blocks publication unless explicitly waived by the user.
- Invalidate eligibility on revision, relevant policy or checkout drift. After catch-up or conflict resolution obtain fresh evidence. Keep historical records.

## Publication

Under lifecycle and target reservations, recheck identity, cleanliness, integration ancestry, review, validation and authorization. Inspect local and freshly fetched remote refs when pushing. Require a fast-forward from every affected target to the approved commit. Refuse unexpected target changes and ask for a new decision. Merge divergent history into the Run first and repeat verification.

Record expected and actual refs separately for local update and non-force push. Verify remote success before any requested cleanup. If remote verification fails, preserve local progress and worktrees for reconciliation. Cleanup checks each branch independently for inclusion in the retained target and each checkout for uncommitted work. Preserve uncertain, dirty or unmerged resources and report why.

**Alternative considered** · A single validated SHA cannot distinguish a passing exploratory command from the required project checks.
