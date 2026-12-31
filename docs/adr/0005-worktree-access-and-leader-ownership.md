# Worktree access and Leader ownership

**Decision** · Allow many observers and one active Leader per Run. Every mutation checks a Leader identity and monotonically increasing generation under the controller lock. Claiming an unowned Run grants a new generation. Release invalidates it. Taking over an owned Run requires explicit user direction. A disconnect alone never transfers ownership.

`leader_id` identifies one Leader conversation or session and stays the same when its MCP process restarts. The recorded owner can reclaim its Run through `claim_run` with the same `leader_id`, without user approval. A reclaim grants a new generation, which fences the earlier process, and requires reconciliation before new work. A new conversation or different Leader uses its own `leader_id`, so claiming an owned Run is a takeover even if the previous Leader is gone. Reusing another Leader's identity to avoid approval is a violation of the cooperative trust model.

An MCP takeover request records a pending handoff. From an interactive terminal outside the Run, the user confirms the current owner, incoming Leader, generation and pending work via `herdr-conductor approve <run_id>`. Record the reason. Atomically consume the single-use approval with the matching claim. Reject stale or mismatched requests. An idempotent replay cannot grant ownership a second time. This cooperative check assumes trusted local shell access.

Takeover invalidates stale requests, preserves in-flight reservations and reconciles pending operations before new work. A generation cannot retract a prompt already sent. Fence old controllers before reassigning work, and retain uncertain operations until their effects are known. User-directed emergency stop first persists a stopping state and fences new admissions. It remains available without a responsive Leader.

## Access rules

| Operation | Required reservation |
| --- | --- |
| Shared read-only Dispatch | Shared read on Primary Worktree |
| Shared write or direct Leader edit | Exclusive Primary Worktree |
| Create isolated Worker | Shared read while capturing a clean committed primary base and creating the checkout |
| Isolated Dispatch | Exclusive Worker Worktree |
| Validation | Exclusive on the checkout under test |
| Integration | Exclusive on both source and primary |
| Finalization, read-only completion or Run cleanup | Exclusive Run lifecycle, all Workers quiescent |
| Close or remove Worker | Exclusive Worker lifecycle, verified ownership and quiescence |

Reserve all affected resources together under the controller lock. Conflicts return the blocking operation IDs. Persist reservations across process death. Serialize target updates across Runs by canonical Git common directory and target ref, then recheck refs before mutation. Verify the target checkout is clean and safe to update. External edits remain cooperative and require fresh checks.

Direct Leader edits require an explicit reservation and a recorded before/after checkout inspection. Use a dispatched writer if the Leader cannot participate. Keep a conflict reservation until an authorized resolution or abort is verified. Permit only the designated resolver to write under that reservation.

**Alternative considered** · Holding the controller lock during execution would prevent observers, takeover and cancellation from making progress. A PID lock alone would release ownership while a surviving Worker could still write.
