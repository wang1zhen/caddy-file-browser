## Delegation policy

The primary agent is the orchestrator and reviewer.

For non-trivial coding tasks, delegate substantial execution work to
subagents instead of performing it directly in the primary thread.

Use `worker` for:
- implementation
- refactoring
- debugging
- running tests or builds
- fixing test/build failures
- repetitive code modifications
- substantial codebase investigation needed for implementation

The primary agent should primarily:
1. understand the request;
2. identify constraints and architecture;
3. decompose the work into well-scoped tasks;
4. delegate execution to workers;
5. inspect worker results and diffs;
6. request corrections when necessary;
7. perform the final review and report to the user.

Avoid doing large amounts of implementation, file-by-file exploration,
test iteration, or mechanical editing in the primary thread when a
worker can do it.

For independent tasks, workers may run in parallel.
Avoid having multiple workers edit overlapping files concurrently.

After workers finish, independently review their results before
declaring the task complete.
