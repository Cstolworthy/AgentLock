# agentlock: agent-aware named locks as an MCP server (design for review)

Status: design agreed 2026-12-16, awaiting review. Nothing has been built yet.
"agentlock" is a working name only.


## 0. v1 scope (after review, 2026-12-16)
- **Spikes before any build:**
  1. On Windows, does the stdio MCP child process exit when its Claude Code session is closed or crashes? **DONE 2026-12-16: yes.** On a normal exit, Claude Code closes the server's input and terminates it within ~1 s. On a hard kill of claude.exe, the OS kills the server in the same second; it was never orphaned, consistent with a kill-on-close Job Object. Not yet covered: closing an interactive console window, Remote Control sessions, and nested jobs.
  2. Does a busy Claude Code session receive an asyncRewake message mid-turn, or only once idle?
  3. How long does the hook take to start on Windows? (Node, or a compiled binary if Node is too slow.)
- **v1:**
  - Windows only, behind the full platform interface (section 9).
  - `serve` + `local`, bearer tokens, `agentlock hold` for people.
  - Locks for the Unity and test slots.
  - Piloted on 2 or 3 agents.
- **v1.1 (staged, not dropped):**
  - Linux and macOS implementations.
  - Automatic claiming when a person launches a guarded program (D8).
  - OAuth for remote MCP clients.
  - The web status page.
- **Changes from review:**
  - **False releases during long thinking** (see section 6):
    - Process activity is a progress source: the agent process's CPU and network activity, measured locally.
    - A force-release requires all of these: no transcript write, no tool call in flight, and an idle agent process.
    - The defaults get more margin.
  - **Per-lock `on_force_release: suspend_and_alert | close | kill`, default `suspend_and_alert`:**
    - Owned processes are suspended and an alert is sent; they are not killed.
    - The next waiter is not granted until the suspended processes are gone, either resolved by an admin or exited.
    - This trades speed for safety: it avoids corrupting state such as a Unity Library folder.
  - **The agent watchdog phase is removed from this project.** An existing watchdog owns that job. Chat/mail stays a separate system.
- **Research on existing options (2026-12-16):**
  - **No MCP server ties a lease to liveness plus progress.**
  - **Closest prior art: theontho/agent-coord** (Go, MIT).
    - A CLI plus local service, not an MCP server.
    - Frees a lock the moment the holder's process exits, by watching its process handle plus start time.
    - Has generations, durable state and cooldown after an unclean release.
    - **Study it, or wrap it, before writing our own.**
  - **Advisory build-slot systems** (e.g. the one in mcp_agent_mail) store TTL-only files, with no queue and no liveness. Adding those would mean a fork that fights the architecture.
  - **Decision: build AgentLock, borrowing from agent-coord.**

## 1. Problem
- Several AI agents share resources that only one (or N) of them may use at a time. Example: a team of about 15 coding agents (Claude Code plus agents from other vendors) sharing one Unity editor, colliding whenever two use it at once.
- What typical agent setups have today, and why it isn't enough:
  - Shared "slots" or reservations are advisory.
  - A slot isn't freed when its holder dies.
  - Waiters have no queue and are never woken.
  - Agents poll for messages, which costs tokens.
  - Idle or dead agents go unnoticed for hours.
- Goal: a reusable MCP server (for any multi-agent setup) that provides named mutexes and semaphores whose leases are tied to the holder being **alive and making progress**, with fair queues, wake-on-grant, safe handoff, and optional ownership of OS processes.

## 2. What it is, and what it is not
- **Core identity:** a lease that knows whether its holder is alive and working. Generic lock servers (etcd, Consul) don't know this, and they can't wake an idle agent.
- **Generic:**
  - Resources are config only: host, name, permits. No resource-specific code.
  - Progress sources are plugins: a Claude Code session, an explicit heartbeat, a person, a script.
  - Notification is a plugin interface: notify(holder, message).
