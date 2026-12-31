# Stateless stdio MCP server over Herdr instead of a separate daemon

We will implement `herdr-conductor` as a stateless `stdio` MCP server backed by file-based run state (`RUN_DIR`, `state.json`, per-run locks) and the existing Herdr server, rather than running a second persistent HTTP/socket daemon. Herdr already owns long-lived terminal PTYs, process survival, and live state snapshots, so an extra daemon would add lifecycle, port, and upgrade overhead without protecting worker execution; if a Leader client disconnects mid-dispatch, Workers continue running inside Herdr and any reconnecting MCP server can reattach for observation from `RUN_DIR` and `herdr api snapshot`. Mutations require an ownership claim and reconciliation under ADRs 0004 and 0005.

## Considered Options

- **Persistent local HTTP/Unix-socket daemon + thin MCP bridge**: enables leaderless background orchestration and global cross-run rate limiting, at the cost of operating a second long-lived service alongside Herdr.

## Consequences

- Both Antigravity App and Herdr-hosted Leader CLIs connect through the same `stdio` MCP entry point; external Leaders (Antigravity App) supply `repo_dir` and optional `herdr_session` explicitly because `HERDR_ENV` is absent.
- Unattended execution relies on a detached per-run supervisor (matching `agent-ticket-gum.py`) rather than an always-on daemon.
