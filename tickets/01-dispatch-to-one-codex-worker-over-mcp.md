# Dispatch to one Codex Worker over MCP

> Source spec/ADR: [SPEC](../SPEC.md) §2.1, §5, §10.3 (Phase 0) · [ADR-0001](../docs/adr/0001-stateless-stdio-mcp-over-herdr.md) · [ADR-0003](../docs/adr/0003-async-bounded-wait-and-file-marker-handoff.md)

## What to build

The thinnest complete path through the system. A Leader connected to `herdr-conductor mcp` over stdio starts one Codex Worker in a Herdr pane on a scratch repository, sends it one assignment, waits in bounded steps and reads back the Markdown result.

This ticket creates the installable Python 3.12 package, the `herdr-conductor` command, the Herdr CLI client and the test harness that later tickets extend. Durable state, ownership, policy and Reservations are out of scope here. Keep the shortcuts obvious so later tickets can replace them.

## Acceptance criteria

- [ ] `uv tool install -e .` installs a `herdr-conductor` command, and `herdr-conductor mcp` starts a stdio MCP server using the official SDK.
- [ ] A Leader can launch a Codex Worker, submit an assignment without blocking, wait with a bounded timeout and read the result, all through MCP tools.
- [ ] The Worker starts through Herdr in a pane that Conductor created. No second persistent process is introduced.
- [ ] The Worker receives a short pointer to a generated task file and writes its result outside the Git checkout, ending in `DISPATCH: READY` or `DISPATCH: BLOCKED`.
- [ ] A wait that expires returns `running` instead of an error, and a later wait can still collect the result.
- [ ] Tool responses are structured JSON and contain no raw terminal scrollback.
- [ ] An automated test drives the whole path through a real stdio MCP client against a fake `herdr` executable. It needs no network, model or running Herdr server.
- [ ] One live run against the installed Herdr and Codex succeeds on a scratch repository. The versions and outcome are recorded in this ticket.

## Blocked by

None — can start immediately.