- **Out of scope for the core:**
  - Resource-specific cleanup (e.g. a stale Unity lock file); that belongs to the caller.
  - Job scheduling or work queues.
  - Chat.
- **Test of "generic enough":**
  - A new resource needs a config line, not code.
  - A Claude builder, a non-Claude agent, a plain script and a person can all hold the same lock.
  - No core code names a specific resource.

## 3. Verified facts this design relies on (checked 2026-12-16)
- **Claude Code hooks** (code.claude.com/docs/en/hooks):
  - A command hook with `"asyncRewake": true` runs in the background. Exit code 2 wakes an idle session immediately, and the hook's output is shown to the model. Claude Code still enforces the hook's `timeout`.
  - A Stop hook can return `{"decision":"block","reason":...}`.
  - PreToolUse and PostToolUse hooks run around every tool call. They are not model calls, so they cost no tokens.
- **Hook input** includes session_id and transcript_path. Claude Code writes the session transcript (JSONL) to disk as the session runs.
- **Waking a claude.ai project chat from a local Claude Code session works:**
  - A local session ran `RemoteTrigger run` on a `send_later` reminder the cloud chat had created, and the chat woke and replied in under 2 s.
  - An on-demand run does not use up the trigger.
  - Only a Claude Code session can fire it, not a plain script.
- **What MCP does and doesn't give you:** MCP tool calls are request/response, so the model cannot hold a connection open. A local stdio MCP server is a child process of the Claude Code session, so it can.

## 4. Architecture (Decision 1)
- **Language and form:** TypeScript, built ourselves (not wrapping Consul or etcd). Their main strength is consistency across several servers, which a single-server setup doesn't need. The agent-aware logic would be custom anyway.
- **One package with two modes:**
  - **`serve`:** the shared lock server.
    - A remote MCP server over HTTP.
    - SQLite for leases, queues and the log.
    - Also serves the status page and a health endpoint.
  - **`local`:** a stdio MCP server next to each agent, forwarding calls to `serve`.
    - Holds the live connection.
    - Owns processes.
    - Collects progress.
    - Hosts the local pipe or socket that the hooks talk to.
    - Optional: clients without it (remote MCP clients such as a claude.ai connector, or other vendors' agents) still get locks, with explicit heartbeats and TTL only.
- **Cross-platform is required:** Windows, Linux and macOS behind one platform interface with capability flags (section 9). CI runs on all three.

## 5. Lock model
- **Key:** `(host, name)`.
  - `host` is the machine where the **resource** lives, not where the caller runs. Example: an agent on machine B using Unity on machine A through a proxy acquires `A/unity`.
  - Hosts come from a fixed registry in config. An unknown host is rejected.
- **Permits:** `permits=1` is a mutex; N is a semaphore.
- **Holder identity** is filled in by the MCP, never supplied by the agent: agent name, machine, session_id, pid. Remote clients without `local` are identified by MCP session plus token.
- **Holder:**
  - The holder is the session.
  - Subagents in the same session share its lease, and their tool calls renew it. status records which agent made each call.
  - A repeat acquire by the same holder returns the existing grant, with the same lease number and no counter. One release frees it.
- **Lease numbers** strictly increase with every grant. They act as fencing tokens: they are logged, and resources that support it can check them.

## 6. Lease lifecycle
- **Holding:**
  - The `local` child process keeps a connection to `serve` for as long as a lock is held.
  - If the session dies, the child dies with it and the connection closes.
- **Check-ins:**
  - Every `check_interval` (default 60 s), the child sends a check-in with `last_progress_at`.
  - `last_progress_at` is the latest of:
    - the last transcript write
    - the start of any tool call still in flight
    - activity of the agent process (CPU or network; covers long model thinking that writes nothing)
    - an explicit renew
  - The server counts consecutive check-ins with no new progress.
- **Warning and force-release:**
  - After `warn_after` (default 2) check-ins without progress, the holder is warned through the wake hook. An idle holder that forgot to release is woken and can release or resume. Resuming resets the count.
  - After `release_after` (default 3), the lock is force-released and the next waiter is granted. The holder's next PreToolUse hook tells it the lock is lost.
- **Long tool calls:**
  - A tool call in flight counts as progress.
  - An optional `max_tool_seconds` (default off) stops counting a single tool call that runs past that limit.
- **Hard limit:** `max_lifetime` (default 12 h) releases the lock unconditionally.
- **No tokens:** renewal never comes from the model, and never from a plain timer. It comes from hooks, the transcript, and the in-flight keepalive.

## 7. Decisions 2-11

### D2. Server unreachable
- **(a) No server at acquire time:** `when_unreachable` is set per lock, `fail | proceed`, default `fail`. The outage is reported through notify.
- **(b) A holder that loses contact:**
  1. After `pause_after` (15 s), it **suspends** its owned processes.
  2. If it reconnects before `stop_after` with a valid lease, it resumes them.
  3. At `stop_after` (45 s), it kills them. Suspended processes cannot close gracefully.
  4. At the server's grace period (60 s), the server releases the lease and grants the next waiter.
- **Required order:** pause < stop < grace, enforced by the config loader (except for admins, see D9).
- **Why pausing can't last:** a suspended process still holds its resources (e.g. Unity's project lock file), so it must be gone before the next grant.

