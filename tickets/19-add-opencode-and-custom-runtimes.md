# Add OpenCode and declarative custom Runtimes

> Source spec/ADR: [SPEC](../SPEC.md) §3.1, §4.1 · [ADR-0007](../docs/adr/0007-worker-trust-and-artifact-isolation.md) · [ADR-0008](../docs/adr/0008-runtime-capabilities-and-conformance.md)

## What to build

A Leader can use OpenCode Workers. The user can also add other Herdr-supported agents through TOML without writing Python. Conductor is honest about the weaker evidence these Runtimes may provide and refuses assignments they can't support safely.

**Prerequisite:** OpenCode and its Herdr hook were not installed when the tickets were written. Ask the user before installing them. The custom Runtime work can proceed without OpenCode, but this ticket isn't complete until the OpenCode live tests pass or the user agrees to leave them unverified.

## Acceptance criteria

**OpenCode**

- [ ] An OpenCode Worker can be launched with the Profile's provider and model, given assignments, waited on, reconciled, cancelled and closed through the existing MCP tools.
- [ ] Any per-Run configuration leaves the user's own OpenCode configuration unchanged.
- [ ] Session lookup, working detection and the terminal fallback are tested. Missing or ambiguous evidence lowers confidence and never releases a writer.
- [ ] OpenCode passes the live conformance suite for every capability it advertises, and the results are recorded.

**Custom Runtimes**

- [ ] A trusted user configuration can define a Herdr agent kind, launch arguments and environment references. Repository configuration cannot define or change one.
- [ ] Placeholders are limited to the documented set. Arguments are passed as separate values and are never evaluated by a shell.
- [ ] Unknown agent kinds, invalid placeholders and missing environment variables fail before launch. Errors name the variable but never show its value.
- [ ] Capabilities start as unverified. An assignment that needs an unverified capability is refused unless user policy allows it.
- [ ] Completion combines Herdr status with a stable result file and a quiet period.
- [ ] Offline conformance passes with a fake custom Runtime. At least one real custom agent kind passes live, or the gap is recorded as unverified.
- [ ] The README includes a working custom Runtime example, and SPEC §4.1 is updated with the verified behavior.

## Blocked by

- `17-build-the-conformance-suite-and-add-agy.md` — `Build the Runtime conformance suite and add AGY`
