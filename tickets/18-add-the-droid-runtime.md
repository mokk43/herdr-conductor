# Add the Droid Runtime

> Source spec/ADR: [SPEC](../SPEC.md) §3.1, §4.1 · [ADR-0007](../docs/adr/0007-worker-trust-and-artifact-isolation.md) · [ADR-0008](../docs/adr/0008-runtime-capabilities-and-conformance.md)

## What to build

A Leader can use Droid Workers, including the `opus-reviewer` Profile, for independent review and other assignments. Conductor recognizes work done by background sub-droids and does not change the user's own Droid settings.

## Acceptance criteria

- [ ] A Droid Worker can be launched, given assignments, waited on, reconciled, cancelled and closed through the existing MCP tools.
- [ ] Each Worker gets its own generated settings file, merged from the user's settings and approved Profile values. The user's file is never changed.
- [ ] Generated settings are outside Worker write grants. Sensitive values are not copied into logs, state or responses.
- [ ] The autonomy level comes only from trusted user settings. A repository or per-call override cannot raise it.
- [ ] The actual enforcement of read-only access and output directory limits is tested and disclosed. If Droid can't narrow access, launch is refused unless user policy explicitly allows the exception.
- [ ] Active background sub-droids keep a Dispatch active, including in narrow panes. Child sessions are matched to the correct parent.
- [ ] Legacy Droid screen and transcript cases are ported as fixtures.
- [ ] Droid passes the live conformance suite for every capability it advertises, and the results are recorded.
- [ ] A live read-only review with `opus-reviewer` completes. The actual model is verified where Droid exposes it.
- [ ] SPEC §4.1 is updated with the verified behavior.

## Blocked by

- `17-build-the-conformance-suite-and-add-agy.md` — `Build the Runtime conformance suite and add AGY`
