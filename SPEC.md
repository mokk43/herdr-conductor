# Herdr Conductor — Project Design Specification

> **Status**: Draft v1.2 · design decisions accepted, implementation pending<br>
> **Project Root**: `~/workspace/herdr-conductor`  
> **Companion Docs**: [CONTEXT.md](./CONTEXT.md) · [ADR-0001](./docs/adr/0001-stateless-stdio-mcp-over-herdr.md) · [ADR-0002](./docs/adr/0002-dual-worktree-isolation-with-single-writer-guard.md) · [ADR-0003](./docs/adr/0003-async-bounded-wait-and-file-marker-handoff.md)

---

## 1. Overview & Goals

The Leader decides what engineering work to request. Conductor controls admission, observes completion and verifies eligibility for integration and publication. The user controls authority. Herdr owns live execution.

The following decisions refine the original ADRs and govern all entry points.

- [ADR-0004 · Durable Dispatch lifecycle and reconciliation](./docs/adr/0004-durable-dispatch-lifecycle-and-reconciliation.md)
- [ADR-0005 · Worktree access and Leader ownership](./docs/adr/0005-worktree-access-and-leader-ownership.md)
- [ADR-0006 · Validation evidence and finalization policy](./docs/adr/0006-validation-evidence-and-finalization-policy.md)
- [ADR-0007 · Worker trust and artifact isolation](./docs/adr/0007-worker-trust-and-artifact-isolation.md)
- [ADR-0008 · Runtime capabilities and conformance](./docs/adr/0008-runtime-capabilities-and-conformance.md)

**Herdr Conductor** (`herdr-conductor`) is a multi-model coding agent orchestrator built on top of **Herdr**. It enables a configurable **Leader** (defaulting to **Gemini 4 Neon High**) to dynamically decompose engineering work and coordinate heterogeneous **Workers** (such as **OpenAI Astra**, **DeepSeek**, **Claude Opus via Droid**, or **Codex Luna**) running inside their native CLI **Runtimes** managed by Herdr.

### 1.1 Primary Goals

1. **Dual Leader Surfaces**: The Leader can operate either inside **Antigravity App** (rich UI, zero terminal clutter) or inside a **Herdr-hosted CLI pane** (`agy`, `codex`, `claude`, `droid`, etc.), using the exact same MCP control plane.
2. **Dual Driving Modes**:
   - **Interactive Mode (Primary)**: Human collaborates with the Leader in real time; Leader dynamically spawns, dispatches, reviews, and integrates Workers via MCP.
   - **Unattended Mode (Extension)**: A thin CLI entry point (`herdr-conductor run <ticket.md>`) launches a configured Leader CLI in a detached Herdr workspace to execute a ticket end-to-end with full observability and human takeover at any moment.
3. **First-Class Configurability**: Both Leader and Worker **Runtimes** and **Models** are defined via layered TOML **Profiles** (`agy`, `codex`, `droid`, `opencode`, plus declarative custom Herdr runtimes).
4. **Production-Grade Runtime Safety**: Inherit and modularize the battle-tested Herdr orchestration primitives from `agent-ticket-worktree.sh` and `agent-ticket-gum.py`—external Markdown handoff markers, anti-false-idle TUI/transcript guards, folder-trust handling, Git guardrails, PID-identity locks, and Gum TUI management—while generalizing from a fixed 5-step pipeline to a dynamic Leader-Worker graph.

### 1.2 Explicit Non-Goals

- **No second persistent daemon**: Herdr Server remains the sole long-lived background process ([ADR-0001](./docs/adr/0001-stateless-stdio-mcp-over-herdr.md)).
- **No LLM HTTP proxy / custom coding harness**: Workers always run inside their native CLIs managed by Herdr (`herdr agent start --kind ...`).
- **No mutation of legacy state**: State lives in `~/.local/state/herdr-conductor/`, completely isolated from `~/.local/state/agent-ticket-worktree/`.
- **No silent auto-merge/push in interactive mode**: Final branch merge-back and push are explicit, gated operations.

---

## 2. System Architecture

### 2.1 High-Level Architecture

```mermaid
flowchart TD
    subgraph Surfaces["Leader Surfaces (Configurable Profile)"]
        App["Antigravity App (e.g. Gemini 4 Neon High)"]
        Cli["Herdr-Hosted Leader CLI (agy / codex / claude / droid)"]
        Unattended["herdr-conductor run <ticket.md> (Detached Supervisor)"] --> Cli
    end

    App -->|"stdio MCP"| MCP["herdr-conductor mcp (Stateless Control Plane)"]
    Cli -->|"stdio MCP"| MCP

    subgraph Core["herdr-conductor Core (Python 3.12)"]
        Cfg["Layered TOML Config & Profile Resolver"]
        State["Run State, Locks & Dispatches (~/.local/state/herdr-conductor)"]
        Git["Worktree Manager & Git Guardrails"]
        RT["Runtime Adapters (agy / codex / droid / opencode / generic)"]
        HerdrClient["Herdr CLI/Socket Client"]
    end

    MCP --> Cfg
    MCP --> State
    MCP --> Git
    MCP --> RT
    MCP --> HerdrClient

    HerdrClient -->|"herdr api / worktree / pane / agent"| Herdr["Herdr Server (Single Persistent Process)"]

    subgraph WS["Herdr Workspaces & Panes"]
        PW["Primary Worktree (shared Workers + Single-Writer Guard)"]
        WW1["Worker Worktree A (isolated: Astra)"]
        WW2["Worker Worktree B (isolated: DeepSeek)"]
    end

    Herdr --> PW
    Herdr --> WW1
    Herdr --> WW2

    PW -->|"attempt output/result.md"| State
    WW1 -->|"attempt output/result.md"| State
    WW2 -->|"attempt output/result.md"| State

    UI["herdr-conductor ui (Gum TUI) / CLI"] --> State
    UI --> HerdrClient
```

