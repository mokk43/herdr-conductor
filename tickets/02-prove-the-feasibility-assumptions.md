# Prove the feasibility assumptions

> Source spec/ADR: [SPEC](../SPEC.md) §2.2, §3.2, §4.1, §10.3 (Phase 0) · [ADR-0007](../docs/adr/0007-worker-trust-and-artifact-isolation.md) · [ADR-0008](../docs/adr/0008-runtime-capabilities-and-conformance.md)

## What to build

A feasibility report, backed by live experiments, that says which design assumptions hold on real Leader surfaces and Runtimes. Use the path from ticket 01 and extend it only as far as the experiments need. Any assumption that fails must be recorded with its effect on later tickets.

**Phase 0 exit** · Require a real Codex launch, Dispatch and result through a Herdr-hosted CLI Leader, evidence of session identity across MCP restart, and experiments covering grants and consecutive assignments. Record unsupported behavior with a safe fallback or refusal. Missing App access or DeepSeek credentials can defer just those experiments to ticket 16. Record an owner, reason and retest steps for each deferral.

## Acceptance criteria

- [ ] A Herdr-hosted CLI Leader completes the live workflow. Repeat from Antigravity App when available or record the deferral.
- [ ] For each tested client report the longest observed successful wait, any observed timeout and a response margin. Do not infer an exact maximum from a lower bound.
- [ ] The report shows whether a Codex Worker can write to its attempt output directory while being unable to write to the rest of the Run directory, and whether a read-only checkout can still deliver a result.
- [ ] The report shows whether output grants can change for a Worker that is already running, or whether each new Attempt needs a relaunch or fresh Worker.
- [ ] Verify the default provider and model from observed session evidence beyond flags. Repeat with DeepSeek or record a deferral.
- [ ] After the MCP process is stopped and restarted, the same Worker can be identified by its recorded session identity.
- [ ] Attempt two assignments with the first result still present. Demonstrate correct attribution or document why fresh Workers are required.
- [ ] Each finding records tested versions, evidence and one of supported, unsupported or unverified. Anything that could not be tested is listed as unverified with the reason.
- [ ] The report is committed under the project docs. Later tickets affected by a failed assumption are updated or flagged to the user.

## Blocked by

- `01-dispatch-to-one-codex-worker-over-mcp.md` — `Dispatch to one Codex Worker over MCP`
