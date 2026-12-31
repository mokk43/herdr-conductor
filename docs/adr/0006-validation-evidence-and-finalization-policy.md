# Validation evidence and finalization policy

**Decision** · Capture a user-approved Run policy at creation. Pin the required validation steps and working directory, review requirements, allowed target and remote, and independent permissions for merge, push and cleanup. Default to no publication or cleanup. A Leader may request a permitted action. Only the user can widen permissions or record a scoped exception with a reason.

`herdr-conductor approve <run_id>` extends the takeover workflow with scoped policy amendments. Show the exact change, record reason and time, retain prior snapshots and recheck scope on use. Neither retries nor MCP arguments can expand authority.

## Evidence

- Record validation ID, Run, checkout identity and scope, commit and tree SHA, policy digest, command, working directory, start/end times, pre/post cleanliness, exit status and log path. Compute the digest from the resolved required commands, validation settings and relevant environment identifiers. Exclude secrets.
- Required validation runs the complete approved policy under exclusive access. Require a clean Primary Worktree and unchanged HEAD, index and tracked/untracked state through completion as observed at both ends. A missing command, skipped step or failed check cannot pass. Command overrides and Worker checks are exploratory.
- Record a fresh review against the exact integrated SHA with reviewer Profile, model family, author families, verdict and unresolved findings. Require a different family from the authors and zero unresolved non-trivial findings. Unknown family or missing review blocks publication unless explicitly waived by the user.
- Invalidate eligibility on revision, relevant policy or checkout drift. After catch-up or conflict resolution obtain fresh evidence. Keep historical records.
- Require a fresh read-only reviewer session without Run authorship. Derive the reviewed SHA from matching clean primary snapshots before and after the assignment. A stable dirty snapshot is exploratory. Save the verified result and digest outside Worker grants. Its JSON must include `verdict` and `findings` for publication review. Reject mismatched caller values, altered artifacts and non-approving verdicts. A waiver is a separate explicit decision and never converts invalid evidence into a pass.
- Reuse current required evidence. When missing or stale, execute authorized required checks within the existing exclusive Reservation and recheck all gates. Otherwise stop without changing refs.

## Publication

Under lifecycle and target reservations, recheck identity, cleanliness, integration ancestry, review, validation and authorization. Inspect local and freshly fetched remote refs when pushing. Require a fast-forward from every affected target to the approved commit. Refuse unexpected target changes until the user approves them as described below. Merge divergent history into the Run first and repeat verification.

Record the local target SHA when merge permission takes effect and the remote tip when push permission takes effect. That is at Run creation if policy already grants the permission, otherwise when the user approves it. Record an absent branch as absent.

If a target no longer matches its baseline, change no further refs and record a pending target-movement approval. Show the target, baseline and observed SHA. Approval makes the observed SHA the new baseline. Later movement needs another approval. A local target already equal to the approved commit needs neither an update nor an approval, and an interrupted recorded push follows the recovery rule below.

A compatible advance needs only this approval. Divergence also returns `catch_up_required`: merge the target into the Run branch, then obtain fresh validation and review. Approval and catch-up can happen in either order, and neither replaces the other.

Recheck every integrated source tip for ancestry in the approved HEAD. Report any missing Worker and SHA. Only a never-integrated tip may be excluded with a user-approved reason bound to the Worker and SHA. Retain its work. For unchecked-out targets require both ancestry and old-SHA compare-and-swap. An equal local tip needs no update.

Bind each push decision to the resolved destination identity, full ref, expected old remote SHA and approved new SHA. The approved new SHA is the revision named by `expected_head_sha` once every gate passes. Compare the fresh fetch with the expected old SHA.

Push in two steps. First verify that the expected old SHA is an ancestor of the approved commit. Then push that commit to the full ref with `--force-with-lease=<ref>:<expected-old-sha>`. For a remote branch recorded as absent, skip the ancestry check and use an empty expected value. Both parts are required. A plain push accepts a remote that moved to another compatible commit, and a lease alone permits a history rewrite. In this project a non-force push means one that never rewrites remote history, so this checked lease qualifies. Never use `--force`, a `+` refspec or a lease without an explicit expected value. Refuse if the remote cannot enforce the lease.

A changed destination identity stops publication and needs a new push approval. For an interrupted recorded push, verified equality with the intended new tip satisfies the pending effect without resending.

Record expected and actual refs separately for local update and non-force push. Verify remote success before any requested cleanup. If remote verification fails, preserve local progress and worktrees for reconciliation. Cleanup checks each branch independently for inclusion in the retained target and each checkout for uncommitted work. Preserve uncertain, dirty or unmerged resources and report why.

**Alternative considered** · A single validated SHA cannot distinguish a passing exploratory command from the required project checks.
