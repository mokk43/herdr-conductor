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
- [ ] A new revision makes the review ineligible. The review round limit is enforced and leads to `needs_attention`.

**Finalization**

- [ ] `finalize_run` takes exclusive Run lifecycle and target branch Reservations. All Workers must be quiescent.
- [ ] It refuses to proceed unless the Primary Worktree is clean, HEAD matches `expected_head_sha`, no operation is unresolved, and validation, review and user permission are all current.
- [ ] A Worker sub-branch that has completed but unintegrated work is reported and blocks finalization until it is integrated or explicitly excluded.
- [ ] A checked-out target must be clean and is updated with `git merge --ff-only`. A target that isn't checked out is updated with a compare-and-swap against its expected old commit.
- [ ] Two Runs targeting the same branch are serialized through a target lock shared across Runs.
- [ ] If the target has diverged, the response is `catch_up_required` and the target is unchanged. After the Leader merges the target into the Run branch, new validation and review are required.
- [ ] Failure injection around the target update shows that a retry recognizes a completed update and does not repeat it.
- [ ] Tests reject stale reviews, same-family reviews, exploratory validation, a dirty target and a changed target.

## Blocked by

- `11-record-validation-evidence.md` — `Record validation evidence`
- `13-integrate-a-workers-commit.md` — `Integrate a Worker's commit, including conflicts`
