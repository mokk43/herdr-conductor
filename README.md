# herdr-conductor
A multi-model coding agent orchestrator built on top of Herdr. It enables a configurable Leader (defaulting to Gemini 4 Neon High) to dynamically decompose engineering work and coordinate heterogeneous Workers (such as OpenAI Astra, DeepSeek, Claude Opus via Droid, or Codex Luna) running inside their native CLI Runtimes managed by Herdr.

See the [design specification](./SPEC.md) for the architecture, decisions and phased implementation plan. This repository currently contains the design only.

The [implementation tickets](./tickets/README.md) include dependencies, shared acceptance criteria and recovery tests.
