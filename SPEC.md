# Herdr Conductor — Project Design Specification

> **Status**: Draft v1.0 (Aligned via `/grill-with-docs`)  
> **Project Root**: `~/workspace/herdr-conductor`  
> **Companion Docs**: [CONTEXT.md](./CONTEXT.md) · [ADR-0001](./docs/adr/0001-stateless-stdio-mcp-over-herdr.md) · [ADR-0002](./docs/adr/0002-dual-worktree-isolation-with-single-writer-guard.md) · [ADR-0003](./docs/adr/0003-async-bounded-wait-and-file-marker-handoff.md)

---

## 1. Overview & Goals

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

    PW -->|"dispatches/*.result.md"| State
    WW1 -->|"dispatches/*.result.md"| State
    WW2 -->|"dispatches/*.result.md"| State

    UI["herdr-conductor ui (Gum TUI) / CLI"] --> State
    UI --> HerdrClient
```

### 2.2 Dual Leader Surface Semantics

| Aspect | Antigravity App Leader | Herdr-Hosted CLI Leader | Unattended Ticket Run (`herdr-conductor run`) |
| :--- | :--- | :--- | :--- |
| **Leader Identity** | Current Antigravity App conversation (model chosen in App, e.g. Gemini 4 Neon High) | Interactive CLI running inside a Herdr pane (launched via configured Leader Profile) | Detached supervisor spawns Herdr workspace + Leader pane from Leader Profile |
| **MCP Connection** | `~/.gemini/config/mcp_config.json` → `herdr-conductor mcp` | CLI's MCP config (`agy mcp`, `codex mcp`, etc.) → `herdr-conductor mcp` | Same as Herdr-Hosted CLI Leader |
| **Herdr Context (`HERDR_ENV`)** | Absent (`HERDR_ENV` unset); uses `config.herdr.session` (or default session) and explicit `repo_dir` parameter | Present (`HERDR_WORKSPACE_ID`, `HERDR_PANE_ID`); auto-inherits session and protects Leader's own pane from close/kill | Present; supervisor records `leader_pane_id` in `state.json` and monitors Leader completion |
| **Disconnect Survival** | Closing/restarting App exits `stdio` MCP process, while Workers keep running in Herdr; next session reattaches via `get_run_status` / `wait_dispatches` | Same; Leader pane stays live in Herdr | Supervisor stays detached via `start_new_session=True` |
| **Finalization Default** | `merge_back = false`, `merge_push = false` (explicit `finalize_run`) | `merge_back = false`, `merge_push = false` | Configurable (`--merge-back`, `--merge-push`, `--cleanup`) |

---

## 3. Configuration Model

Configuration uses layered TOML files (matching Herdr and Codex conventions), merged from lowest to highest priority:

1. Built-in defaults
2. Global user config: `~/.config/herdr-conductor/config.toml` (overridable via `HERDR_CONDUCTOR_CONFIG`)
3. Repository override: `<repo_root>/.herdr-conductor.toml`
4. Environment variables (`HERDR_CONDUCTOR_*`) / CLI flags
5. Per-call MCP overrides (e.g., overriding `model` or `effort` on a specific `spawn_worker` or `dispatch_task`)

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
max_concurrent_workers = 3
dispatch_timeout_sec = 7200
default_wait_sec = 120
blocked_timeout_sec = 3600
merge_back = false
merge_push = false
cleanup = false
# Optional default validation command; usually overridden in <repo>/.herdr-conductor.toml
validate_cmd = ""

[profiles.neon-leader]
runtime = "agy"
model = "gemini-4-neon"
effort = "high"
args = ["--dangerously-skip-permissions"]
tags = ["leader", "architecture", "planning", "integration", "review"]
description = "Flagship 1M-context reasoning model for architecture, planning, and orchestration."

[profiles.astra-heavy]
runtime = "codex"
model = "gpt-6.3-astra"
effort = "xhigh"
args = ["--approve-for-me"]
sandbox = "workspace-write"
tags = ["heavy-coding", "refactor", "debugging", "cross-review"]
description = "Heavyweight agentic coder for complex multi-file changes, hard bugs, and adversarial review."

[profiles.deepseek-batch]
runtime = "codex"
codex_profile = "deepseek"     # Uses ~/.codex/deepseek.config.toml + [model_providers.deepseek]
model = "deepseek-v4-pro"
args = ["--approve-for-me"]
sandbox = "workspace-write"
tags = ["batch-coding", "tests", "migration", "explore"]
description = "High-throughput economical Worker via Codex provider profile."

[profiles.deepseek-opencode]
runtime = "opencode"
model = "deepseek/deepseek-v4-flash"
tags = ["batch-coding", "explore", "fast"]
description = "Alternative DeepSeek Worker hosted on OpenCode runtime."

[profiles.opus-reviewer]
runtime = "droid"
model = "claude-opus-5-5"
effort = "high"
autonomy = "high"
tags = ["cross-review", "final-audit"]
description = "Independent cross-family code reviewer via Droid."

[profiles.luna-merger]
runtime = "codex"
model = "gpt-6-luna"
effort = "high"
args = ["--approve-for-me"]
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

Switching DeepSeek to OpenCode later requires changing only the Profile's `runtime = "opencode"` (or pointing routing at `deepseek-opencode`), with zero changes to Leader skills or MCP calls.

### 3.3 Repository-Level Override (`<repo>/.herdr-conductor.toml`)

```toml
[project]
project_dir = "backend"                  # Subdirectory relative to repo root where Workers start
validate_cmd = "python3 -m pytest -q"
base_ref = "main"
merge_remote = "origin"