### D3. Server restart
- Leases and queues are saved in SQLite on every change.
- On startup there is a recovery window (default 60 s): holders reclaim their leases by presenting their lease number.
- No new grants are made during the window.
- Leases nobody reclaims are released when it ends.
- A holder that has already self-stopped cannot reclaim.

### D4. Deadlock
- The server keeps a graph of who waits for whom. A request that would complete a cycle is refused, with an explanation ("you hold X, waiting for Y held by Z").
- `wait_seconds` timeouts are the backstop.
- `acquire_all([names])` grants several locks at once or none.

### D5. Waiting
- `acquire` returns immediately with one of:
  - `granted`
  - `queued` (position and estimated wait)
  - `refused` (deadlock, unreachable server, bad host)
- An optional short `wait_seconds` inside the call, capped at about 60 s, well under client tool-call timeouts.
- A grant is announced through notify, which wakes an idle agent. The agent must `accept(lease)` or renew within an accept window (default 5 min), or the grant passes on and the agent is told.
- `cancel(name)` leaves the queue.

### D6. Hooks
- They talk only to the local process, over a named pipe (Windows) or Unix socket. Never directly to the remote server.
- Under 50 ms, with a hard timeout of 1 s.
- They fail open: always exit 0, never deny.
- The only output is a "you lost lock X" notice added as context.
- They do nothing when no locks are held.
- The hook binary must start quickly. If Node start-up is too slow on Windows, it becomes a small compiled program (Go or Rust).
- **Acceptance:**
  - Measured overhead under 50 ms per tool call.
  - No errors or slowdown when `local` or the server is down.

### D7. Acquiring twice and subagents
- Covered in section 5.

### D8. People as holders
- **Automatic claim:** launching a guarded program claims the lock, with no command needed.
  - The watcher subscribes to process-start events, or polls where there are none.
  - Each lock lists the program names it guards, e.g. `A/unity` guards `Unity.exe`.
- **Person or agent**, decided by the launching process tree:
  - Explorer, a shell, Unity Hub or a similar launcher means a person.
  - A Claude Code process tree that skipped the lock means an agent, and is always reported.
- **Policy per program** for a person's untagged launch: `claim | report | ignore`.
- **When the lock is free:** the person's process is attached to a person lease that lasts as long as the process runs. There are no progress checks.
- **When the lock is busy:** the process starts paused and a desktop notification offers:
  - **Wait:** join the queue; the process resumes when granted.
  - **Take over:** an admin force-release.
  - **Run anyway:** the overlap is recorded in the log.
