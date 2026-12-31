# Reconcile after a disconnect and retry safely

> Source spec/ADR: [SPEC](../SPEC.md) §5.1, §5.2, §7.2, §10.2 · [ADR-0004](../docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md) · [ADR-0005](../docs/adr/0005-worktree-access-and-leader-ownership.md)

## What to build

A Leader that lost its connection can return, see what really happened and continue. Work that kept running in Herdr is recovered. Work whose outcome can't be proved is shown as `uncertain` with evidence, and is never resent automatically.

## Acceptance criteria

- [ ] `reconcile_run` compares recorded intent with live Herdr sessions, panes and checkouts, prompt or result evidence, and actual Git state. It returns recovered operations, uncertain operations and held Reservations.
- [ ] An interrupted submission or ambiguous acknowledgement becomes `uncertain`. This includes `agent_prompt_stalled` when acceptance can't be proved within the confirmation budget.
- [ ] An `uncertain` Dispatch becomes `running` only with evidence that matches this Attempt, and `failed` only with confirmed rejection.
- [ ] An idle screen, changed transcript size or missing pane is not enough on its own to prove that a prompt was rejected.
- [ ] When the evidence disagrees, Reservations stay held and the response gives the evidence and safe next actions.
- [ ] A new Attempt through `retry_of` needs confirmed non-execution or confirmed termination, plus inspection of any partial changes. It uses a new output directory. A `completed` Attempt cannot be retried. Redoing a read-only deliverable uses `supersedes` from ticket 06.
- [ ] A checkout quarantined by an earlier Attempt can be explicitly reconciled, and the decision is recorded.
- [ ] After a reclaim or takeover, pending operations must be reconciled before new work is accepted. Requests from the old generation are refused.
- [ ] Failure injection covers interruption before send, after send but before acknowledgement, during execution and during settlement. A new controller then retries the identical request.
- [ ] In every injected case there is no duplicate prompt and no early release of a Reservation.
- [ ] One live test stops the MCP process while a Codex Worker is running, reconnects and collects the original result.

- [ ] Pause the old controller between intent and external action, approve takeover, then resume it. Fence any unsent action and stale state writes. If delivery could have begun, preserve the Reservation and reconcile before reassignment. Verify exactly one effect or explicit uncertainty.

## Blocked by

- `07-guard-shared-writes-and-direct-leader-edits.md` — `Guard shared writes and direct Leader edits`
