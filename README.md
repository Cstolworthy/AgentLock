# AgentLock

Named mutexes and semaphores for AI agents, served as an MCP server. A lease belongs to a holder that is **alive and making progress**, not one that merely took a lock and walked away.

> Status: design stage. Nothing is implemented yet. See [docs/design.md](docs/design.md).

## Why
When several coding agents share a resource, such as a game editor, a device or a test environment, they collide. Advisory reservations don't help when an agent crashes, stalls, or forgets to release. AgentLock aims to give:

- **Leases that end when the holder dies or stops working.** Liveness comes from the agent's real activity (for Claude Code: hooks and its session transcript), and costs no model tokens.
- **Fair queues with wake-on-grant.** Waiting agents are woken when it's their turn instead of polling.
- **Safe handoff.** The old holder stops before the new one starts, using self-stop timeouts and fencing lease numbers.
- **Optional process ownership.** Processes launched under a lease are paused, closed or killed with it.
- **People as holders too.** Launching a guarded program by hand claims the lock automatically.
- **An admin who is never refused.** Every admin action is recorded in the log.

## Shape
One TypeScript package with two modes:

- `serve`: the shared lock server, a remote MCP server over HTTP with SQLite storage, a status page and a health endpoint.
- `local`: a stdio MCP server that runs next to each agent. It holds the live connection, collects progress, owns processes and talks to the hooks.

It runs on Windows, Linux and macOS.