[defaults]
max_concurrent_workers = 4
```

---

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
    def detect_trust_prompt(self, visible_screen: str) -> bool: ...
    def is_screen_working(self, visible_screen: str) -> bool: ...
    def find_session_file(self, session_id: str) -> Path | None: ...
    def session_fingerprint(self, session_id: str) -> str: ...
    def extract_final_output(self, session_id: str, start_line: int) -> str | None: ...
```

### 4.1 Built-in Adapter Matrix

| Runtime (`kind`) | Launch Flag Mapping | Writable `RUN_DIR` Grant | Anti-False-Idle Guard | Native Session Transcript |
| :--- | :--- | :--- | :--- | :--- |
| **`agy`** | `--model <m> --effort <e> --add-dir <dir>` + `args` | `--add-dir <RUN_DIR>` | Prompt-box anchor (`───`/`>`) + spinner/cancel hints + **background subagent/task tray detector** (ported from `agent-ticket-worktree.sh`) | `~/.gemini/antigravity-cli/brain/<sid>/.system_generated/logs/transcript*.jsonl` |
| **`codex`** | `[-p <codex_profile>] -m <m> -c model_reasoning_effort="<e>" -c check_for_update_on_startup=false -s <sandbox> --add-dir <dir>` + `args` | `--add-dir <RUN_DIR>` | Prompt-box (`───`) + `enter to steer`/`tab to queue`/`esc to interrupt` + spinner regex | `~/.codex/sessions/*/*/*/rollout-*<sid>.jsonl` |
| **`droid`** | `--settings <run_dir>/droid-settings-<worker>.json --auto <autonomy>` + `args` (merges user `~/.factory/settings.json`) | Prompt path + workspace/autonomy | Box (`╭───`/`╰───`) + background sub-droid footer (`N droids working`) | `~/.factory/sessions/**/<sid>.jsonl` + child `callingSessionId` files |
| **`opencode`** | Model/provider flags or per-run env/config pointing to `profile.model` | CWD / allowed path | OpenCode TUI spinner/working indicator + Herdr `opencode` integration plugin | OpenCode session storage lookup (fallback: `herdr agent read --source recent-unwrapped`) |
| **`generic`** | Declarative `herdr_kind` + `argv_template` + `env` | Template placeholder `{run_dir}` | Relies on Herdr status + result-file fingerprint quiet window | Fallback to `herdr agent read --source recent-unwrapped` |

> **Herdr Integration Check**: `herdr-conductor doctor` runs `herdr integration status` and warns if any configured Profile's Runtime is missing its Herdr hook (for example, prompting `herdr integration install antigravity-cli` or `herdr integration install opencode`).

---

## 5. MCP Tool Surface (`herdr-conductor mcp`)

