# Manage Runs from the Gum dashboard

> Source spec/ADR: [SPEC](../SPEC.md) §8, §10.3 (Phase 4)

## What to build

The user runs `herdr-conductor ui` to see all Runs, find the ones that need attention and act on them without remembering commands. The dashboard uses the same operations and safety checks as the CLI.

Adapt the interaction patterns from the legacy `agent-ticket-gum.py`. Don't bring over its fixed five-step pipeline or its state format.

## Acceptance criteria

- [ ] The dashboard groups Runs as running, interrupted or completed. It clearly marks those that need attention and shows live Worker counts and active Dispatches.
- [ ] Opening a Run shows its Leader, Workers, Dispatches, worktrees, Reservations, budgets and pending approvals.
- [ ] The user can view and follow logs, then return to the dashboard.
- [ ] The user can attach to any Leader or Worker pane, close a Worker pane, and resume, kill or clean up a Run.
- [ ] Pending approvals open the approval command from ticket 10, with the same confirmation and recorded reason.
- [ ] Actions with lasting effects show what will change and ask for confirmation. Refusals show the reason and safe next actions.
- [ ] Purging logs is limited to inactive Runs and lists what will be removed. It keeps the state and evidence needed to explain a published result, and never removes worktrees or branches.
- [ ] State that changes while a menu is open is checked again before an action runs.
- [ ] Missing `gum`, a stopped Herdr server, no Runs and one unreadable Run each show a useful message. One bad Run doesn't hide the others.
- [ ] Canceling a menu or pressing Ctrl-C never triggers an action or stops a Run.
- [ ] Automated tests cover the inventory, action availability and pane safety. The real dashboard is exercised in a terminal at normal and narrow widths, with a recording or screenshots attached.

- [ ] Show read-only completion manifests and preserve their artifacts during log purge. Distinguish full Worker capacity from Run-wide attention and show scoped refusals.

## Blocked by

- `21-take-over-and-resume-an-unattended-run.md` — `Take over and resume an unattended Run`
