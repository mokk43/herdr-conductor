# Resolve config and Profiles, and diagnose the environment

> Source spec/ADR: [SPEC](../SPEC.md) §3, §4.1, §5.1, §8 · [ADR-0007](../docs/adr/0007-worker-trust-and-artifact-isolation.md)

## What to build

The user defines Leader and Worker Profiles in TOML, and a Leader can discover them. The user or Leader can also ask whether this machine is ready to use them. Repository settings are treated as proposals that can narrow behavior but never widen authority.

## Acceptance criteria

**Configuration**

- [ ] Settings merge in the order given in SPEC §3: built-in defaults, global config, repository file, environment variables and CLI flags, then per-call overrides. `HERDR_CONDUCTOR_CONFIG` relocates the global file.
- [ ] The example configuration in SPEC §3.1 loads and resolves without changes.
- [ ] `list_profiles` returns the default Leader and each Profile's name, Runtime, model, effort, tags and description. It filters by tag.
- [ ] Model family is resolved from trusted configuration after overrides. If an override makes the family uncertain, it is reported as unknown.
- [ ] A repository file may propose only the settings allowed by ADR-0007: a project directory contained in the repository, base ref, remote name, validation command and lower execution limits.
- [ ] Repository attempts to change launch arguments, providers, trust, sandbox, writable paths, permission bypass, publication rights, review gates or to raise limits are rejected with the offending key named.
- [ ] Invalid TOML, unknown keys and unsupported schema versions produce errors that name the file and key.

**Diagnostics**

- [ ] `herdr-conductor doctor` and the `doctor_status` tool report on the Herdr server, Herdr hooks, configured Runtime CLIs, `git`, `gum` and config validity.
- [ ] A missing Runtime CLI or hook produces a warning with the command that fixes it. Profiles that don't use that Runtime are unaffected.
- [ ] Provider connectivity that was not tested is reported separately from CLI availability.
- [ ] `doctor` exits non-zero when there are errors and zero when there are only warnings.
- [ ] No diagnostic output contains credentials or secret values.

## Blocked by

- `01-dispatch-to-one-codex-worker-over-mcp.md` — `Dispatch to one Codex Worker over MCP`
