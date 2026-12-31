# Prove the feasibility assumptions

> Source spec/ADR: [SPEC](../SPEC.md) §2.2, §3.2, §4.1, §10.3 (Phase 0) · [ADR-0007](../docs/adr/0007-worker-trust-and-artifact-isolation.md) · [ADR-0008](../docs/adr/0008-runtime-capabilities-and-conformance.md)

## What to build

A feasibility report, backed by live experiments, that says which design assumptions hold on real Leader surfaces and Runtimes. Use the path from ticket 01 and extend it only as far as the experiments need. Any assumption that fails must be recorded with its effect on later tickets.

**Needs the user:** the Antigravity App experiments need someone at the App. The DeepSeek experiments need a `DEEPSEEK_API_KEY` and the Codex provider configuration from SPEC §3.2. When the tickets were written, neither the key nor the DeepSeek Codex profile was present on the development machine.

## Acceptance criteria

- [ ] An Antigravity App Leader and a Herdr-hosted CLI Leader each dispatch an assignment and collect its result through the same MCP server.
- [ ] The report states the longest single tool call each Leader client tolerates, and recommends a default wait with a response margin.
- [ ] The report shows whether a Codex Worker can write to its attempt output directory while being unable to write to the rest of the Run directory, and whether a read-only checkout can still deliver a result.
- [ ] The report shows whether output grants can change for a Worker that is already running, or whether each new Attempt needs a relaunch or fresh Worker.
- [ ] The model and provider actually serving a Codex Worker are verified from evidence, not only from launch flags, for both the default provider and DeepSeek.
- [ ] After the MCP process is stopped and restarted, the same Worker can be identified by its recorded session identity.
- [ ] Two consecutive assignments to one Worker are distinguished correctly, including when the first result is still on disk.
- [ ] Each finding records tested versions, evidence and one of supported, unsupported or unverified. Anything that could not be tested is listed as unverified with the reason.
- [ ] The report is committed under the project docs. Later tickets affected by a failed assumption are updated or flagged to the user.

## Blocked by

- `01-dispatch-to-one-codex-worker-over-mcp.md` — `Dispatch to one Codex Worker over MCP`