### 2.2 Dual Leader Surface Semantics

| Aspect | Antigravity App Leader | Herdr-Hosted CLI Leader | Unattended Ticket Run (`herdr-conductor run`) |
| :--- | :--- | :--- | :--- |
| **Leader Identity** | Current Antigravity App conversation (model chosen in App, e.g. Gemini 4 Neon High) | Interactive CLI running inside a Herdr pane (launched via configured Leader Profile) | Detached supervisor spawns Herdr workspace + Leader pane from Leader Profile |
| **MCP Connection** | `~/.gemini/config/mcp_config.json` → `herdr-conductor mcp` | CLI's MCP config (`agy mcp`, `codex mcp`, etc.) → `herdr-conductor mcp` | Same as Herdr-Hosted CLI Leader |
| **Herdr Context (`HERDR_ENV`)** | Absent (`HERDR_ENV` unset); uses `config.herdr.session` (or default session) and explicit `repo_dir` parameter | Present (`HERDR_WORKSPACE_ID`, `HERDR_PANE_ID`); auto-inherits session and protects Leader's own pane from close/kill | Present; supervisor records `leader_pane_id` in `state.json` and monitors Leader completion |
| **Disconnect Survival** | Closing/restarting App exits `stdio` MCP process, while Workers keep running in Herdr; the same Leader reclaims with its `leader_id` and reconciles before resuming. A new conversation needs an approved takeover ([ADR-0005](./docs/adr/0005-worktree-access-and-leader-ownership.md)) | Same; Leader pane stays live in Herdr | Supervisor stays detached via `start_new_session=True` |
| **Finalization Default** | `merge_back = false`, `merge_push = false` (explicit `finalize_run`) | `merge_back = false`, `merge_push = false` | Configurable (`--merge-back`, `--merge-push`, `--cleanup`) |

---

## 3. Configuration Model

Within the user-approved limits in ADR-0007, configuration uses layered TOML files (matching Herdr and Codex conventions), merged from lowest to highest priority:

1. Built-in defaults
2. Global user config: `~/.config/herdr-conductor/config.toml` (overridable via `HERDR_CONDUCTOR_CONFIG`)
3. Repository override: `<repo_root>/.herdr-conductor.toml`
4. Environment variables (`HERDR_CONDUCTOR_*`) / CLI flags
5. Per-call MCP overrides (e.g., overriding `model` or `effort` on `spawn_worker`)

### 3.1 Example `~/.config/herdr-conductor/config.toml`

```toml
schema_version = 1

[herdr]
# Optional named Herdr session (empty = default session).
session = ""
trust_repository = false
start_timeout_ms = 60000
prompt_confirm_timeout_ms = 30000

[defaults]
leader = "neon-leader"
dispatch_timeout_sec = 7200
default_wait_sec = 120
blocked_timeout_sec = 3600
merge_back = false
merge_push = false
cleanup = false
# Optional default validation command; usually overridden in <repo>/.herdr-conductor.toml
validate_cmd = ""

[limits]
max_concurrent_workers = 3
max_total_workers = 12
max_dispatches = 30
max_attempts_per_dispatch = 2
max_review_rounds = 3
max_run_duration_sec = 14400
max_consecutive_failures = 3

[profiles.neon-leader]
model_family = "gemini"
runtime = "agy"
model = "gemini-4-neon"
effort = "high"
args = []
tags = ["leader", "architecture", "planning", "integration", "review"]
description = "Flagship 1M-context reasoning model for architecture, planning, and orchestration."

[profiles.astra-heavy]
model_family = "gpt"
runtime = "codex"
model = "gpt-6.3-astra"
effort = "xhigh"
args = []
sandbox = "workspace-write"
tags = ["heavy-coding", "refactor", "debugging", "cross-review"]
description = "Heavyweight agentic coder for complex multi-file changes, hard bugs, and adversarial review."

[profiles.deepseek-batch]
model_family = "deepseek"
runtime = "codex"
codex_profile = "deepseek"     # Uses ~/.codex/deepseek.config.toml + [model_providers.deepseek]
model = "deepseek-v4-pro"
args = []
sandbox = "workspace-write"
tags = ["batch-coding", "tests", "migration", "explore"]
description = "High-throughput economical Worker via Codex provider profile."

[profiles.deepseek-opencode]
model_family = "deepseek"
runtime = "opencode"
model = "deepseek/deepseek-v4-flash"
tags = ["batch-coding", "explore", "fast"]
description = "Alternative DeepSeek Worker hosted on OpenCode runtime."

[profiles.opus-reviewer]
model_family = "claude"
runtime = "droid"
model = "claude-opus-5-5"
effort = "high"
autonomy = "high"
tags = ["cross-review", "final-audit"]
description = "Independent cross-family code reviewer via Droid."

[profiles.luna-merger]
model_family = "gpt"
runtime = "codex"
model = "gpt-6-luna"
effort = "high"
args = []
sandbox = "workspace-write"
tags = ["merge", "conflict-resolution", "report"]
description = "Fast merge conflict resolution and summary reporting."

# Optional declarative custom runtime for any of Herdr's 24 supported agent kinds:
# [runtimes.custom_kimi]
# herdr_kind = "kimi"
# argv_template = ["--model", "{model}"]
# env = { KIMI_API_KEY_REF = "env:KIMI_API_KEY" }
```

