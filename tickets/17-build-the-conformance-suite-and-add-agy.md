# Build the Runtime conformance suite and add AGY

> Source spec/ADR: [SPEC](../SPEC.md) §4, §10.2, §10.3 (Phase 3) · [ADR-0008](../docs/adr/0008-runtime-capabilities-and-conformance.md)

## What to build

A reusable test suite shows what each Runtime can really do. Codex passes it first, then AGY is added as the second Runtime. The user can see in diagnostics which Profiles are ready to use and which claims haven't been tested.

Extract the suite from the existing Codex behavior before adding AGY. If AGY needs changes in the orchestration engine, fix the adapter boundary instead of adding Runtime-specific cases to the engine.

**Prerequisite:** the Herdr hook for AGY was not installed when the tickets were written. Ask the user before running `herdr integration install antigravity-cli`.

## Acceptance criteria

**Conformance suite**

- [ ] The suite covers every acceptance test in ADR-0008 and runs against any adapter.
- [ ] It has an offline mode using recorded fixtures and a separate, opt-in live mode.
- [ ] Results record the Runtime version, date and supported, unsupported or unverified for every capability, with a reason.
- [ ] A test that didn't run is recorded as unverified, never as passed.
- [ ] Codex passes for every capability it advertises.

**AGY**

- [ ] An AGY Worker can be launched, given read-only and write assignments, waited on, reconciled, cancelled and closed through the existing MCP tools.
- [ ] Launch settings follow SPEC §4.1, corrected where live testing disagrees. The spec is updated with the verified behavior.
- [ ] Background subagents and tasks keep a Dispatch active. Legacy AGY screen and transcript cases are ported as fixtures.
- [ ] AGY passes the live suite for every capability it advertises. Requests needing an unsupported capability fail before launch.

**Profile diagnostics**

- [ ] `doctor` and `doctor_status` show each Profile's Runtime capabilities, the tested version, and a warning when the installed version differs from it.

- [ ] Verify that a fresh Gemini AGY session can deliver a read-only review artifact with observed model identity. Use the review result format delivered by ticket 06. Ticket 16 verifies eligibility against the integrated revision.

## Blocked by

- `09-cancel-dispatches-enforce-deadlines-and-kill-a-run.md` — `Cancel Dispatches, enforce deadlines and kill a Run`
