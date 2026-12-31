# Enforce execution limits and let the user amend policy

> Source spec/ADR: [SPEC](../SPEC.md) §3.1, §7.3 · [ADR-0006](../docs/adr/0006-validation-evidence-and-finalization-policy.md) · [ADR-0007](../docs/adr/0007-worker-trust-and-artifact-isolation.md)

## What to build

A Run stops taking on new work when it reaches its limits and asks for the user's attention. The user can then approve a change from the terminal, such as a higher limit, a proposed validation command or a permission to push. The Leader can request these changes but cannot grant them through MCP.

**Decision made with the user while planning:** approvals go through a `herdr-conductor` CLI command. The spec reserves these decisions for the user but does not name a mechanism, so this ticket also updates the spec. The command is a cooperative safeguard under ADR-0007. It is not a hard security boundary against a Leader with shell access.

## Acceptance criteria

**Limits**

- [ ] Every limit in SPEC §3.1 is checked under the controller lock before admission and again on reconciliation, except review rounds, which ticket 14 enforces.
- [ ] Workers and Dispatches are counted once each, attempts per assignment, and consecutive failures since the last success. Repeating a request with the same idempotency key does not use budget.
- [ ] The Run deadline is absolute and survives reconnects.
- [ ] Reaching a limit moves the Run to `needs_attention`. New assignments are refused with the limit named, while observation, reconciliation and safe stop still work.
- [ ] `get_run_status` shows used and remaining budgets.

**Approvals**

- [ ] A CLI command shows a Run's current policy and pending requests, and lets the user approve or reject each one with a reason.
- [ ] It covers limits, proposed validation commands, publication destinations, merge, push and cleanup permissions, and scoped review waivers.
- [ ] The command shows exactly what will change before asking for confirmation. It refuses to run without an interactive terminal or from inside one of the Run's panes.
- [ ] Each approval creates a new policy snapshot and records its scope, reason and time. Earlier snapshots are kept.
- [ ] No MCP argument, repository setting or retry can widen policy. A refused MCP request tells the Leader which approval the user needs to give.
- [ ] Raising an exhausted limit lets the Run accept new work again. It does not restart or retry any earlier work.
- [ ] The CLI section of the spec and ADR-0006 describe the approval command.

## Blocked by

- `09-cancel-dispatches-enforce-deadlines-and-kill-a-run.md` — `Cancel Dispatches, enforce deadlines and kill a Run`
