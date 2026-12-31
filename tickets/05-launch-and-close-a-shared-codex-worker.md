# Launch and close a shared Codex Worker

> Source spec/ADR: [SPEC](../SPEC.md) §4, §5.1 · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md) · [ADR-0007](../docs/adr/0007-worker-trust-and-artifact-isolation.md) · [ADR-0008](../docs/adr/0008-runtime-capabilities-and-conformance.md)

## What to build

A Leader launches a Codex Worker from a Profile into a Run's Primary Worktree, sees it in the Worker list and closes it safely. Conductor checks that the Runtime can honor the requested access before launching anything.

This ticket introduces the Runtime adapter contract from SPEC §4 and ADR-0008, with Codex as the first real adapter. Use the findings from ticket 02 for output grants and session identity.

## Acceptance criteria

- [ ] `spawn_worker` launches a shared Worker in the Run's project directory with `read-only` or `write` access in a change Run, and `read-only` access only in a `read_only` Run. It waits until the Worker is ready and returns the fields listed in SPEC §5.1. Write access in a `read_only` Run is refused.
- [ ] Launch settings come from the resolved Profile, including provider profile, model, effort and sandbox. Model and effort overrides cannot widen authority.
- [ ] The adapter reports each ADR-0008 capability as supported, unsupported or unverified, with the reason and tested version.
- [ ] A launch that needs an unsupported capability is refused before a pane is created. Cooperative enforcement is used only when policy allows it, and the response discloses it.
- [ ] The Worker can write only to its permitted checkout and its attempt output directory. Controller state, settings, validation logs and other assignments are never granted. The whole Run directory is never granted.
- [ ] If the Runtime fixes grants at launch, the attempt output directory is allocated before launch.
- [ ] A trust dialog that policy has not approved leaves the Worker `blocked`. It is never accepted silently.
- [ ] `list_workers` returns live and past Workers with their current Herdr status.
- [ ] `close_worker` verifies pane identity, checkout and quiescence. It refuses to close the caller's own pane or a Worker with active work.
- [ ] Launch and close follow the intent protocol, so repeating a request doesn't create or close anything twice.
- [ ] Generated settings are limited to the intended Runtime. Credentials do not appear in prompts, logs or state.
- [ ] Tests cover these cases with a fake Herdr, and one live Codex launch and close is recorded.

- [ ] Deferred App or DeepSeek checks do not block the verified default path. Refuse unverified required capabilities unless an explicit cooperative exception applies. Follow ticket 02 restrictions on reuse.

## Blocked by

- `02-prove-the-feasibility-assumptions.md` — `Prove the feasibility assumptions`
- `04-create-inspect-and-own-a-durable-run.md` — `Create, inspect and own a durable Run`
