# Implementation tickets

Use the [specification](../SPEC.md) and linked decisions with each ticket. Numbers identify tickets. The **Blocked by** lists determine execution order. Start 17 after 09 so independent review is available for 16. Tickets 11 and 13 can proceed independently once their prerequisites pass. Ticket 14 tests their interaction.

| ID | Ticket | Blocked by |
| --- | --- | --- |
| 01 | [Dispatch to one Codex Worker over MCP](./01-dispatch-to-one-codex-worker-over-mcp.md) | None |
| 02 | [Prove the feasibility assumptions](./02-prove-the-feasibility-assumptions.md) | 01 |
| 03 | [Resolve config and Profiles, and diagnose the environment](./03-resolve-config-and-diagnose-the-environment.md) | 01 |
| 04 | [Create, inspect and own a durable Run](./04-create-inspect-and-own-a-durable-run.md) | 03 |
| 05 | [Launch and close a shared Codex Worker](./05-launch-and-close-a-shared-codex-worker.md) | 02, 04 |
| 06 | [Dispatch a read-only task and collect a verified result](./06-dispatch-a-read-only-task-and-collect-a-verified-result.md) | 05 |
| 07 | [Guard shared writes and direct Leader edits](./07-guard-shared-writes-and-direct-leader-edits.md) | 06 |
| 08 | [Reconcile after a disconnect and retry safely](./08-reconcile-after-a-disconnect-and-retry-safely.md) | 07 |
| 09 | [Cancel Dispatches, enforce deadlines and kill a Run](./09-cancel-dispatches-enforce-deadlines-and-kill-a-run.md) | 08 |
| 10 | [Enforce execution limits and let the user amend policy](./10-enforce-limits-and-let-the-user-amend-policy.md) | 09 |
| 11 | [Record validation evidence](./11-record-validation-evidence.md) | 10 |
| 12 | [Run isolated Workers in parallel](./12-run-isolated-workers-in-parallel.md) | 10 |
| 13 | [Integrate a Worker's commit, including conflicts](./13-integrate-a-workers-commit.md) | 12 |
| 14 | [Review independently and finalize to a local target branch](./14-review-and-finalize-to-a-local-target.md) | 11, 13 |
| 15 | [Push, recover from partial publication and clean up](./15-push-recover-partial-publication-and-clean-up.md) | 14 |
| 16 | [Ship the Leader Skill and setup, and pass the MVP smoke test](./16-ship-the-leader-skill-setup-and-mvp-smoke-test.md) | 15, 17 |
| 17 | [Build the Runtime conformance suite and add AGY](./17-build-the-conformance-suite-and-add-agy.md) | 09 |
| 18 | [Add the Droid Runtime](./18-add-the-droid-runtime.md) | 17 |
| 19 | [Add OpenCode and declarative custom Runtimes](./19-add-opencode-and-custom-runtimes.md) | 17 |
| 20 | [Run a ticket unattended](./20-run-a-ticket-unattended.md) | 16, 17 |
| 21 | [Take over and resume an unattended Run](./21-take-over-and-resume-an-unattended-run.md) | 20 |
| 22 | [Manage Runs from the Gum dashboard](./22-manage-runs-from-the-gum-dashboard.md) | 21 |

## What the user needs to provide

Agents can't supply these themselves. Ask the user before installing anything.

| Ticket | Needed | If it's missing |
| --- | --- | --- |
| 02 | Someone at the Antigravity App, a `DEEPSEEK_API_KEY`, and the DeepSeek Codex provider and profile from [SPEC §3.2](../SPEC.md#32-codex-deepseek-provider-setup-default-zero-extra-cli-path) | Defer only the affected experiments to ticket 16 and record the owner, reason and retest steps. The rest of ticket 02 must still pass. |
| 16 | Someone at the Antigravity App and working DeepSeek access | The smoke test stays pending, which also blocks tickets 20 to 22. The user can approve another author only if DeepSeek is shown to be unsupported. |
| 17 | The Herdr hook for AGY (`herdr integration install antigravity-cli`) | AGY live conformance can't pass, which also blocks tickets 16 and 18 to 22. |
| 19 | OpenCode and its Herdr hook (`herdr integration install opencode`) | Custom Runtime work can proceed. The ticket stays open until the OpenCode live tests pass or the user agrees to leave them unverified. |

Checked on the development machine on 2026-12-31: the Antigravity App and `agy` are installed. The DeepSeek key, provider and profile, the AGY hook, OpenCode and the OpenCode hook are not set up. Recheck before starting each ticket.

## Definition of done

Apply these requirements to each ticket within its delivered scope. The Phase 0 scratch prototype intentionally precedes durable state.

- Satisfy the ticket criteria and add automated regression coverage for changed behavior. Run the existing offline suite and report commands, outcomes and any unresolved failures.
- From ticket 04 onward, test durable mutation intent, idempotent retries and ownership for applicable operations. Apply Reservations and policy as introduced. Preserve the documented emergency-stop and observer rules.
- Exercise the relevant rows below. Keep offline checks reproducible with fake Herdr, temporary Git repositories and local bare remotes. Keep live checks explicit and separate.
- Record live versions, tested Profiles, observed behavior, limitations and sanitized evidence. Mark missing checks unverified. Only defer a required check where its ticket permits it, naming the follow-up and safe fallback.
- Keep credentials and sensitive settings out of fixtures, reports and logs. Document unsupported behavior and test refusals.
- Keep public contracts, SPEC, ADRs, CLI help, Leader Skill and this index aligned as applicable. Record outstanding decisions and changes to dependencies.

## Failure injection matrix

For every row interrupt a controller at **A** after durable intent but before the action, **B** after the effect but before its outcome is persisted, and **C** after persistence but before the response. Repeat per external step. At each point restart with a fresh authorized controller, reconcile and retry the identical key and inputs. Test a conflicting payload separately. For `kill`, rerun the command without requiring a Leader or controller claim.

| Operation | Ticket | A · Before action | B · Effect unrecorded | C · Response lost |
| --- | --- | --- | --- | --- |
| init_run | 04 | Recover allocated identity | Match branch, checkout and workspace | Same Run and claim |
| spawn_worker | 05, 12 | Preserve slot and launch intent | Match pane, session and optional isolated checkout | Same Worker |
| close_worker | 05 | Recheck pane identity and quiescence | Confirm the pane is gone, preserve replacements | Same closed record |
| dispatch_task | 08 | Prove unsent or hold | Correlate Attempt or stay uncertain | Same Attempt, no second prompt |
| cancel_dispatch | 09 | Hold the Reservation, resume the stop | Confirm quiescence or stay uncertain | Same terminal state |
| kill | 09, 20 | Keep the stopping state, admit no work | Recheck each pane and process identity | Same stop report |
| complete_run | 10 | Recheck prerequisites | Recheck artifact digests before atomic seal | Same manifest, no publication |
| run_validation | 11 | Check policy and checkout | Confirm exit, never infer an unrecorded pass | Same evidence |
| integrate_worker | 13 | Recheck pinned tips | Inspect parents or preserve conflict | Same integration |
| finalize_run | 14 | Verify evidence and old target | Inspect actual local ref | Same local outcome |
| Push | 15 | Recheck destination and authorization | Verify remote tip or retain uncertainty | No repeated push |
| Cleanup | 15 | Recheck ownership and ancestry | Inspect each resource, preserve replacements | Same removal record |

Assert no duplicate effect, lost recorded evidence, premature Reservation release or unsafe cleanup. Resume only proven pending steps. Report partial success separately from uncertainty. For atomic completion, B is after artifact verification and before saving the manifest. Race takeover, cancellation and stop with pending actions where applicable.
