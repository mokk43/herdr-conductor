# Runtime capabilities and conformance

**Decision** · Each Runtime adapter reports observed capabilities and exposes a common observation interface. Track read-only enforcement, scoped output grants, session recovery, transcript access, background activity detection, cancellation and model override as supported, unsupported or unverified, with reasons and tested versions.

Before launch, compare the resolved assignment and Run policy with the adapter's capabilities. Reject missing required capabilities. Allow declared cooperative behavior only where policy permits. A read-only checkout must still allow result delivery. If a reused session cannot safely change output grants, start a fresh Worker.

An observation includes session identity, activity, blocked reason, background activity, transcript progress, admission evidence and confidence. The adapter interprets Runtime-specific signals. The engine owns deadlines, quiet grace, result verification and transitions. Ambiguous activity cannot release a writer.

## Acceptance tests per adapter

- Launch with the resolved Profile, verify actual model selection where observable, handle trust prompts and deliver a result in the permitted directory.
- Exercise narrow panes, background work, stale transcripts, rapid consecutive assignments and an old attempt marker.
- Disconnect during admission, reattach by identity, interrupt execution and verify quiescence or explicit uncertainty.
- Verify unsupported capabilities fail before launch. Report untested provider connectivity separately from CLI availability.

**Alternative considered** · A uniform set of mandatory transcript and screen methods would fabricate confidence for Runtimes with weaker observations.
