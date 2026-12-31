# Record validation evidence

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §6.3 · [ADR-0006](../docs/adr/0006-validation-evidence-and-finalization-policy.md)

## What to build

A Leader runs the project's approved checks and gets evidence tied to the exact revision tested. It can also run other commands for exploration, but those never count as the required checks.

## Acceptance criteria

- [ ] `run_validation` without a command runs every required step in the approved policy, in the approved working directory, and returns the fields listed in SPEC §5.1.
- [ ] Validation holds an exclusive Reservation on the checkout under test and follows the intent protocol.
- [ ] Required validation needs a clean Primary Worktree. HEAD, index, tracked files and untracked files must be unchanged from start to finish.
- [ ] A failed, skipped or missing step cannot pass. A Run with no approved command reports that required validation is missing.
- [ ] A custom command or a check run in a Worker's checkout is recorded as exploratory and never qualifies for publication.
- [ ] Each record contains the evidence listed in ADR-0006, including commit and tree SHA, policy digest, times, cleanliness, exit status and log path. Secrets are excluded.
- [ ] A new revision, relevant policy change or checkout drift makes earlier evidence ineligible. The historical record is kept.
- [ ] If the controller disconnects during validation, reconciliation never reports a pass that wasn't recorded, and the Reservation stays held until the command is confirmed to have ended.
- [ ] Responses include only a bounded output tail. Logs stay outside Worker write grants.
- [ ] Tests cover a validation command that edits files, one that commits, a failing step, and an exploratory command identical to the required one.

- [ ] Reject validation command execution in `read_only` Runs. Test integration with finalization in ticket 14.

## Blocked by

- `10-enforce-limits-and-let-the-user-amend-policy.md` — `Enforce execution limits and let the user amend policy`
