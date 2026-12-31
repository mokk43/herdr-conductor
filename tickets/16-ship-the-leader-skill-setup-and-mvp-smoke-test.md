# Ship the Leader Skill and setup, and pass the MVP smoke test

> Source spec/ADR: [SPEC](../SPEC.md) §8, §9, §10.2, §10.3 (Phase 2 exit)

## What to build

A new user installs Conductor, runs one setup command and connects a Leader. The bundled Leader Skill teaches that Leader how to delegate, wait, recover, integrate and publish. A live run then proves that the complete parallel workflow works.

Ticket 17 supplies the independent AGY reviewer. Run it after ticket 09 in parallel with the Git workflow tickets.

**Live prerequisites** · Close ticket 02 deferrals here. Require actual App access and verify the DeepSeek provider and model. If unsupported, document the evidence and obtain user agreement on an alternative author before running the test. Missing access alone leaves the smoke test pending.

## Acceptance criteria

**Leader Skill**

- [ ] The Skill covers all six areas in SPEC §9 and uses the vocabulary in `CONTEXT.md`.
- [ ] It tells the Leader to reconcile after reconnecting, never to resend uncertain work and to reserve the Primary Worktree before editing it.
- [ ] It tells the Leader to keep one `leader_id` for the whole conversation, use it to reclaim after a restart and never reuse another Leader's identity.
- [ ] It tells the Leader to take over an owned Run only when the user asks, and to direct the user to the CLI for approvals.
- [ ] Every tool, argument and state it mentions exists in the MCP server. An automated check catches mismatches.

**Setup**

- [ ] `herdr-conductor setup` creates the global config, links the Skill, and prints or applies the MCP configuration for Antigravity and Codex.
- [ ] It shows changes to existing files before making them, keeps unrelated settings, and is safe to run again. It never overwrites an existing Conductor config.
- [ ] The README covers installation, setup, the first Run and approvals. It no longer says that the repository contains only the design.

**Live smoke test**

- [ ] The scenario in SPEC §10.2 passes on a scratch repository with an Antigravity App Leader: one Astra and one DeepSeek Worker (or approved substitute) run in parallel isolated mode, both are integrated, and the result is validated, independently reviewed, finalized locally and cleaned up.
- [ ] The same MCP workflow is started from a Herdr-hosted CLI Leader and completes at least one isolated dispatch and integration.
- [ ] Versions, evidence and any manual intervention are recorded. Problems found are fixed or reported to the user.

- [ ] Use a fresh read-only Gemini Worker via AGY for integrated review. Verify its family differs from every author, including direct editors and conflict resolvers. Preflight another verified independent family if Gemini contributed. A waiver does not satisfy this smoke test.
- [ ] The Skill explains scoped limits, interactive approval for takeover, and `complete_run` for read-only deliverables. Test the read-only path without publication.

## Blocked by

- `15-push-recover-partial-publication-and-clean-up.md` — `Push, recover from partial publication and clean up`
- `17-build-the-conformance-suite-and-add-agy.md` — `Build the Runtime conformance suite and add AGY`