All tools return structured JSON. Output payloads are intentionally compact so the Leader's context window never suffers from raw terminal scrollback bloat ([ADR-0003](./docs/adr/0003-async-bounded-wait-and-file-marker-handoff.md)).

### 5.1 Tool Catalog

| Tool | Purpose | Key Inputs | Key Outputs |
| :--- | :--- | :--- | :--- |
| `list_profiles` | Discover configured Leader & Worker Profiles and routing tags | `tag?` | `default_leader`, `profiles[]` (`name`, `runtime`, `model`, `effort`, `tags`, `description`) |
| `doctor_status` | Verify Herdr server reachability, integrations, and CLI availability | `profiles?[]` | `ok`, `herdr_status`, `integrations`, `warnings[]`, `errors[]` |
| `init_run` | Create or attach to a Run: creates `RUN_DIR`, `Primary Worktree`, branch, and Herdr workspace | `repo_dir`, `goal_slug`, `goal_summary`, `base_ref?`, `branch?`, `project_dir?`, `validate_cmd?`, `herdr_session?` | `run_id`, `run_dir`, `branch`, `base_sha`, `primary_worktree`, `workspace_id` |
| `get_run_status` | Inspect full Run topology (ideal for reattaching after App restart) | `run_id` | `status`, `branch`, `head_sha`, `workers[]`, `dispatches[]`, `active_shared_writer`, `validated_sha` |
| `spawn_worker` | Split a Herdr pane (or create a `Worker Worktree` if `isolated`), launch a Profile's Runtime, clear folder-trust dialog, and wait until ready | `run_id`, `worker_name`, `profile`, `isolation` (`"shared"` \| `"isolated"`), `access` (`"read-only"` \| `"write"`), `model_override?`, `effort_override?` | `worker_id`, `herdr_agent_name`, `pane_id`, `worktree_path`, `branch`, `profile`, `status` |
| `list_workers` | List live and historical Workers in a Run with live Herdr statuses | `run_id` | `workers[]` (`worker_id`, `profile`, `isolation`, `access`, `live_status`, `pane_id`, `branch`) |
| `close_worker` | Gracefully close a Worker pane (refuses to close caller's own `HERDR_PANE_ID`) | `run_id`, `worker_id`, `remove_worker_worktree?` | `closed`, `worktree_removed` |
| `dispatch_task` | Non-blocking submit of a self-contained Task Packet to a Worker; enforces Single-Writer Guard on `shared` writes and concurrency cap | `run_id`, `worker_id`, `title`, `instructions_md`, `expected_markers?` (default `["DISPATCH: READY", "DISPATCH: BLOCKED"]`), `allow_commit?` (default `false` for `shared`, `true` for `isolated`), `timeout_sec?` | `dispatch_id`, `task_path`, `result_path`, `status: "dispatched"` |
| `wait_dispatches` | Bounded-wait collector across 1..N Dispatches; runs anti-false-idle settlement + marker checks + Git `HEAD` guard; returns early on `blocked` or `wait_sec` expiry | `run_id`, `dispatch_ids[]`, `wait_sec?` (default `120`), `return_on?` (`"all"` \| `"any"`) | `dispatches[]`: `{dispatch_id, state: "completed"|"blocked"|"running"|"failed", marker?, elapsed_sec, summary_excerpt?, changed_files?, diff_stat?, head_moved?, result_path, attach_cmd?, visible_tail?}` |
| `read_dispatch_result` | Read full Markdown result file or bounded diff of a Dispatch on demand | `run_id`, `dispatch_id`, `include_diff?`, `max_chars?` | `result_md`, `diff?`, `transcript_tail?` |
| `run_validation` | Execute deterministic `validate_cmd` in the Primary Worktree (or a Worker Worktree) and record `validated_sha` | `run_id`, `cmd?`, `worker_id?` | `passed`, `exit_code`, `validated_sha`, `output_tail`, `log_path` |
| `integrate_worker` | Merge or cherry-pick an `isolated` Worker Worktree branch back into the Primary Worktree | `run_id`, `worker_id`, `strategy` (`"merge"` \| `"cherry-pick"` \| `"squash"`), `cleanup_worker_worktree?` | `status` (`"integrated"` \| `"conflict"`), `new_head_sha`, `conflict_files[]`, `diff_stat` |
| `finalize_run` | Verified merge-back into target branch (with optional catch-up merge + re-validation), optional non-force push, and optional cleanup | `run_id`, `target_branch?`, `merge_back`, `merge_push`, `cleanup`, `require_validation?` (default `true`) | `merged`, `target_old`, `target_new`, `pushed`, `cleaned`, `summary` |
| `cleanup_run` | Safe cleanup of Worker Worktrees, Primary Worktree, Herdr workspaces, and merged local branches | `run_id`, `remove_worktrees`, `close_workspaces`, `delete_branches` | `removed[]`, `kept[]`, `warnings[]` |

### 5.2 Dispatch Settlement & Guard Loop (Inside `wait_dispatches`)

Inherited directly from `agent-ticket-worktree.sh` and generalized across runtimes:

1. **Prompt Admission Confirmation**: `herdr agent prompt <name> <short-pointer-prompt>` sends a concise pointer instructing the Worker to read `dispatches/<id>.task.md` and write `dispatches/<id>.result.md` ending with the required marker. If Herdr returns `agent_prompt_stalled`, the controller checks `effective_status`, `session_fingerprint`, `session_mark`, and `result_file` mtime/size up to `prompt_confirm_timeout_ms` before declaring a stall.
2. **Effective Status (`effective_status`)**: Combines `herdr agent get` (`working` / `idle` / `done` / `blocked` / `unknown`) with `adapter.is_screen_working(visible_screen)` so narrow panes or background subagent trays (`agy` / `droid`) never trigger premature completion.
3. **Bounded Wait & Heartbeat**: Polls until `wait_sec` expires, all/any requested dispatches reach terminal state, or any dispatch enters `blocked`.
   - On `blocked` (after a short 3s debounce to avoid transient UI redraws): immediately returns `state="blocked"`, last 15 visible lines, and `attach_cmd: "herdr agent attach <agent_name>"`.
   - On `wait_sec` expiry while still active: returns `state="running"` with `elapsed_sec` and `session_active: true/false` (from `session_fingerprint` delta) so MCP clients never time out.
4. **Result Verification & Quiet Grace**: Once settled at `idle`/`done`, checks the last non-empty line of `dispatches/<id>.result.md` (stripping Markdown emphasis) for an expected marker. If not yet written while `session_fingerprint` is still changing, waits up to the quiet grace window before failing.
5. **Post-Dispatch Git Guard**:
   - For `shared` dispatches with `allow_commit=false`: asserts `git rev-parse HEAD == before_head_sha`; marks dispatch `failed` if `HEAD` moved unexpectedly.
   - For `isolated` dispatches: records `worker_head_sha`, `commits_ahead`, and `is_dirty`.

---

## 6. Worktree Isolation & Git Guardrails

Per [ADR-0002](./docs/adr/0002-dual-worktree-isolation-with-single-writer-guard.md), every Run supports two complementary isolation modes:

### 6.1 Mode Rules & Invariants

| Mode | Worktree & Branch | Concurrency Rule | Commit Rule | Integration |
| :--- | :--- | :--- | :--- | :--- |
| **`shared` (read-only)** | `Primary Worktree` (`conductor/<slug>`) | Unlimited parallel readers (up to `max_concurrent_workers`) | Forbidden (`HEAD` and dirty fingerprint checked) | None |
| **`shared` (write)** | `Primary Worktree` (`conductor/<slug>`) | **Single-Writer Guard**: max 1 active `shared` write Dispatch per Run; a 2nd concurrent call is rejected with an actionable error suggesting `isolated` | Forbidden by default (`allow_commit=false`); explicit `allow_commit=true` allowed for designated commit step | Already in Primary Worktree |
| **`isolated` (write)** | `Worker Worktree` (`conductor/<slug>--w-<worker>`) created via `herdr worktree create --base <primary_head>` | Parallel up to `max_concurrent_workers` | Allowed on the temporary sub-branch; **push and touching target branches forbidden** | Explicit `integrate_worker` into Primary Worktree |

### 6.2 `integrate_worker` & Conflict Handling

1. Verifies the Worker Worktree belongs to the same Git common dir and is on its expected sub-branch.
2. If the Worker left uncommitted changes in its `Worker Worktree`, rejects integration (or requires a commit first) so no untracked work is silently dropped.
3. Acquires the Run's Single-Writer lock on `Primary Worktree` and ensures `Primary Worktree` has no conflicting active `shared` write Dispatch.
4. Executes `git merge --no-ff` (or `cherry-pick` / `squash`) into `Primary Worktree`.
5. **If conflicts occur**: leaves the merge state inspectable or records conflicted file paths and returns `status="conflict"` + `conflict_files[]` to the Leader (never silently runs `git reset --hard`). The Leader can resolve conflicts directly or dispatch a `luna-merger` / `astra-heavy` Worker to resolve and conclude the merge.
6. Upon clean integration, optionally removes the `Worker Worktree`, closes its Herdr workspace, and deletes the temporary sub-branch.

### 6.3 `finalize_run` Safety Gate

1. Checks `Primary Worktree` is clean and all integrated commits are ancestors of `HEAD`.
2. If `require_validation=true` and `validated_sha != primary_head_sha`, automatically runs `validate_cmd` first; aborts on failure.
3. Checks if `target_branch` (or `<merge_remote>/<target_branch>` when `merge_push=true`) moved ahead since `base_sha`:
   - If diverged: reports `catch_up_required` so Leader (or a merge Worker) merges target into the Run branch inside `Primary Worktree` and re-runs `validate_cmd`.
4. Performs fast-forward only (`git merge --ff-only` if target is checked out in a worktree, else `git update-ref` with old-SHA CAS).
5. If `merge_push=true`: pushes without `--force` and verifies remote ref matches tip SHA.
6. If `cleanup=true`: removes remaining Worker Worktrees, Primary Worktree, Herdr workspaces, and local Run branch only after verifying ancestry in `target_branch`.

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
            ├── state.json                 # Atomic canonical Run state
            ├── controller.json            # Active lock owner {PID, STARTED}
            ├── controller.lock/           # Atomic mkdir lock (shared by MCP & CLI)
            ├── stop.lock/                 # Exclusive --kill lock
            ├── controller.log             # Structured UTC event log
            ├── goal.md                    # Initial goal or ticket snapshot
            ├── settings/                  # Generated per-worker configs (e.g. droid-settings-*.json)
            ├── dispatches/
            │   ├── 001-astra-auth.task.md
            │   ├── 001-astra-auth.result.md
            │   └── 002-deepseek-tests.task.md
            └── transcripts/
                ├── 001-astra-auth.txt
                └── 001-astra-auth.final.md
```

### 7.2 Locking & Crash-Recovery Guarantees

- **Atomic Writes**: All `state.json` and `job.json` updates write to a PID-suffixed temp file and `os.replace()` atomically.
- **Stale-Lock Reclaim with PID-Reuse Protection**: Reuses the proven `mkdir` + `ps -o lstart=,stat=` identity verification from `agent-ticket-worktree.sh`. A lock whose PID exited or was reused by another process is safely reclaimed via a `.reclaim` mutex.
- **Safe Kill (`herdr-conductor kill <run_id>`)**:
  - Acquires `stop.lock`; verifies caller is not inside any of the Run's panes (`HERDR_PANE_ID` check).
  - If an unattended supervisor is active, freezes the process tree (`SIGSTOP` → `SIGTERM` → `SIGCONT` → `SIGKILL` fallback) so shell traps cannot defer exit.
  - Verifies every target pane's workspace checkout path matches the Run's Primary or Worker Worktree before calling `herdr pane close`.
  - Preserves all Worktrees, branches, and `RUN_DIR` artifacts for inspection or resume.
- **Leader Reconnect**: Because `state.json` persists `workspace_id`, `workers[]` (`pane_id`, `herdr_agent_name`, `worktree_path`, `branch`), and `dispatches[]` (`status`, `result_path`, `session_id`, `session_mark`), restarting Antigravity App or switching from App to CLI requires only passing `run_id` to `get_run_status` / `wait_dispatches`.

---

## 8. CLI, Unattended Mode & Gum TUI

Installed via `uv tool install -e ~/workspace/herdr-conductor`, providing a single `herdr-conductor` binary:

| Command | Description |
| :--- | :--- |
| `herdr-conductor mcp` | Start the `stdio` MCP server (configured in Antigravity App, `agy`, `codex`, `claude`, etc.). |
| `herdr-conductor run <ticket.md> [repo_dir]` | Launch an unattended Run in a detached supervisor: creates `Primary Worktree` + Herdr workspace, starts the configured Leader Profile (`--leader`), injects the ticket + Leader instructions, and logs to `controller.log`. Supports `--merge-back`, `--merge-push`, `--cleanup`, `--foreground`, `--resume <run_id>`. |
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
   - For trivial 1-file edits, execute directly rather than paying Worker startup overhead.
2. **Capability Routing Matrix**:
   - **Architecture / Spec / Integration / Final Verdict** → Leader itself (`neon-leader`).
   - **Complex multi-file implementation, subtle concurrency/state bugs, adversarial review** → `astra-heavy` (or tag `heavy-coding`).
   - **Parallel boilerplate, batch migrations, unit test suites, repo exploration** → `deepseek-batch` / `deepseek-opencode` (tag `batch-coding` / `tests`).
   - **Independent Cross-Model Audit** → Always review code with a *different* model family than the author (e.g., Neon High or Astra reviews DeepSeek; Neon High or Opus reviews Astra).
3. **Self-Contained Task Packet Contract**:
   - Every `dispatch_task` prompt must specify: (a) Objective & Non-Goals, (b) Exact File Scope & Interface Contract, (c) Verification Command, (d) Git Rules (`shared` no-commit vs `isolated` commit-on-subbranch), (e) Exact Result File path and required final marker (`DISPATCH: READY` / `DISPATCH: BLOCKED`).
4. **Async Fan-out Discipline**:
   - Spawn parallel `isolated` Workers (≤ `max_concurrent_workers`), batch-submit all `dispatch_task` calls, then loop `wait_dispatches` (passing `wait_sec=120`) until all finish or surface a `blocked` pane to the user.
5. **Verification Before Integration**:
   - Never call `finalize_run` before `run_validation` passes on the integrated `Primary Worktree` `HEAD` and a cross-model review finds zero unresolved non-trivial issues.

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
│       └── 0003-async-bounded-wait-and-file-marker-handoff.md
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
  - Run `herdr-conductor doctor`, connect `herdr-conductor mcp` to Antigravity App (Gemini 4 Neon High) and Herdr `agy` CLI, spawn 1 Astra (`codex`) + 1 DeepSeek (`codex --profile deepseek`) Worker in parallel `isolated` mode on a scratch repo, integrate both, validate, and clean up.

### 10.3 Phased Implementation Roadmap

1. **Phase 1 — Core Foundation & MCP Control Plane (MVP)**
   - `pyproject.toml`, `config.py`, `models.py`, `store.py`, `herdr.py`, `git_ops.py`
   - Built-in Runtime adapters (`agy`, `codex`, `droid`, `opencode`, `generic`)
   - `engine.py` (`init_run`, `spawn_worker`, `dispatch_task`, `wait_dispatches`, `run_validation`, `integrate_worker`, `finalize_run`, `cleanup_run`)
   - `mcp_server.py` + `doctor` + `setup` + bundled `skills/herdr-conductor-leader/SKILL.md`
   - Full offline unit & Git integration test suite
2. **Phase 2 — Dual Leader Verification & Real Multi-Model Dogfooding**
   - Verify Leader in **Antigravity App** (Gemini 4 Neon High) commanding Astra + DeepSeek Workers in Herdr
   - Verify Leader in **Herdr CLI (`agy`)** commanding the same Workers via the same MCP server
   - Tune `opencode` adapter screen/session heuristics and Leader Skill routing prompts based on live runs
3. **Phase 3 — Unattended Mode & Gum TUI Dashboard**
   - `runner.py` (`herdr-conductor run <ticket.md>` detached supervisor with resume & `--kill`)
   - `ui.py` (`herdr-conductor ui` Gum dashboard for dynamic Runs, live Worker attach/close, log follow, cleanup, and purge)
   - End-to-end tests for unattended crash recovery and multi-worktree cleanup