### 3.2 Codex DeepSeek Provider Setup (Default Zero-Extra-CLI Path)

When using `profiles.deepseek-batch` on the `codex` runtime, Herdr Conductor leverages the existing Codex Herdr integration (`v10`) and `~/.codex/` provider config:

```toml
# ~/.codex/config.toml
[model_providers.deepseek]
name = "DeepSeek"
base_url = "https://api.deepseek.com"
wire_api = "responses"
env_key = "DEEPSEEK_API_KEY"
```

```toml
# ~/.codex/deepseek.config.toml
model_provider = "deepseek"
model = "deepseek-v4-pro"
```

To switch Runtimes, select a verified compatible Profile. Resolve the model family from trusted configuration after overrides. An unknown family cannot satisfy independent review.

### 3.3 Repository-Level Override (`<repo>/.herdr-conductor.toml`)

```toml
[project]
project_dir = "backend"                  # Subdirectory relative to repo root where Workers start
validate_cmd = "python3 -m pytest -q"
base_ref = "main"
merge_remote = "origin"

[limits]
max_concurrent_workers = 2
```

---

Repository settings are proposals subject to the allowlist in ADR-0007. Resolve and persist approved policy before launching a Worker. Only trusted user settings can enable permission bypass. A repository cannot approve its own validation command or publication destination.

## 4. Runtime Adapter Specification

Every supported CLI is encapsulated behind a `RuntimeAdapter` Python protocol so the orchestration core remains runtime-agnostic:

```python
class RuntimeAdapter(Protocol):
    kind: str  # Passed to `herdr agent start --kind <kind>`

    def prepare_run_files(self, run_dir: Path, profile: ProfileConfig) -> dict[str, Path]: ...
    def build_launch_args(
        self,
        profile: ProfileConfig,
        run_dir: Path,
        extra_dirs: list[Path],
        prepared_files: dict[str, Path],
    ) -> list[str]: ...
    def capabilities(self, profile: ProfileConfig) -> RuntimeCapabilities: ...
    def observe(self, worker: Worker, dispatch: Dispatch) -> RuntimeObservation: ...
    def cancel(self, worker: Worker) -> CancellationObservation: ...
```

Use ADR-0008 for the observation contract and conformance checks. The adapter keeps screen and transcript heuristics private. Launch arguments receive only approved paths. The controller uses the Run directory internally for preparation. The matrix below lists proposed mappings pending live verification.

### 4.1 Built-in Adapter Matrix

| Runtime (`kind`) | Launch Flag Mapping | Attempt Output Grant | Anti-False-Idle Guard | Native Session Transcript |
| :--- | :--- | :--- | :--- | :--- |
| **`agy`** | `--model <m> --effort <e> --add-dir <dir>` + `args` | `--add-dir <output_dir>` | Prompt-box anchor (`───`/`>`) + spinner/cancel hints + **background subagent/task tray detector** (ported from `agent-ticket-worktree.sh`) | `~/.gemini/antigravity-cli/brain/<sid>/.system_generated/logs/transcript*.jsonl` |
| **`codex`** | `[-p <codex_profile>] -m <m> -c model_reasoning_effort="<e>" -c check_for_update_on_startup=false -s <sandbox> --add-dir <dir>` + `args` | `--add-dir <output_dir>` | Prompt-box (`───`) + `enter to steer`/`tab to queue`/`esc to interrupt` + spinner regex | `~/.codex/sessions/*/*/*/rollout-*<sid>.jsonl` |
| **`droid`** | `--settings <run_dir>/droid-settings-<worker>.json --auto <autonomy>` + `args` (merges user `~/.factory/settings.json`) | Prompt path + workspace/autonomy | Box (`╭───`/`╰───`) + background sub-droid footer (`N droids working`) | `~/.factory/sessions/**/<sid>.jsonl` + child `callingSessionId` files |
| **`opencode`** | Model/provider flags or per-run env/config pointing to `profile.model` | CWD / allowed path | OpenCode TUI spinner/working indicator + Herdr `opencode` integration plugin | OpenCode session storage lookup (fallback: `herdr agent read --source recent-unwrapped`) |
| **`generic`** | Declarative `herdr_kind` + `argv_template` + `env` | Template placeholder `{output_dir}` | Relies on Herdr status + result-file fingerprint quiet window | Fallback to `herdr agent read --source recent-unwrapped` |

> **Herdr Integration Check**: `herdr-conductor doctor` runs `herdr integration status` and warns if any configured Profile's Runtime is missing its Herdr hook (for example, prompting `herdr integration install antigravity-cli` or `herdr integration install opencode`).

---

## 5. MCP Tool Surface (`herdr-conductor mcp`)

All tools return structured JSON. Output payloads are intentionally compact so the Leader's context window never suffers from raw terminal scrollback bloat ([ADR-0003](./docs/adr/0003-async-bounded-wait-and-file-marker-handoff.md)).

### 5.1 Tool Catalog

