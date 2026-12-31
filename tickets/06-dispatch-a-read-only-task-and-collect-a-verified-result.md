# Dispatch a read-only task and collect a verified result

> Source spec/ADR: [SPEC](../SPEC.md) §4.1, §5.1, §5.2, §7.3 · [ADR-0003](../docs/adr/0003-async-bounded-wait-and-file-marker-handoff.md) · [ADR-0004](../docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md) · [ADR-0008](../docs/adr/0008-runtime-capabilities-and-conformance.md)

## What to build

A Leader sends a read-only assignment to a shared Codex Worker, waits in bounded steps and receives a compact result that Conductor has checked. If the Worker needs a person, the Leader finds out promptly and gets a way to attach. A Worker that only looks idle is not reported as finished.

Port the Codex screen and transcript cases from the legacy `agent-ticket-worktree.sh`. Use the longer copy, kept beside `agent-ticket-gum.py`. The older, shorter copy in the workspace root differs from it.

## Acceptance criteria

**Submission**

- [ ] `dispatch_task` generates a Task Packet from the structured inputs, including Git rules, the exact output path and the allowed markers. It returns without waiting for the work to finish.
- [ ] Before the prompt is sent, state records the `submitting` intent, session identity, transcript position, Git baseline, shared read Reservation and absolute deadline.
- [ ] The prompt pointer includes the Dispatch ID and Attempt. Every Attempt has its own output directory.
- [ ] A Worker can have only one outstanding assignment. Repeating a request with the same idempotency key returns the existing Attempt without sending another prompt.
- [ ] Several readers can run on the Primary Worktree at once.

**Waiting**

- [ ] `wait_dispatches` returns when any or all requested Dispatches need attention or finish, or when the bounded wait expires. Waiting never sends a prompt, changes the deadline or changes ownership.
- [ ] A client without ownership can observe but cannot persist transitions.
- [ ] A live intervention prompt that lasts three seconds is returned as `blocked`, with a redacted visible tail and an attach hint. The Dispatch can continue after the prompt is answered.
- [ ] Background agents, spinners and renewed activity keep the Dispatch from settling.
- [ ] `herdr-conductor attach` opens the selected Worker's pane.

**Settlement**

- [ ] A Dispatch settles only after a quiet grace period with no background activity and a stable result.
- [ ] The result must be in the expected path, within the size limit, and end with valid JSON followed by a matching final marker. Wrong identity, an old Attempt marker, a symlink or a path escape is rejected.
- [ ] A verified READY result ends as `completed`, a verified BLOCKED result ends as `reported_blocked`, and invalid evidence ends as `failed`. Terminal Attempts never change.
- [ ] If a read-only assignment changes HEAD, the branch or the checkout fingerprint, the Attempt fails and the checkout is quarantined.
- [ ] The checkout state is recorded before the Reservation is released.
- [ ] Each Attempt records the provenance from SPEC §7.3 that is known at this point: task type, resolved Profile, model family, Runtime version, effort, timestamps, duration and attempt number. Usage and cost are recorded only when the Runtime reports them reliably.
- [ ] `read_dispatch_result` returns the full result on demand, with a bounded diff and size limit. Wait responses stay compact.
- [ ] Fixture tests cover narrow panes, stale transcripts, background work and rapid consecutive assignments. Fake Herdr tests cover each transition in this ticket.

- [ ] For `read_only` Runs accept only shared readers. Bind each Dispatch to a declared deliverable ID, allow a single active Attempt per deliverable and keep retries linked. After a success, refuse another Dispatch for that deliverable unless `supersedes` names the Dispatch holding the current result. Only a verified replacement changes which result is current, and earlier results stay in history. Preserve a controller-owned copy and digest of each verified result outside Worker grants.
- [ ] For a publication review, accept `review_change_id` and have the Task Packet request the `verdict` and `findings` fields in SPEC §5.2. A READY result with missing or malformed review fields ends as `failed`. A well-formed `request_changes` verdict is a valid `completed` result. Ticket 14 decides eligibility and enforces round limits.
- [ ] Record pre/post checkout identity, HEAD, tree, index, tracked and untracked status, session history and result digest for review eligibility. Flag dirty-start or reused-context reviews as exploratory even when the checkout fingerprint never changes.

## Blocked by

- `05-launch-and-close-a-shared-codex-worker.md` — `Launch and close a shared Codex Worker`
