# Optional execution dispatch

Read only when delegating a bounded task to a sub-agent. Planning and acceptance stay with
the session model. Honor the user's existing authority and execution-tier choice.

Supply the goal, owned files, base state, source of truth, existing implementations to reuse,
preserved contracts, permitted changes, forbidden scope, and a checkable completion condition.
Tell the worker it shares the codebase and must preserve other edits. Include verification
commands and require status, files changed, actual checks/results, assumptions, unresolved risks,
and current revision in its return.

When workers run in parallel, give each its own isolation: its own worktree and branch, and for a
running app its own dev server on an assigned port (strict port, so a busy port fails instead of
silently moving) and its own browser-automation session. A worker stops only the processes it
started, by PID, never by name, and closes its browser session when its phase ends; a session left
open can keep driving a stale page that the next phase then mistakes for the current one.

Inspect the actual diff, check consumers and duplicate implementations, and reproduce relevant
verification before accepting completion. Preserve behavioral assertions and check public
contracts, header hygiene, and tracked board updates. A self-report is not integration evidence;
do not delegate judgment to a second reviewer agent.

Report execution tier and count alongside the session's acceptance result.
