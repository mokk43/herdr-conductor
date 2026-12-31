# Worker trust and artifact isolation

**Decision** · Design for local, cooperative coding agents handling potentially misleading repository content. Worktrees share Git metadata and refs. They isolate checkouts but cannot prevent a same-user process from modifying other refs. Document the actual enforcement level for every Runtime.

Keep controller authority, generated settings, validation logs and other assignments outside Worker write grants. Provide the task read-only and grant only its attempt output directory alongside the permitted checkout. For launch-only grants, allocate the attempt before launch or relaunch with the correct grant. A Runtime unable to narrow access must disclose the exception and meet explicit user policy before launch. Never silently grant the Run root.

Treat results as untrusted reports. Validate identity, expected path, size and schema. Reject symlinks and path escapes. Derive Git and validation evidence independently. Keep credentials out of prompts, logs and state. Restrict generated settings to the intended Runtime and redact sensitive output.

Repository TOML may propose a contained project directory, base ref, remote name, validation command and lower execution limits. Confirm executable configuration and destination through trusted user policy before use. Reject repository changes to launch arguments, providers, trust, sandbox, writable paths, permission bypass, publication rights or review gates. Per-call overrides cannot widen authority either. Unapproved trust dialogs enter live blocked state.

**Alternative considered** · One writable Run directory simplifies handoff but allows a faulty Worker to damage recovery state and sibling results.
