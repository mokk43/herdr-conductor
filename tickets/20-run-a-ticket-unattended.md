# Run a ticket unattended

> Source spec/ADR: [SPEC](../SPEC.md) §1.1, §2.2, §7.1, §7.2, §8 · [ADR-0001](../docs/adr/0001-stateless-stdio-mcp-over-herdr.md) · [ADR-0004](../docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md)

## What to build

The user runs `herdr-conductor run <ticket.md>` and gets their terminal back while a Leader works through the ticket in Herdr. The user can watch or attach at any time. The Run stops at its deadlines and only publishes what the user authorized.

## Acceptance criteria

- [ ] `run` creates a Run, starts the configured Leader Profile in a Herdr pane and gives it the ticket and Leader Skill. The Leader uses the same MCP tools as an interactive Leader.
- [ ] The supervisor keeps running after the launching terminal closes. There is one supervisor per Run and no always-on daemon.
- [ ] `--foreground` runs the same workflow attached to the terminal.
- [ ] `--leader`, `--merge-back`, `--merge-push` and `--cleanup` set policy for this Run at launch. Publication and cleanup are off unless requested by the user or trusted configuration. A push flag authorizes only the approved destination and policy. Record the local and remote target baselines at launch and bind the specific approved revision before push. Target movement leaves the Run in need of attention with a pending approval.
- [ ] A missing ticket, unusable Leader Profile or failed preflight check stops the launch with a clear error before any resources are created.
- [ ] Launching the same ticket twice at once doesn't create a duplicate Run by accident.
- [ ] The supervisor enforces Run, Dispatch and blocked deadlines by wall clock, even when the Leader isn't making calls.
- [ ] A Leader that exits, blocks or claims success without finishing leaves the Run visibly in need of attention. The Leader's own claim is never enough to mark the Run complete.
- [ ] Supervisor process identity, Leader pane and exit status are recorded. `ls`, `status` and `attach` work for unattended Runs, including attaching to the Leader.
- [ ] `kill` also stops the supervisor process tree using the sequence in SPEC §7.2. It verifies process identity first, so a reused PID is never signaled.
- [ ] Logs are redacted.
- [ ] Tests cover supervisor death, Leader exit, deadline expiry and kill. One live ticket completes on a scratch repository.

- [ ] `--read-only` with repeated `--deliverable <id>` creates the pinned read-only contract. Reject `--merge-back` and `--merge-push`. `--foreground` and `--cleanup` still work, and cleanup runs only after the completion record is saved. Test that only a durable `complete_run` manifest finishes this mode, including after supervisor restart. A Leader message or missing artifact cannot substitute.

## Blocked by

- `16-ship-the-leader-skill-setup-and-mvp-smoke-test.md` — `Ship the Leader Skill and setup, and pass the MVP smoke test`
- `17-build-the-conformance-suite-and-add-agy.md` — `Build the Runtime conformance suite and add AGY`
