# Enforce execution limits and let the user amend policy

> Source spec/ADR: [SPEC](../SPEC.md) §3.1, §6.4, §7.3 · [ADR-0006](../docs/adr/0006-validation-evidence-and-finalization-policy.md) · [ADR-0007](../docs/adr/0007-worker-trust-and-artifact-isolation.md)

## What to build

Read-only Runs finish by sealing verified deliverables without publication. The user can amend Run policy through the terminal. Capacity, assignment limits and Run-wide budgets have separate consequences. A Leader may request changes through MCP but cannot approve them.

Extend the interactive approval command from ticket 04. This is a cooperative safeguard under ADR-0007. A Leader with shell access is within the local trust model.

## Acceptance criteria

**Limits**

- [ ] Every limit in SPEC §3.1 is checked under the controller lock before admission and again on reconciliation, except review rounds, which ticket 14 enforces.
- [ ] Workers and Dispatches are counted once each, attempts per assignment, and consecutive failures since the last success. Repeating a request with the same idempotency key does not use budget.
- [ ] The Run deadline is absolute and survives reconnects.
- [ ] At `max_concurrent_workers` refuse only additional launches. Count pending and live slots atomically. Existing Workers can receive assignments. Reclaim capacity after confirmed close or failed launch, never on ambiguous loss.
- [ ] At `max_total_workers` refuse new Workers only. At `max_attempts_per_dispatch` refuse another Attempt for that assignment only. Require scoped approval for increases.
- [ ] Exhausted Dispatch or consecutive-failure budgets stop new assignments and set `needs_attention`. Run expiry also triggers the deadline protocol. Allow observation, authorized completion of settled work, reconciliation and safe stop.
- [ ] Tests fill all slots, dispatch to existing Workers, close one and launch another without approval. Test independent assignments after retry exhaustion and total launch limits after closing a Worker.
- [ ] `get_run_status` shows used and remaining budgets.

**Approvals**

- [ ] `herdr-conductor approve <run_id>` shows current policy and pending requests, and lets the user approve or reject each with a reason.
- [ ] It covers limits, proposed validation commands, publication destinations, merge, push and cleanup permissions, scoped review waivers, explicit exclusions of never-integrated Worker tips and target movement. Tickets 14 and 15 create the exclusion and movement requests.
- [ ] The command shows exactly what will change before asking for confirmation. It refuses to run without an interactive terminal or from inside one of the Run's panes.
- [ ] Each policy amendment creates a new policy snapshot and records its scope, reason and time. Earlier snapshots are kept.
- [ ] No MCP argument, repository setting or retry can widen policy. A refused MCP request tells the Leader which approval the user needs to give.
- [ ] Raising a limit clears only its own restriction after rechecking all other limits. No earlier work restarts automatically.
- [ ] The CLI section of the spec and ADR-0006 describe the approval command.

**Read-only completion (SPEC §6.4)**

- [ ] `complete_run` takes exclusive lifecycle access and verifies each required deliverable against its one current successful Attempt and artifact digest. Require a clean unchanged baseline, quiescence and no unresolved operations or quarantine.
- [ ] Atomically record `completed`, baseline and artifact manifest. Status and results remain readable after restart. An identical retry returns the same manifest. Reject further work and publication. Cleanup remains separate.
- [ ] Test a replaced deliverable: a successful replacement is sealed, a failed replacement leaves the earlier result current, and the manifest never lists both.
- [ ] Test missing, blocked, failed and altered results, active work, checkout drift, wrong mode, takeover and restart around completion. Assert no target update, push or resource removal.

## Blocked by

- `09-cancel-dispatches-enforce-deadlines-and-kill-a-run.md` — `Cancel Dispatches, enforce deadlines and kill a Run`
