# Push, recover from partial publication and clean up

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §6.3, §8 · [ADR-0004](../docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md) · [ADR-0006](../docs/adr/0006-validation-evidence-and-finalization-policy.md)

## What to build

With the user's permission, a Leader publishes the approved commit to a remote and removes resources the Run no longer needs. If something fails partway, the Run reports what succeeded and continues only with what is left. Cleanup never deletes unfinished or unmerged work.

## Acceptance criteria

**Push**

- [ ] Pushing needs its own user permission and an approved remote and branch. Permission to merge does not imply permission to push.
- [ ] The remote is fetched first. If the remote target can't fast-forward to the approved commit, nothing is pushed and `catch_up_required` is returned with the target-movement approval request. This is checked before the local target is updated.
- [ ] The approved commit is pushed without rewriting history, only after the local update succeeded or the local target is verified as equal. The remote tip is then verified.
- [ ] Expected and actual local and remote commits are recorded as separate steps.
- [ ] If the local update succeeds and the push fails, the response reports local success. A retry runs only the pending push, and only if it is still authorized.
- [ ] If the remote result can't be verified, cleanup does not run and everything is kept for reconciliation.

- [ ] Bind authorization to resolved push destination identity, full ref, expected remote old SHA and approved new SHA. Record the remote baseline when push permission takes effect. Keep it across retries until the user approves a target movement. Never log credentials.
- [ ] Compare the fetched and actual push-time remote state with that baseline. A changed endpoint or unexpected tip, even if still fast-forward compatible, stops publication. A changed endpoint needs a new push approval. For a moved tip, return a pending target-movement approval as in ticket 14. Push with the ancestry check and explicit lease defined in ADR-0006, or refuse if the remote can't enforce it. Never use `--force`, a `+` refspec or a lease without an expected value.
- [ ] Race remote movement after approval, after fetch and after local update, including movement to a commit that is still an ancestor of the approved one. Test that a matching lease cannot push a non-descendant commit, and that creating an absent branch fails if the branch has since appeared at another commit. Test endpoint changes and a retry after lost acknowledgement. If the recorded push already reached the approved tip, verify and record success without resending. Preserve partial local success and skip cleanup on uncertainty.

**Cleanup**

- [ ] `cleanup_run`, `herdr-conductor cleanup`, the cleanup option in `finalize_run` and worktree removal in `close_worker` all use the same safety checks.
- [ ] Cleanup needs user permission, exclusive lifecycle Reservations and quiescent Workers.
- [ ] A worktree is removed only if it belongs to this Run and has no uncommitted or untracked work.
- [ ] Each branch is checked separately and deleted only if its commits are contained in the retained target branch.
- [ ] Dirty, unmerged, uncertain or unowned resources are kept, and the response gives the reason for each.
- [ ] A newer Run that reuses a name or path is never affected.
- [ ] Run records and evidence remain after cleanup.
- [ ] Interrupting and retrying cleanup is safe.

**Verification**

- [ ] Tests push to a local bare remote and inject failures before push, after push and before verification, and during cleanup.
- [ ] Tests cover catch-up followed by new validation and review, and attempts to clean dirty and unmerged branches.

## Blocked by

- `14-review-and-finalize-to-a-local-target.md` — `Review independently and finalize to a local target branch`