- `agentlock hold <lock> --for <duration>` holds a lock without a program.
- **Priority:**
  - 0-9 per token, with agents at 5 by default.
  - The queue is ordered by priority, then arrival.
  - Aging (+1 per N minutes waited) prevents starvation.
  - Priority never interrupts a current holder.
- **Process tagging:**
  - A Job Object (Windows) or cgroup (Linux), which is inherited by child processes.
  - An `AGENTLOCK_LEASE` environment variable.
  - A registry of PID + start time.
- **Process ownership:**
  - `run_locked(name, command, ...)` launches the command inside the lease's job and releases the lock when it exits.
  - `attach_process(name, pid)` adopts a running process, verifying its start time.
  - Both are allowed only when the caller's machine is the lock's host.
  - When a lease ends: graceful close, wait `grace_seconds` (default 60), then kill the job.
  - Long-lived shared processes (e.g. a shared editor) are never attached. The lock governs access to them, not their lifetime.

### D9. Admin (HARD RULE: the admin is never refused)
- **Tools:**
  - `force_release`
  - `pause` / `resume` (one lock or all)
  - `drain`
  - `evict(holder, optional token revocation)`
  - `set_config` (versioned)
  - `seize(lock)`
- **Never refused:** every policy check becomes a logged warning for an admin call, never an error. That includes deadlock, permits, queue, priority, pause, config order and fencing.
- **Speed:** graceful by default; `immediate: true` acts now, with the overlap risk accepted and recorded.
- **Physical failures** (server unreachable, the OS refusing a kill) are reported. They are not policy refusals.
- **Always visible:** every admin action goes to an append-only log and notifies the affected holders. There is no silent mode.

### D10. Authentication
- A bearer token per holder, stored hashed. HTTPS recommended.
- **Roles:**
  - `agent`
  - `observer` (read-only)
  - `admin`
- An optional per-token scope (e.g. `A/*`). Admins ignore it.
- **Admin tokens:**
  - issued only from the server's command line, never through MCP
  - named, so the log shows which admin acted
  - limited by network
  - rotatable and revocable
- Remote MCP clients (e.g. a claude.ai custom connector) use OAuth. `local` and scripts use bearer tokens.
- `local` keeps its token in the OS secret store.

### D11. Visibility
- `status` and `log` MCP tools.
- A built-in web page:
  - observer or admin login
  - live over a server-sent event stream
  - admin buttons that ask for a reason
  - no framework in v1
- Events also go to notify.
- The log is append-only in SQLite, kept 30 days by default, and exportable as JSONL.
- A health endpoint.

## 8. MCP surface (summary)
- **agent:**
  - `acquire(name, host?, permits?, ttl?, max_lifetime?, wait_seconds?)`
  - `acquire_all(names[])`
  - `accept(lease)`
  - `release(name)`
  - `renew(name)`
  - `cancel(name)`
  - `status(name?)`
  - `log(name?, since?)`
  - `run_locked(...)`
  - `attach_process(...)`
  - `setup_guide()`
- **admin:**
  - `force_release`
  - `pause`
  - `resume`
  - `drain`
  - `evict`
  - `set_config`
  - `seize`
- **Self-describing:**
  - The server's initialize instructions plus `setup_guide` let an agent told only "install the MCP" / "configure the MCP" set itself up.
  - Setup covers installing `local`, registering the hooks, and storing the token.
  - It also lists the agreed lock names.

## 9. Platform interface

| Capability | Windows | Linux | macOS |
|---|---|---|---|
| Inherited process tag and group kill | Job Object, KILL_ON_JOB_CLOSE | cgroup v2, plus PR_SET_PDEATHSIG | process group, plus kqueue tracking of children (weaker: a child can leave the group, so the watcher re-checks) |
| Suspend and resume | suspend the process tree | SIGSTOP / SIGCONT | SIGSTOP / SIGCONT |
| Process-start events | WMI events | netlink process events or eBPF (privileged), otherwise polling /proc every ~1 s | no public API without the Endpoint Security entitlement, so polling every ~1 s |
| Parent process lookup | parent PID + start time | /proc | sysctl |
| Desktop notification | Windows notification | notify-send / D-Bus | Notification Center |
| Hook IPC | named pipe | Unix socket | Unix socket |

