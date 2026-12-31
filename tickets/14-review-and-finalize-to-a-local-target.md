# Review independently and finalize to a local target branch

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §6.3, §7.3 · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md) · [ADR-0006](../docs/adr/0006-validation-evidence-and-finalization-policy.md)

## What to build

A Leader records a review by a Worker from a different model family, then asks Conductor to move the target branch to the approved commit. Conductor allows this only when the evidence, revision and user permissions all match. If the target branch has moved, the Leader catches up and verifies again.

Pushing and cleanup are covered in ticket 15. Until then, `finalize_run` must refuse those actions rather than ignore them.

## Acceptance criteria

**Review**

- [ ] `record_review` links a completed read-only review Dispatch to the exact revision reviewed, with verdict, findings, reviewer Profile, reviewer family and author families.
- [ ] A review is eligible only if the reviewer family differs from every author family and no non-trivial findings remain open. The response explains why a review is not eligible.
- [ ] An unknown author or reviewer family makes the review ineligible. Only a scoped waiver approved by the user can replace a missing or ineligible review.
- [ ] Direct Leader edits count as authorship by the Leader's model family. If that family isn't known, it is recorded as unknown.
- [ ] Finding counts by severity, validation outcomes and integration conflicts are linked by revision to the Dispatches that produced the work, as SPEC §7.3 requires.
- [ ] Invalidate review on revision change. Count review Dispatches at admission by the stable `review_change_id` from ticket 06 across fix revisions. Replays consume no rounds. At the cap refuse additional rounds for that change pending scoped approval, without blocking unrelated work or use of an eligible final round.

**Finalization**

- [ ] `finalize_run` takes exclusive Run lifecycle and target branch Reservations. All Workers must be quiescent.
- [ ] It refuses to proceed unless the Primary Worktree is clean, HEAD matches `expected_head_sha`, no operation is unresolved, and validation, review and user permission are all current.
- [ ] A Worker sub-branch that has completed but unintegrated work is reported and blocks finalization until it is integrated or explicitly excluded.
- [ ] A checked-out target must be clean and is updated with `git merge --ff-only`. A target that isn't checked out is updated with a compare-and-swap against its expected old commit.
- [ ] Two Runs targeting the same branch are serialized through a target lock shared across Runs.
- [ ] Record the local target baseline when merge permission takes effect, at Run creation or approval. If the target later moves, leave it unchanged and return a pending target-movement approval showing the baseline and observed SHA. Approval sets the new baseline, and further movement needs another approval.
- [ ] A compatible advance can finalize after that approval without catch-up. A target already equal to the approved commit needs neither.
- [ ] If the target has diverged, the response is `catch_up_required` and the target is unchanged. After the Leader merges the target into the Run branch, new validation and review are required, as well as the target-movement approval. Test both orders of approval and catch-up.
- [ ] Failure injection around the target update shows that a retry recognizes a completed update and does not repeat it.
- [ ] Tests reject stale reviews, same-family reviews, exploratory validation, a dirty target and a changed target.

**Evidence and publication regression tests**

- [ ] Derive the reviewed SHA from ticket 06 evidence. Require the same clean Primary Worktree and SHA at both ends, a fresh reviewer session with no Run authorship and a structured review result. Compare the requested verdict and findings with the saved artifact. Reject a dirty snapshot later cleaned at the same SHA, substituted results, SHA mismatch, reused context and a non-approving verdict.
- [ ] Verify ticket 13 integration makes ticket 11 evidence stale. Reuse current required evidence. If missing or stale, run authorized required checks under the existing exclusive Reservation without reacquiring it, then recheck all gates. Missing authorization, missing commands, failure or checkout drift leaves targets unchanged.
- [ ] Reject `read_only` publication. Recheck every integrated source tip against the pinned HEAD. Rewrite primary history to drop one tip, obtain fresh review and validation and verify refusal names the Worker and missing SHA. Exclusion requires a user-approved reason bound to a never-integrated Worker and tip. Preserve excluded work.
- [ ] Before updating either target form, verify expected old SHA and ancestry to the approved commit. Treat equality as success. For unchecked-out targets require both ancestry and old-SHA compare-and-swap. Test targets behind, ahead, equal, diverged and moved during the operation.

## Blocked by

- `11-record-validation-evidence.md` — `Record validation evidence`
- `13-integrate-a-workers-commit.md` — `Integrate a Worker's commit, including conflicts`
