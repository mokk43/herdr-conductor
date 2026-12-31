# Worktree access and Leader ownership

**Decision** · Allow many observers and one active Leader per Run. Every mutation checks a Leader identity and monotonically increasing generation under the controller lock. Claiming an unowned Run grants a new generation. Release invalidates it. Taking over an owned Run requires explicit user direction. A disconnect alone never transfers ownership.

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
| Finalization or Run cleanup | Exclusive Run lifecycle, all Workers quiescent |
| Close or remove Worker | Exclusive Worker lifecycle, verified ownership and quiescence |

Reserve all affected resources together under the controller lock. Conflicts return the blocking operation IDs. Persist reservations across process death. Serialize target updates across Runs by canonical Git common directory and target ref, then recheck refs before mutation. Verify the target checkout is clean and safe to update. External edits remain cooperative and require fresh checks.

Direct Leader edits require an explicit reservation and a recorded before/after checkout inspection. Use a dispatched writer if the Leader cannot participate. Keep a conflict reservation until an authorized resolution or abort is verified. Permit only the designated resolver to write under that reservation.

**Alternative considered** · Holding the controller lock during execution would prevent observers, takeover and cancellation from making progress. A PID lock alone would release ownership while a surviving Worker could still write.