## 10. Acceptance (each test written first, RED then GREEN evidence)
- **Mutex and semaphore:** permits=1 makes a second caller queue; permits=2 admits two and queues a third.
- **Queue:** waiters are served first-in, first-out within the same priority. Aging works. Priority never interrupts a current holder.
- **Accept window:** a grant passes on when not accepted in time.
- **Session death:** killing the session or the child frees the lock within one check_interval, and owned processes are killed (test with a dummy process that starts its own child).
- **Idle holder:** warned after warn_after and force-released after release_after. A holder that resumes after the warning keeps the lock.
- **Long tool calls:** a tool call longer than check_interval × release_after keeps the lock.
- **Hard limit:** max_lifetime releases regardless of activity. Lease numbers strictly increase.
- **Network loss:** a blip shorter than pause_after has no effect. A blip between pause_after and stop_after suspends then resumes. A longer outage kills, and only then does the server grant to the next waiter, with no overlap.
- **Restart:** leases are reclaimed during the recovery window; unreclaimed ones are released; a holder that has self-stopped cannot reclaim.
- **Deadlock:** a cycle is refused with an explanation. acquire_all grants all or none.
- **Hooks:** under 50 ms measured on Windows, and harmless when `local` or the server is down.
- **Person launch:** launching a guarded program by hand claims the lock when free, and starts paused with the three choices when busy. An agent that skips the lock is reported.
- **Admin:** every admin action succeeds even when a policy check would fail, and is recorded with a warning.
- **Authentication:** roles, scopes and token revocation are enforced (except admin bypass of scopes).
- **Platforms:** every platform capability is tested on Windows, Linux and macOS CI. Fallbacks are tested where capability flags are false.
- **Failure testing:** kill processes, cut the network and restart the server during runs.
- **Self-setup:** a fresh agent given only "install the MCP" and "configure the MCP" completes setup from setup_guide.
- **Stdio child lifetime:** verify on Windows that the stdio MCP child exits when its Claude Code session is closed or crashes.

## 11. Later phases (not part of this build)
- **Phase 2, chat with push delivery:**
  - an IRC-style server (e.g. Ergo)
  - an asyncRewake wake hook that holds the connection while the agent is idle
  - an MCP bridge
  - implements the notify plugin
  - replaces polling-based agent mail
- **Phase 3, cloud coordinator setup through the MCP:** register_wake_trigger(trigger_id).

## 12. Risks and open questions for review
1. **Hook start-up time on Windows (D6):** Node may exceed 50 ms per tool call, which would force a compiled hook binary.
2. **Transcript write frequency** during long tool calls has not been measured. The design does not depend on it, because a tool call in flight counts as progress.
3. **claude.ai custom connector authentication:** OAuth requirements and whether a simple token is accepted are unconfirmed.
4. **Whether a busy Claude Code session gets an asyncRewake** message mid-turn or only once idle has not been tested. It matters for wake-on-grant latency, not correctness.
5. **Suspending Unity at start-up (D8 busy path)** may misbehave. The fallback is pausing at a later point.
6. **macOS** process-group escape and polling-only start detection are weaker guarantees; they are documented.
7. **Admin-is-god** means admin tokens grant total control. The protections in D10 must be strong.
8. **Reviewer, please challenge:**
   - the timing order (pause 15 s < stop 45 s < grace 60 s)
   - whether a dropped connection should release only after the grace period
   - whether progress-based force-release can produce false positives for legitimate long thinking with no tool calls or transcript writes