Common inputs are omitted from individual rows. All mutations take a stable `idempotency_key` and accept an `approval_id` when a scoped decision is required. Run mutations require `leader_id` and current `generation`, except initial creation and claim requests governed by ADR-0005. Read-only observers can inspect status and results. A request requiring user direction records a pending approval without executing the requested action. Return its ID and CLI command. After approval submit a new request key referencing the decision. Replays of the original request remain pending-response records. A wait may observe without ownership, but only an authorized controller may persist transitions. Use ADR-0004 for retries and ADR-0005 for takeover. Every refusal returns a reason, blocking resource IDs where applicable and safe next actions.

| Tool | Purpose | Key Inputs | Key Outputs |
| :--- | :--- | :--- | :--- |
| `list_profiles` | Discover configured Leader & Worker Profiles and routing tags | `tag?` | `default_leader`, `profiles[]` (`name`, `runtime`, `model`, `effort`, `tags`, `description`) |
| `doctor_status` | Verify Herdr server reachability, integrations, and CLI availability | `profiles?[]` | `ok`, `herdr_status`, `capabilities`, `integrations`, `warnings[]`, `errors[]` |
| `init_run` | Create a Run with approved policy and initial Leader claim: creates `RUN_DIR`, `Primary Worktree`, branch, and Herdr workspace | `leader_id`, `repo_dir`, `goal_slug`, `goal_summary`, `mode?`, `required_deliverables?[]`, `base_ref?`, `branch?`, `project_dir?`, `validate_cmd?`, `herdr_session?` | `run_id`, `run_dir`, `branch`, `base_sha`, `primary_worktree`, `workspace_id`, `generation`, `policy_id` |
| `claim_run` / `release_run` | Acquire, reclaim, explicitly take over or release leadership | `run_id`, `leader_id`, `takeover?`, `approval_id?` or current generation | `owner`, `generation`, `pending_approval_id?` |
| `reconcile_run` | Compare persisted intent with live Herdr, Git and artifact evidence | `run_id` | `recovered[]`, `uncertain[]`, `reservations[]` |
| `reserve_primary` / `release_primary` | Coordinate direct Leader edits and inspect resulting changes | `run_id`, `reason` or `reservation_id` | `reservation_id`, `checkout_state` |
| `cancel_dispatch` | Request stop and reconcile termination | `run_id`, `dispatch_id` | `state`, `reservation_held` |
| `get_run_status` | Inspect full Run topology (ideal for reattaching after App restart) | `run_id` | `status`, `branch`, `head_sha`, `workers[]`, `dispatches[]`, `reservations[]`, `owner`, `budgets`, `evidence[]`, `mode`, `completion?`, `pending_approvals[]` |
| `spawn_worker` | Split a Herdr pane (or create a `Worker Worktree` if `isolated`), launch a Profile's Runtime, apply approved trust policy, and wait until ready | `run_id`, `worker_name`, `profile`, `isolation` (`"shared"` \| `"isolated"`), `access` (`"read-only"` \| `"write"`), `model_override?`, `effort_override?` | `worker_id`, `herdr_agent_name`, `pane_id`, `worktree_path`, `branch`, `profile`, `status` |
| `list_workers` | List live and historical Workers in a Run with live Herdr statuses | `run_id` | `workers[]` (`worker_id`, `profile`, `isolation`, `access`, `live_status`, `pane_id`, `branch`) |
| `close_worker` | Gracefully close a Worker pane (refuses to close caller's own `HERDR_PANE_ID`) | `run_id`, `worker_id`, `remove_worker_worktree?` | `closed`, `worktree_removed` |
| `dispatch_task` | Generate a Task Packet and submit asynchronously | `run_id`, `worker_id`, `objective`, `deliverable_id?`, `supersedes?`, `review_change_id?`, `scope[]`, `non_goals[]`, `acceptance_criteria[]`, `verification[]`, `instructions_md?`, `allow_commit?`, `timeout_sec?`, `retry_of?` | `dispatch_id`, `attempt`, `task_path`, `result_path`, `state` |
| `wait_dispatches` | Bounded observation, early return on intervention or uncertainty | `run_id`, `dispatch_ids[]`, `wait_sec?`, `return_on?` (all or any) | `dispatches[]` with ADR-0004 state, attempt, elapsed time, marker, summary, Git evidence, result path and optional attach hint |
| `read_dispatch_result` | Read full Markdown result file or bounded diff of a Dispatch on demand | `run_id`, `dispatch_id`, `include_diff?`, `max_chars?` | `result_md`, `diff?`, `transcript_tail?` |
| `run_validation` | Run approved checks or exploratory command | `run_id`, `cmd?`, `worker_id?` | `validation_id`, `scope`, `category`, `passed`, `head_sha`, `exit_code`, `output_tail`, `log_path` |
| `record_review` | Link a completed independent review to the reviewed revision | `run_id`, `dispatch_id`, `head_sha`, `verdict`, `findings[]` | `review_id`, `eligible`, `reasons[]` |
| `integrate_worker` | Merge a pinned Worker commit or conclude a recorded conflict | `run_id`, `worker_id`, `expected_head_sha`, `resolution?` (continue or abort) | `integration_id`, `status`, `new_head_sha`, `conflict_files[]`, `diff_stat` |
| `finalize_run` | Verify evidence and execute approved actions | `run_id`, `expected_head_sha`, `target_branch?`, `merge_back`, `merge_push`, `cleanup` | `merged`, `target_old`, `target_new`, `pushed`, `cleaned`, `summary`, `pending_approval_id?` |
| `complete_run` | Verify and seal a read-only Run | `run_id` | `status`, `base_sha`, `manifest[]` |
| `cleanup_run` | Safe cleanup of Worker Worktrees, Primary Worktree, Herdr workspaces, and merged local branches | `run_id`, `remove_worktrees`, `close_workspaces`, `delete_branches` | `removed[]`, `kept[]`, `warnings[]` |

### 5.2 Dispatch Settlement & Guard Loop (Inside `wait_dispatches`)

1. Before sending, persist the ADR-0004 intent, Worker and Runtime session IDs, transcript baseline, attempt, reservations, before-HEAD, checkout fingerprint, submission time and absolute deadline. The controller generates the task, Git rules, exact output path and allowed markers. Shared commits default off. Isolated commits default on.
2. `dispatch_task` sends a short pointer through `herdr agent prompt`. On `agent_prompt_stalled`, inspect correlated evidence within the confirmation budget. Return `uncertain` if admission cannot be proved. Waiting never resends a prompt.
3. Combine Herdr status with adapter observations. Debounce live intervention for three seconds and return a redacted visible tail and attach hint. Bound polling by the smaller of requested wait and client time budget with response margin. Return current state and activity on expiry. Persist deadlines independently of each wait.
4. After idle or done, require a quiet grace interval with no background activity and a stable result. Resume observation on renewed activity. Require a fenced JSON object followed by a matching final non-empty marker. A settled invalid result fails. A live prompt remains `blocked`, a verified BLOCKED report ends as `reported_blocked`.
5. Verify expected branch and checkout identity. Check HEAD for no-commit assignments and dirty fingerprint for readers. Record actual changed files, commits ahead and dirtiness for isolated Workers. Unexpected changes fail the attempt and quarantine the checkout. Store the observed outcome before releasing reservations.

Example result suffix after the Markdown summary

````markdown
```json
{"dispatch_id":"d-002","attempt":1,"outcome":"ready","verification":[{"command":"pytest tests/test_retry.py","exit_code":0}],"unresolved_issues":[]}
```
DISPATCH: READY
````

Use `outcome="blocked"` with `DISPATCH: BLOCKED` for an incomplete assignment. For publication review, `review_change_id` identifies the same change across fixes. The task requires an additional `verdict` (approve or request_changes) and `findings` array with severity, description and resolution status. A READY review with missing or malformed fields fails. Only an approving verdict with no unresolved non-trivial findings qualifies. Worker verification is informational. Conductor checks identity, schema and Git evidence independently.

---

## 6. Worktree Isolation & Git Guardrails

Per [ADR-0002](./docs/adr/0002-dual-worktree-isolation-with-single-writer-guard.md), every Run supports two complementary isolation modes:

### 6.1 Mode Rules & Invariants

| Mode | Worktree & Branch | Concurrency Rule | Commit Rule | Integration |
| :--- | :--- | :--- | :--- | :--- |
| **`shared` (read-only)** | `Primary Worktree` (`conductor/<slug>`) | Parallel readers only while no exclusive reservation exists, subject to cap | Forbidden (`HEAD` and dirty fingerprint checked) | None |
| **`shared` (write)** | `Primary Worktree` (`conductor/<slug>`) | **Single-Writer Guard**: max 1 active `shared` write Dispatch per Run; a 2nd concurrent call is rejected with an actionable error suggesting `isolated` | Forbidden by default (`allow_commit=false`); explicit `allow_commit=true` allowed for designated commit step | Already in Primary Worktree |
| **`isolated` (write)** | `Worker Worktree` (`conductor/<slug>--w-<worker>`) created via `herdr worktree create --base <primary_head>` | Parallel up to `max_concurrent_workers` | Allowed on the temporary sub-branch; **push and touching target branches forbidden** | Explicit `integrate_worker` into Primary Worktree |

ADR-0005 governs every operation, including validation, Leader edits, integration and cleanup. Capture a clean committed primary base under reservation before isolated launch. Reject stale bases unless the Leader explicitly selects an earlier committed revision. A surviving Worker retains its reservation across disconnects.

### 6.2 `integrate_worker` & Conflict Handling

1. Reserve source and primary together. Require quiescence, clean checkouts, expected branches, common Git directory, completed assignment and exact source tip.
2. Persist integration ID, Worker ID, source base and tip, primary before SHA, strategy and intent. Merge the pinned commit with `git merge --no-ff`. Defer squash and cherry-pick until strategy-specific provenance and cleanup checks exist.
3. On conflict, persist `integration_conflict`, paths and reservations. Permit inspection and a designated resolver only. Verify original parents and resulting ancestry on continue, or restoration of the recorded baseline on explicit abort. Never silently reset. Reconcile ambiguous outcomes before retry.
4. Record the resulting primary SHA, status and diff. Invalidate stale evidence. Remove resources only through ownership-checked cleanup.

### 6.3 `finalize_run` Safety Gate

Apply [ADR-0006](./docs/adr/0006-validation-evidence-and-finalization-policy.md) under exclusive lifecycle and target reservations.

1. Require clean primary, pinned HEAD, integrated source ancestry, no unresolved operations and independent review of the exact revision. Verify author and reviewer families from recorded Profiles. Recheck every integrated source tip against HEAD. Only never-integrated tips can be excluded by explicit user decision. Derive review identity, verdict and findings from the saved evidence specified in ADR-0006.
2. Check the complete required validation record. Reuse valid evidence. Run missing or stale required checks if authorized under the existing Reservation, then recheck all gates. Worker checks and custom commands never qualify. No ordinary MCP argument can waive policy.
3. Compare local and applicable remote identities and refs against the baselines recorded under ADR-0006. Unexpected movement requires a target-movement approval even if fast-forwardable. Return `catch_up_required` as well for divergence. Integrate target changes on the Run branch, then repeat review and validation.
4. Verify each requested action against user authorization. Require the old target to be an ancestor of the approved commit for both target forms. Equality needs no update. Fast-forward the clean target checkout with `git merge --ff-only` or use old-SHA compare-and-swap via `git update-ref` for an unchecked-out ref. Pin the approved commit. Push only after local update or verified equality, without rewriting history. Use the ancestry check and explicit lease from ADR-0006 to enforce the approved destination and old SHA at push time. Verify the remote tip.
5. Persist each step separately. Preserve work on partial failure. All cleanup paths, including Worker close, check identity, quiescence, cleanliness and ancestry in a retained branch before removal.

### 6.4 Read-only Run completion

`init_run` defaults to `mode=change`. For investigation, audit or research, `mode=read_only` pins the initial primary SHA and a nonempty set of unique `required_deliverables` IDs before work starts. Mode and scope survive takeover and cannot be converted to bypass publication gates. Admit shared readers only. Reject write grants, direct edits, validation commands, integration and publication. Require a declared `deliverable_id` on each Dispatch, with one active Attempt per deliverable and retries linked to its assignment.

Each deliverable has at most one current result. Once a deliverable has succeeded, refuse another Dispatch for it unless `supersedes` names the Dispatch that holds the current result. A verified replacement becomes current and marks the earlier result as superseded. If the replacement does not succeed, the earlier result stays current. Keep every result in history.

Store verified results and their digests in controller-owned storage. Under an exclusive lifecycle Reservation, `complete_run` requires the original clean checkout and SHA, quiescence, no unresolved operation or quarantine and exactly one current successful result per required ID. Recheck artifact integrity. A blocked or failed Attempt supplies no deliverable. Preserve history when a later retry succeeds.

Atomically record `completed` with baseline and manifest entries containing deliverable ID, Dispatch, Attempt, path and digest. Replays return the same manifest. Allow inspection and independently authorized cleanup, preserving results. Refuse new work or resume. Completion never moves refs, pushes or removes resources. An unattended supervisor uses this record as proof of read-only success.

---

## 7. On-Disk State, Concurrency Locking & Recovery

### 7.1 Directory Layout (`~/.local/state/herdr-conductor/`)

```text
~/.local/state/herdr-conductor/
├── .jobs/                                 # Detached unattended supervisor records
│   ├── launch.lock
│   └── <timestamp>-<rand>/
│       ├── job.json                       # pid, process_started, run_dir, exit_code
│       └── background.log
└── runs/
    └── <repo-name>/
        └── <slug>-<YYYYMMDDTHHMMSSZ>-<tag>/
            ├── control/
            │   ├── state.json             # Canonical Run and operation records
            │   ├── policy.json            # Approved policy snapshot
            │   ├── events.jsonl           # Redacted transition history
            │   ├── controller.json        # PID and process start identity
            │   ├── controller.lock/
            │   └── stop.lock/
            ├── controller.log
            ├── goal.md
            ├── settings/
            ├── validations/
            ├── dispatches/
            │   └── d-002/
            │       └── attempt-1/
            │           ├── task.md
            │           └── output/
            │               └── result.md
            └── transcripts/
```

Maintain a separate repository creation index and target-ref locks under the state root keyed by canonical Git common directory. Apply ADR-0007 to every path grant.

### 7.2 Locking & Crash-Recovery Guarantees

- **Atomic Writes**: All `state.json` and `job.json` updates write to a PID-suffixed temp file and `os.replace()` atomically.
- **Stale-Lock Reclaim with PID-Reuse Protection**: Reuses the proven `mkdir` + `ps -o lstart=,stat=` identity verification from `agent-ticket-worktree.sh`. A lock whose PID exited or was reused by another process is safely reclaimed via a `.reclaim` mutex.
- **Safe Kill (`herdr-conductor kill <run_id>`)**:
  - Acquires `stop.lock`, checks caller identity before persisting a stopping state under the controller lock, and verifies caller is not inside any of the Run's panes (`HERDR_PANE_ID` check).
  - If an unattended supervisor is active, freezes the process tree (`SIGSTOP` → `SIGTERM` → `SIGCONT` → `SIGKILL` fallback) so shell traps cannot defer exit.
  - Verifies every target pane's workspace checkout path matches the Run's Primary or Worker Worktree before calling `herdr pane close`.
  - Preserves all Worktrees, branches, and `RUN_DIR` artifacts for inspection or resume.
- **Leader reconnect** · Inspect status, reclaim with the same `leader_id` and reconcile before scheduling. A different Leader needs an approved takeover. Reclaiming a dead PID lock never clears operation reservations. See ADRs 0004 and 0005.

### 7.3 Execution limits and provenance

Check admission atomically and reconcile counters after reconnect. Replays consume nothing. Persist absolute deadlines. Preserve observation, reconciliation, safe stop and completion of eligible settled work. Report scope, consumption and recovery action in status. Only the user can increase limits.

| Limit | Effect at capacity | Recovery |
| --- | --- | --- |
| Concurrent Workers | Refuse additional launches only. Count live and pending Workers, retaining uncertain slots. | Confirmed closure or failed launch frees a slot automatically |
| Total Workers | Refuse new launches only. Count unique Workers. | User-approved increase |
| Attempts per assignment | Refuse additional retries for that assignment | Scoped approval |
| Review rounds per change | Refuse further rounds for that change across fix revisions | Scoped approval |
| Unique Dispatches or consecutive failures since last success | Set `needs_attention` and stop new assignments | Approved increase or user-directed recovery after rechecking limits |
| Run duration | Set `needs_attention`, stop new assignments and enforce ADR-0004 for active work | Explicit user intervention |

Dispatch and blocked deadlines apply to the affected Attempt. Never replay stopped work or extend deadlines implicitly.

Record operation and transition IDs, timestamps, task type, resolved Profile, model family, Runtime version, effort, duration, attempts, verification category and outcome, finding counts by severity and integration conflicts. Link later review and validation events by revision. Collect usage and cost only where reliably reported. Defer automatic routing.

---

## 8. CLI, Unattended Mode & Gum TUI

Installed via `uv tool install -e ~/workspace/herdr-conductor`, providing a single `herdr-conductor` binary:

| Command | Description |
| :--- | :--- |
| `herdr-conductor mcp` | Start the `stdio` MCP server (configured in Antigravity App, `agy`, `codex`, `claude`, etc.). |
| `herdr-conductor run <ticket.md> [repo_dir]` | Launch an unattended Run in a detached supervisor: creates `Primary Worktree` + Herdr workspace, starts the configured Leader Profile (`--leader`), injects the ticket + Leader instructions, and logs to `controller.log`. For read-only work use `--read-only` with repeated `--deliverable <id>`. Both modes support `--cleanup`, `--foreground` and `--resume <run_id>`. Only change Runs support `--merge-back` and `--merge-push`. |
| `herdr-conductor approve <run_id>` | Inspect pending requests and approve or reject with a reason from an interactive terminal outside Run panes. See ADRs 0005 and 0006. |
| `herdr-conductor ui` | Launch the interactive **Gum TUI** dashboard: lists Running / Interrupted / Completed Runs with live Worker counts & active Dispatches; drill down to View/Follow logs, **Attach to any Leader/Worker Herdr pane**, Close a pane, Resume, Kill Run, Cleanup worktrees, or Purge logs. |
| `herdr-conductor ls [--status ...]` | Non-interactive tabular inventory of Runs, branches, active Workers, and statuses. |
| `herdr-conductor status <run_id>` | Detailed view of one Run's Primary/Worker Worktrees, live Herdr panes, and Dispatch history. |
| `herdr-conductor attach <run_id> [worker]` | Attach directly to the Leader or a specific Worker pane (`herdr agent attach`). |
| `herdr-conductor kill <run_id>` | Safely stop supervisor + close all Run agent panes (keeping worktrees and artifacts). |
| `herdr-conductor cleanup <run_id>` | Interactive or scripted cleanup of Worker Worktrees, Primary Worktree, Herdr workspaces, and merged branches (verifying ownership so newer runs are never touched). |
| `herdr-conductor doctor` | Check `herdr` server, `herdr integration status`, installed Runtime CLIs, `gum`, `git`, and TOML config validity. |
| `herdr-conductor setup` | Initialize `~/.config/herdr-conductor/config.toml`, install/link the bundled Leader Skill, and print or apply MCP config snippets for Antigravity (`agy mcp add`) / Codex (`codex mcp add`). |

---

## 9. Bundled Leader Skill Blueprint (`skills/herdr-conductor-leader/SKILL.md`)

The repository ships a dedicated Skill loaded by the Leader (in Antigravity App or CLI) to enforce disciplined multi-model orchestration:

1. **Triage Before Delegating**:
   - Inspect the repo and clarify acceptance criteria first (leveraging Gemini 4 Neon's 1M context).
   - Use `complete_run` for read-only deliverables. For trivial 1-file edits in change Runs, execute directly rather than paying Worker startup overhead.
2. **Capability Routing Matrix**:
   - **Architecture / Spec / Integration / Final Verdict** → Leader itself (`neon-leader`).
   - **Complex multi-file implementation, subtle concurrency/state bugs, adversarial review** → `astra-heavy` (or tag `heavy-coding`).
   - **Parallel boilerplate, batch migrations, unit test suites, repo exploration** → `deepseek-batch` / `deepseek-opencode` (tag `batch-coding` / `tests`).
   - **Independent Cross-Model Audit** → Always review code with a *different* model family than the author (e.g., Neon High or Astra reviews DeepSeek; Neon High or Opus reviews Astra).
3. **Assignment** · Supply structured objectives, scope, exclusions, acceptance criteria and checks. Conductor generates the Markdown packet and marker instructions. Reserve the primary before direct edits.
4. **Worker reuse** · Prefer the same Worker for fixes to its assignment when grants permit. Use fresh context for independent review, unrelated tasks, new branches or context exhaustion. Reconcile failed or uncertain execution first.
5. **Fan-out** · Dispatch isolated assignments within limits. Wait within the client budget and surface blocked or uncertain states promptly. Never retry an ambiguous prompt blindly.
6. **Publication** · Integrate, validate and obtain fresh independent review on the integrated revision. Record the review and resolve findings before requesting authorized finalization.

---

## 10. Repository Layout, Testing & Phased Implementation Plan

### 10.1 Package Structure (`~/workspace/herdr-conductor`)

```text
herdr-conductor/
├── CONTEXT.md                        # Ubiquitous language glossary
├── SPEC.md                           # This design specification
├── docs/
│   └── adr/
│       ├── 0001-stateless-stdio-mcp-over-herdr.md
│       ├── 0002-dual-worktree-isolation-with-single-writer-guard.md
│       ├── 0003-async-bounded-wait-and-file-marker-handoff.md
│       └── …                         # ADRs 0004–0008
├── pyproject.toml                    # Python 3.12+, uv, mcp, pytest
├── skills/
│   └── herdr-conductor-leader/
│       └── SKILL.md                  # Bundled Leader orchestration SOP
├── src/
│   └── herdr_conductor/
│       ├── cli.py                    # Top-level CLI entry point
│       ├── config.py                 # Layered TOML loader & Profile resolver
│       ├── models.py                 # Typed dataclasses (Run, Worker, Dispatch, Profile)
│       ├── store.py                  # Atomic state.json, mkdir+PID locks, process-tree stop
│       ├── herdr.py                  # Herdr CLI JSON client (snapshot, worktree, pane, agent)
│       ├── git_ops.py                # Primary/Worker Worktree ops, Single-Writer Guard, integrate/finalize
│       ├── runtimes/
│       │   ├── base.py               # RuntimeAdapter protocol & shared trust-prompt/marker helpers
│       │   ├── agy.py                # Antigravity CLI adapter + background tray screen guard
│       │   ├── codex.py              # Codex CLI adapter (Astra + DeepSeek provider profiles)
│       │   ├── droid.py              # Droid adapter + per-run settings generator
│       │   ├── opencode.py           # OpenCode adapter
│       │   └── generic.py            # Declarative custom Herdr kind adapter
│       ├── engine.py                 # Core Run/Worker/Dispatch orchestration & bounded-wait loop
│       ├── mcp_server.py             # Official MCP stdio server exposing the tool catalog
│       ├── runner.py                 # Unattended detached supervisor (`herdr-conductor run`)
│       ├── ui.py                     # Gum interactive dashboard (`herdr-conductor ui`)
│       └── doctor.py                 # Environment, integration & config diagnostics
└── tests/
    ├── test_config.py
    ├── test_store_locks.py
    ├── test_runtimes_screen_guards.py # Ported + expanded TUI screen & transcript fixtures
    ├── test_git_worktree_guards.py    # Real temp Git repos: single-writer, isolated merge, conflicts, ff-only
    ├── test_engine_dispatch.py        # Fake Herdr server: bounded-wait, blocked early-return, reconnect
    ├── test_mcp_server.py             # End-to-end MCP tool invocation over stdio
    └── test_ui_and_kill.py            # Gum inventory, attach/close pane safety, kill process tree
```

### 10.2 Testing Strategy

- **Unit & Fixture Tests (Offline, Fast)**:
  - Port the TUI screen-detection (`agy` / `codex` / `droid`) and session-transcript parsing edge cases directly into `test_runtimes_screen_guards.py`.
  - Test `store.py` lock contention, stale-PID reclaim, and `stop.lock` / caller-pane exclusion.
- **Real Git Integration Tests**:
  - Exercise `Primary Worktree` + parallel `Worker Worktree` creation, Single-Writer Guard rejection, clean integration, merge conflict surfacing, catch-up merge + re-validation, and fast-forward push against local bare Git remotes.
- **Fake Herdr Contract Tests**:
  - Mock `herdr` CLI JSON responses to verify `wait_dispatches` bounded-wait heartbeats, `blocked` immediate surfacing, `agent_prompt_stalled` recovery, and post-disconnect reattach.
- **Live Smoke Test (Local Machine)**:
  - Run `herdr-conductor doctor`, connect `herdr-conductor mcp` to Antigravity App (Gemini 4 Neon High) and Herdr `agy` CLI, spawn 1 Astra (`codex`) + 1 DeepSeek (`codex --profile deepseek`) Worker in parallel `isolated` mode on a scratch repo, integrate both, validate, obtain a fresh read-only Gemini review via AGY, finalize locally and clean up. Verify reviewer independence from all authors. See ticket 16 for substitute and deferral rules.

- **Failure injection** · Apply the [shared matrix](./tickets/README.md#failure-injection-matrix) to each operation in its owning ticket.
- **Concurrency and policy** · Race readers, writers, validation, takeover, stop and cleanup. Reject stale generations, budget overruns, unsafe repository overrides, sibling artifacts, stale reviews and exploratory validation substituted for required checks. Test attempts to clean dirty or unmerged branches.
- **Runtime conformance** · Run the ADR-0008 suite for each supported version and record unverified capabilities explicitly.

### 10.3 Phased Implementation Roadmap

| Phase | Deliverable | Exit criteria |
| --- | --- | --- |
| 0 · Feasibility | Minimal stdio MCP, Herdr and one Codex Worker in a scratch repository | Prove CLI launch, collection and session recovery. Characterize waits, grants and reuse. Record App or DeepSeek access gaps for retest in ticket 16. |
| 1 · Reliable serial execution | Durable state, policy, ownership, budgets, shared checkout, read-only completion, validation and basic diagnostics | Inject disconnects during submission and resume without duplicate execution or lost reservations. |
| 2 · Parallel MVP | Two isolated Workers, merge-only integration, AGY reviewer, setup, gated publication and cleanup | Resolve conflicts, revalidate after catch-up, recover partial publication and pass ticket 16 after ticket 17. |
| 3 · Runtime expansion | Droid, OpenCode and generic Worker adapters | Each passes conformance for advertised capabilities. Begin the shared suite and AGY after ticket 09 to support Phase 2. |
| 4 · Unattended operation | Detached supervisor, Gum dashboard, human takeover and resume | Verify deadlines, safe interruption, recovery and multi-worktree cleanup end to end. |
