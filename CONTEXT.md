# Herdr Conductor

Multi-model coding agent orchestration over Herdr workspaces, pairing a configurable Leader with heterogeneous Worker agents across isolated Git worktrees.

## Language

**Leader**:
The primary decision-making agent that decomposes a goal, issues task contracts, reviews outputs, and integrates changes.
_Avoid_: Conductor, main agent, supervisor, orchestrator agent

**Worker**:
A subordinate agent instance hosted inside a Herdr pane to execute assigned work under a specific Profile.
_Avoid_: Subagent, child agent, helper

**Runtime**:
A Herdr-managed coding agent CLI kind together with its launch, readiness, and transcript semantics.
_Avoid_: Harness, CLI tool, engine

**Profile**:
A named, user-configurable preset binding a Runtime, model, reasoning effort, provider options, and capability tags.
_Avoid_: Preset, agent config, template

**Run**:
A tracked orchestration lifecycle for a single goal, owning a dedicated run directory, primary Git worktree, and Herdr workspace.
_Avoid_: Job, session, pipeline

**Dispatch**:
A single self-contained assignment sent from a Leader to a Worker within a Run, paired with a result artifact and completion marker.
_Avoid_: Turn, prompt, subtask

**Primary Worktree**:
The main Git worktree and branch owned by a Run, where serial Workers collaborate and integrated changes converge.
_Avoid_: Main repo, root worktree

**Worker Worktree**:
A temporary Git worktree and sub-branch derived from the Primary Worktree for a single isolated parallel write Worker.
_Avoid_: Child worktree, scratch branch, fork

**Attempt**:
One execution of a Dispatch with its own admission record and result directory. Replaying a request with the same key returns the existing Attempt.

**Reservation**:
A durable claim on a checkout or lifecycle operation that survives controller disconnects until the operation is reconciled.

**Run policy**:
User-approved permissions, execution limits, validation requirements and review rules for a Run.
