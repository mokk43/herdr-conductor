# Create, inspect and own a durable Run

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §6.1, §7 · [ADR-0004](../docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md) · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md) · [ADR-0006](../docs/adr/0006-validation-evidence-and-finalization-policy.md)

## What to build

A Leader creates a Run for a goal and gets a Primary Worktree, a branch and a Herdr workspace. The Run survives MCP restarts. Any client can inspect it, but only the current Leader can change it. A creation request that is interrupted or repeated never produces a second Run.

This ticket establishes the shared foundations for later mutations: atomic state, the controller lock, idempotency records, the operation intent protocol and generation checks.

## Acceptance criteria

**Creation**

- [ ] `init_run` creates the Run directory, Primary Worktree, branch and Herdr workspace, and returns the fields listed in SPEC §5.1.
- [ ] State lives under `~/.local/state/herdr-conductor/` in the SPEC §7.1 layout. State from the legacy `agent-ticket-worktree` tool is never read or changed.
- [ ] Intent is persisted before each external step. Each step is recorded separately.
- [ ] Repeating a request with the same idempotency key returns the original Run. Reusing a key with different inputs is refused.
- [ ] Two simultaneous creation requests for the same repository are serialized through the repository index keyed by canonical Git common directory.
- [ ] After an interruption at any creation step, a retry either resumes a proven pending step or reports exactly what is uncertain.
- [ ] The resolved policy is saved as a snapshot. It defaults to no merge, push or cleanup.
- [ ] A validation command or publication destination proposed by the repository or Leader, but not confirmed by trusted user configuration, is recorded as pending approval and is not active. Ticket 10 adds the way to approve it.

**Ownership**

- [ ] Creation grants the first Leader claim and generation. `claim_run` and `release_run` acquire and release leadership, and each claim increases the generation.
- [ ] Every mutation with a stale generation or wrong Leader identity is refused, with the reason and safe next actions.
- [ ] Taking over an owned Run requires the approved handoff below. Preserve existing operations and Reservations.
- [ ] A disconnected MCP client does not lose ownership. After a restart, the recorded owner reclaims with the same `leader_id` and no approval. It gets a new generation, and requests from the earlier process are refused.
- [ ] A different `leader_id` cannot reclaim an owned Run, even if the owner is disconnected. The response explains the takeover approval.

**Inspection and storage**

- [ ] `get_run_status`, `herdr-conductor ls` and `herdr-conductor status` work without ownership and after an MCP restart.
- [ ] State updates are atomic. A reader never sees a partial file.
- [ ] A controller lock is reclaimed only when its process has exited or its PID now belongs to a different process. Tests cover both cases and contention.
- [ ] The controller lock is never held during a Herdr call, Git execution or polling.
- [ ] Transition events are redacted and are never treated as authority for state.

**Takeover and Run mode**

- [ ] `init_run` persists immutable `mode` (default `change`, optional `read_only`). A read-only Run pins a nonempty list of unique required deliverable IDs and its initial SHA. Reject incompatible write or publication permissions. Show mode and deliverables in status.
- [ ] Introduce `herdr-conductor approve <run_id>` for pending takeover requests. Require an interactive user outside Run panes, show current and proposed owners, generation and pending work, and record the decision and reason.
- [ ] An MCP takeover request alone cannot change ownership. Consume a one-use approval bound to Run, current generation and incoming Leader atomically with the claim. Reject stale, wrong-owner and replayed grants. An identical idempotent retry returns the recorded claim without advancing generation again.

## Blocked by

- `03-resolve-config-and-diagnose-the-environment.md` — `Resolve config and Profiles, and diagnose the environment`
