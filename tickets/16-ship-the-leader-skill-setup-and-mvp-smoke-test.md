# Ship the Leader Skill and setup, and pass the MVP smoke test

> Source spec/ADR: [SPEC](../SPEC.md) §8, §9, §10.2, §10.3 (Phase 2 exit)

## What to build

A new user installs Conductor, runs one setup command and connects a Leader. The bundled Leader Skill teaches that Leader how to delegate, wait, recover, integrate and publish. A live run then proves that the complete parallel workflow works.

`setup` is listed under Phase 3 in the spec. It is included here because the smoke test needs its configuration, Skill link and MCP connection.

**Needs the user:** the live test needs someone at the Antigravity App and working DeepSeek access. If ticket 02 found DeepSeek unsupported, agree a replacement Worker with the user and record it.

## Acceptance criteria

**Leader Skill**

- [ ] The Skill covers all six areas in SPEC §9 and uses the vocabulary in `CONTEXT.md`.
- [ ] It tells the Leader to reconcile after reconnecting, never to resend uncertain work and to reserve the Primary Worktree before editing it.
- [ ] It tells the Leader to take over an owned Run only when the user asks, and to direct the user to the CLI for approvals.
- [ ] Every tool, argument and state it mentions exists in the MCP server. An automated check catches mismatches.

**Setup**

- [ ] `herdr-conductor setup` creates the global config, links the Skill, and prints or applies the MCP configuration for Antigravity and Codex.
- [ ] It shows changes to existing files before making them, keeps unrelated settings, and is safe to run again. It never overwrites an existing Conductor config.
- [ ] The README covers installation, setup, the first Run and approvals. It no longer says that the repository contains only the design.

**Live smoke test**

- [ ] The scenario in SPEC §10.2 passes on a scratch repository with an Antigravity App Leader: one Astra and one DeepSeek Worker run in parallel isolated mode, both are integrated, and the result is validated, independently reviewed, finalized locally and cleaned up.
- [ ] The same MCP workflow is started from a Herdr-hosted CLI Leader and completes at least one isolated dispatch and integration.
- [ ] Versions, evidence and any manual intervention are recorded. Problems found are fixed or reported to the user.

## Blocked by

- `15-push-recover-partial-publication-and-clean-up.md` — `Push, recover from partial publication and clean up`
