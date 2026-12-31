# Async bounded-wait dispatches with external Markdown marker handoff

Dispatches use a non-blocking submit (`dispatch_task`) paired with a bounded-wait collector (`wait_dispatches(ids, wait_sec=...)`) and external Markdown result files in `RUN_DIR` terminated by an explicit marker (`DISPATCH: READY` or `DISPATCH: BLOCKED`). Workers can run for 15–30+ minutes, which exceeds typical MCP client per-call timeouts, and terminal scrollback is too noisy and fragile to parse for completion or verdicts; bounded waits return `"running"` heartbeats cleanly, surface `"blocked"` panes immediately with `herdr agent attach` hints, and return only compact summaries plus `git diff --stat` to protect the Leader's context window.

## Considered Options

- **Synchronous blocking MCP call per dispatch**: simpler API surface, but breaks under MCP client tool timeouts, blocks parallel fan-out, and hides `blocked` states from interactive Leaders.
- **Parsing Worker TUI output directly**: avoids file handoff instructions, but fails under narrow-pane wrapping, alternate screens, and retries—the exact failure modes `agent-ticket-worktree.sh` eliminated with file markers and transcript fingerprints.

## Consequences

- Provide read access to the task and write access to its attempt output directory outside Git. Keep controller state private under ADR-0007. ADR-0004 distinguishes live intervention from a settled BLOCKED report.
- Leader Skills must follow a two-step async pattern (batch `dispatch_task` → loop `wait_dispatches` until terminal state) and read full `result_path` files only when needed.
