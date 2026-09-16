# OTP Behaviours: GenServer & Friends

> Reference for the process model, GenServer internals, supervisors, and the supporting behaviours (Task, Agent, Registry, DynamicSupervisor, PartitionSupervisor, GenStateMachine) as implemented in Elixir/OTP (as of 2026-09).
> Read when: writing/reviewing a GenServer, supervisor, DynamicSupervisor, Task, Registry, or application module; debugging crashes/exit signals; designing a supervision tree; choosing call vs cast; tuning shutdown/hibernation/timeouts.

## Process model refresher

- Everything runs in lightweight processes spawned by the BEAM; no shared memory — state lives in the process, data crosses process boundaries by **copy** (large binaries >64 bytes are refc-shared, see concurrency-and-scalability).
- Prefer `spawn_link`/`start_link` over bare `spawn` — an unlinked process is an orphan nobody restarts.

### spawn / link / monitor

| Primitive | Effect | Failure mode |
|---|---|---|
| `spawn/1,3` | new process, independent | its death invisible to you |
| `spawn_link/1,3` | new process + bidirectional link | either side's abnormal exit kills the other (unless trapping) |
| `spawn_monitor/1,3` | new process + monitor | you get `{:DOWN, ref, :process, pid, reason}` message; you survive |
| `link/1` / `unlink/1` | mutate links after spawn | link is `true`-distributed; monitor is ref-based and one-way |
| `Process.monitor/1` | one-way, ref-based | guaranteed `:DOWN` message, even for `:noproc` |

- Links are bidirectional and **not** deduplicated per-ref — link twice, you may need two unlinks.
- Prefer monitors over links for *observation* (a client watching a server); prefer links for *ownership* (a supervisor over its child).
- `Process.exit(pid, :kill)` — untrappable kill. `Process.exit(pid, reason)` — trappable when the target traps exits. `:erlang.exit(self(), :kill)` kills yourself unconditionally.

### Mailboxes and selective receive

- Every process has an unbounded mailbox. `receive` scans **from the oldest message**; a `receive` with a clause that matches only later messages walks the whole queue first — each skipped message is marked and skipped faster on later scans, but the first scan is O(queue length).
- ⚠️ Selective receive on a long-lived process with a hot mailbox (e.g. waiting on a specific ref while thousands of other messages queue up) is quadratic-ish and a classic latency bug. Modern Elixir optimizes the "receive right after sending with a fresh ref" pattern (ref optimization, since OTP 18) — keep that pattern: send, then immediately `receive do {ref, msg} -> ... end`.
- ✅ Prefer `GenServer.receive`-style one-message-at-a-time callbacks (each callback consumes exactly one message) over raw `receive` loops in application code.
- ❌ Don't use selective receive to "filter" a busy mailbox — restructure so the interesting message is routed to its own process.

### Exit signals and trap_exit

| Situation | Non-trapping process | Trapping process (`Process.flag(:trap_exit, true)`) |
|---|---|---|
| linked process exits abnormally | dies with same reason | receives `{:EXIT, from_pid, reason}` |
| linked process exits normally (`:normal`) | **survives** | receives `{:EXIT, pid, :normal}` |
| receives `{:EXIT, pid, :normal}` message unsolicited | crashes ("bad message" exit signal — message malformed) | handles it |
| `:kill` signal | dies, reason `:killed`, not trappable | dies too (`:kill` bypasses trapping) |
| own exit: `exit(:normal)` | dies normally | **keeps running**, gets `{:EXIT, self(), :normal}` |

- ⚠️ Setting `trap_exit` inside a callback affects the whole process forever — never toggle it per-message.
- ✅ Trap exits in the **client/owner** when it must clean up if a linked server dies (e.g. an ETS table owner's heir pattern, port owners).
- GenServer already traps exits internally; your `handle_info({:EXIT, ...})` clauses see supervisor-ish exits.
- `:proc_lib` (what GenServer/task behaviours build on): adds a `$ancestors`/`$callers` process dictionary, a synchronous `sync_wait` handshake for `start_link`, and crash reports with the initial call — ✅ always start "real" processes via a behaviour or `:proc_lib.start_link` so crashes get proper reports. Read ancestors with `:proc_lib.get_ancestors(pid)`; `$callers` is how Task/GenStage record "who initiated me".

## GenServer

### Callbacks and every legal return value

Callbacks: `init/1`, `handle_call/3`, `handle_cast/2`, `handle_info/2`, `handle_continue/2`, `terminate/2`, `code_change/3`, `format_status/1`.

```elixir
# init/1
{:ok, state}
{:ok, state, timeout}              # handle_info(:timeout, state) if idle this many ms
{:ok, state, :hibernate}
{:ok, state, {:continue, arg}}     # handle_continue/2 runs before any other message
:ignore                            # start_link returns :ignore, no process
{:stop, reason}                    # start_link returns {:error, reason}

# handle_call(request, from, state)
{:reply, reply, new_state}
{:reply, reply, new_state, timeout | :hibernate | {:continue, arg}}
{:noreply, new_state}                            # reply LATER via GenServer.reply(from, msg)
{:noreply, new_state, timeout | :hibernate | {:continue, arg}}
{:stop, reason, reply, new_state}                # sends reply, then stops
{:stop, reason, new_state}                       # no reply — pending callers exit with reason

# handle_cast(msg, state) / handle_info(msg, state)
{:noreply, new_state}
{:noreply, new_state, timeout | :hibernate | {:continue, arg}}
{:stop, reason, new_state}
```

- `timeout` here is the **server-side** receive timeout: if no message arrives in N ms, `handle_info(:timeout, state)` fires. It is *not* the call timeout.
- `{:stop, reason, new_state}` from a cast while calls are pending → callers exit with `reason` (via monitor), not a timeout.
- `terminate/2` is **best-effort**: runs on `{:stop,...}`, supervisor `:shutdown`-kind exits, and normal exit *only if trapping*. ❌ Never rely on it for cleanup of shared resources (DB connections, files) — ✅ put cleanup where ownership lives (link + monitor from the owner, or the DB pool handles it).
- Unhandled message → `handle_info` missing clause → `FunctionClauseError` crash. ✅ Always include a catch-all `handle_info(_msg, state)` (log it at least) on any process that receives stray messages (ports, monitors, timers).

### call vs cast vs plain message decision table

| Mechanism | Use when | Returns | Risks |
|---|---|---|---|
| `GenServer.call/3` | you need the result, or an ack, or backpressure (caller blocks = natural flow control) | reply or exit | caller blocks up to timeout; server latency spreads to callers |
| `GenServer.cast/2` | fire-and-forget state update, no result needed | `:ok` **always** — even if server dead/named missing | ⚠️ no delivery guarantee, no backpressure; anonymous casts from a dying process may vanish; ordering only guaranteed between same sender→receiver pair |
| `send/2` | periodic self-messages (`Process.send_after`), messages from ports/NIF-side, broadcast-ish fan-out | always `msg` | no supervision or tracing niceties, no address error for dead pid |
| `GenServer.reply/2` | deferred reply (long work, forwarded to another process) | `:ok` | forget it → caller exits `:timeout` (or hangs with `:infinity` ⚠️) |

- Prefer `call` over `cast` — because casts hide failures and destroy backpressure; make `cast` prove itself (documented intent to ignore result *and* load tolerance).
- ✅ `cast` for "counter++, metrics, cache fill" where loss is acceptable. ❌ `cast` for "apply this charge / update this record".

### Timeouts

- `GenServer.call(server, msg)` defaults to **5000 ms**; on expiry the caller exits `{:timeout, {GenServer, :call, [server, msg, 5000]}}`. The server may still process the message later — the work is not cancelled, ⚠️ the caller just abandoned it (partial side effects possible; idempotency matters).
- `:infinity` as call timeout: acceptable only for genuinely unbounded operations under your control (e.g. a shutdown path you supervise). ⚠️ Any `:infinity` call to a process that can block forever (DB pool checkout, another `call` chain) converts a bug into a permanently hung caller + VM-wide deadlock chains.
- ⚠️ **Calling self = deadlock**: `GenServer.call(pid, msg)` from inside a callback of that same pid can never complete — the server can't receive while handling. Same for `call` into a cycle A→B→A. Watch for indirect cycles through names.
- ✅ To run your own logic from a callback: call the function directly, or `{:noreply, ...}` + `handle_continue`, or `Process.send_after(self(), msg, 0)` for "next turn".
- Server-side `timeout` return values (idle timeouts): remember to `Process.cancel_timer(ref)` if you model timeouts manually with `send_after` and the event arrives early.

### handle_continue: two-phase init

```elixir
def init(arg) do
  state = fast_state(arg)          # keep init FAST — supervisor blocks on it
  {:ok, state, {:continue, :warmup}}
end

def handle_continue(:warmup, state) do
  state = load_cache(state)        # slow work; tree is already up
  {:noreply, state, {:continue, :warm_more}}
end
```

- `handle_continue` runs **before any other message** is processed — a guaranteed "next step" primitive, ✅ prefer over `send_after(self(), :warmup, 0)`.
- ⚠️ A slow `init/1` blocks `Supervisor.start_link` (whole tree) and, for named processes, blocks everyone resolving the name. Move: file reads, table scans, external calls → `handle_continue` chain.
- ✅ `init` may return `{:ok, state, {:continue, arg}}` even when all you need is "deferred first turn".

### Named registration

| Registration | Syntax (in `start_link` opts or child spec) | Scope / notes |
|---|---|---|
| local name | `name: MyApp.Cache` | one per node; atom; fastest |
| `:global` | `name: {:global, {:my_app, :cache}}` | cluster-wide via `:global`; ⚠️ global mutex — a serialization bottleneck + split-brain risk; see concurrency-and-scalability |
| Registry via | `name: {:via, Registry, {MyApp.Reg, {:cache, tenant_id}}}` | per-key names, local, scalable — ✅ prefer over `:global` |
| `:global`-less sharding | `{:via, PartitionSupervisor, {MyApp.Parts, key}}` | hot-partition pattern below |

- `start_link(name: ...)` returning `{:error, {:already_started, pid}}` — that error propagates; how supervisors treat it has changed across Elixir versions, verify before relying.
- ✅ Prefer names over pids in child specs (pids die; names re-resolve after restart).

### child_spec + start_link contract

```elixir
# In your module (children: [{MyServer, arg}] or {MyServer, arg, ...}):
use GenServer, restart: :transient, shutdown: 10_000   # defaults: restart: :permanent, shutdown: 5_000

# children entry shape:
%{id: MyServer, start: {MyServer, :start_link, [arg]}, restart: :permanent, shutdown: 5_000, type: :worker}
# keyword shorthand: {MyServer, arg} → id: MyServer, start: {MyServer, :start_link, [arg]}
```

- `start_link/1` MUST return `{:ok, pid}`, `{:ok, pid, info}`, `:ignore`, or `{:error, reason}`.
- ⚠️ Return-value pitfalls:
  - Crashing inside `start_link` before the `proc_lib` handshake → caller gets an opaque exit instead of `{:error, reason}`; validate args *before* linking (or use `init` `{:stop, reason}` for post-link validation — that path yields a proper `{:error, reason}`).
  - `{:error, reason}` from `start_link` counts as a failed start and consumes restart intensity — ⚠️ bad for "retry later" logic (a DB being down will burn `max_restarts` and take the supervisor down); ✅ let the process start and fail *after* `init` if retries are wanted, or handle at startup order.
  - ⚠️ Double `start_link` in application code (not under a supervisor) — a name clash yields `{:error, {:already_started, pid}}`; if you treat that as fatal you crash a running system that was fine.
- `type: :supervisor` children (supervising other children) should declare `shutdown: :infinity` so the tree shuts down in order instead of racing; ✅ that's the default for `Supervisor`-typed children via `use Supervisor` (id defaults, `shutdown: :infinity`).

### State design

```elixir
defmodule MyApp.Cache do
  use GenServer
  @enforce_keys [:owner]
  defstruct [:owner, data: %{}, timer: nil]
  @type t :: %__MODULE__{owner: pid(), data: map(), timer: reference() | nil}
end
```

- ✅ Prefer a struct with typespec over a bare map — pattern-match errors become visible, `@enforce_keys` catches init bugs.
- ✅ Store timer refs in state and `Process.cancel_timer/1` on replace — leaked `send_after` messages become `handle_info` junk after restart.
- Large immutable data (big lookup tables, config blobs): don't copy into the state — ✅ hold a **pointer** in `:persistent_term` and read it in callbacks; keeps state small and avoids holding it through hibernation:

```elixir
:persistent_term.put({MyApp.Cache, :config}, build_config())   # write rarely (see ets-and-persistent-term)
def handle_call(:lookup, _from, state),
  do: {:reply, lookup(:persistent_term.get({MyApp.Cache, :config})), state}
```

- ✅ Per-tenant/per-key state: many small processes (Registry + DynamicSupervisor) over one fat GenServer — because one mailbox is one serialization point.
- ❌ Don't put pids in state without a plan for their death (monitor them or look them up by name when needed).

### Debugging a running GenServer

```elixir
:sys.get_state(pid)                       # current state (1.7+: also pid-safe with timeout arg :sys.get_state(pid, 5000))
:sys.replace_state(pid, fn state -> ... end)
:sys.trace(pid, true)                     # log every message in/out to shell
:sys.statistics(pid, true); :sys.statistics(pid, :get)   # message counts, timings
:sys.log(pid, {:last, 100})               # ring buffer of last 100 events, then :sys.get_log(pid)
:sys.suspend(pid); :sys.resume(pid)       # freeze for deterministic inspection (⚠️ blocks the process)
:erlang.process_info(pid, [:message_queue_len, :memory, :registered_name])
```

- ✅ `:sys.get_state` over `:observer` screenshots when you need an exact struct in an IEx session.
- ⚠️ `:sys.*` calls participate in the server's message loop semantics — `:sys.get_state` on a **stuck** server hangs too (pass the timeout arg); on a hot server it queues like any message.
- In tests (not prod hot paths), `:sys.suspend` + `:sys.get_state` gives determinism; never ship `sys` calls in request paths.

### Shutdown values

| `shutdown:` | Meaning | Use for |
|---|---|---|
| `:brutal_kill` | `Process.exit(child, :kill)` immediately | stateless workers, `Task.Supervisor` children (its default) |
| `n` (ms, e.g. `5_000`) | exit signal `:shutdown`, wait n ms, then kill | default for `:worker` (5_000); give bigger values to children with real cleanup (flush buffers, close files) |
| `:infinity` | wait forever for the child to exit | supervisors (`type: :supervisor`) to keep tree-order shutdown; ⚠️ **never** on a worker — a stuck worker hangs the whole shutdown, the entire release rollout/VM stop blocks forever |

- Shutdown order: supervisor signals children in **reverse start order**, waits for each to finish before signaling the next (for `:infinity`/ms values).
- ⚠️ A child trapping exits that doesn't handle `{:EXIT, _, :shutdown}` will never die — with `shutdown: :infinity` that's a wedged deploy. ✅ In trap-exit servers, make sure `terminate/2` exits or the `:shutdown` EXIT is handled.

### Hibernation

- Any callback may return `:hibernate` (or init opt `{:ok, state, :hibernate}`): process does a full GC, shrinks stacks, frees heap until next message.
- ✅ Use for thousands of long-idle processes (session holders, waiting sockets) — big memory win, at the cost of slower first-message latency after wake.
- ✅ Prefer the `:hibernate_after` start option (`GenServer.start_link(..., hibernate_after: 15_000)`) over hand-returning `:hibernate` — auto-hibernates after idle time; (available on `GenServer` opts as of 2026-09; verify for very old OTP).
- ⚠️ Hibernation is not a fix for memory *leaks* — it reclaims only unreachable data.

## Supervisors

### Strategies

| Strategy | On child failure, restart | Use when |
|---|---|---|
| `:one_for_one` | only the failed child | children are independent — ✅ the default choice |
| `:rest_for_one` | failed child + everything started **after** it | later children depend on earlier ones (e.g. pool before server that uses it) |
| `:one_for_all` | **all** children | children are only meaningful together (rare); ⚠️ nukes healthy siblings |
| (`:simple_one_for_one`) | removed (Elixir ≥1.5) — use `DynamicSupervisor` | — |

```elixir
children = [
  {Registry, keys: :unique, name: MyApp.Reg},
  {MyApp.Repo, []},
  {MyApp.Cache, name: MyApp.Cache}
]

Supervisor.start_link(children, strategy: :rest_for_one, name: MyApp.Supervisor,
                      max_restarts: 3, max_seconds: 5)   # defaults 3 in 5s; exceed ⇒ supervisor itself exits
```

- ⚠️ Restart intensity exceeded → supervisor exits with `:shutdown` → **its** supervisor restarts it (typically with the whole sibling set). If the app supervisor dies, the node stops (kernel's `:one_for_all`-ish behavior). This is intended: fast crash-loop = visible failure, not silent degradation.
- `max_restarts`/`max_seconds` are also spelled `:max_restarts`/`:max_seconds` in DynamicSupervisor opts; DynamicSupervisor adds `:max_children`.

### Restart types

| `restart:` | Restarted on | Use for |
|---|---|---|
| `:permanent` | any exit (even `:normal`) | almost everything — ✅ default |
| `:transient` | only abnormal exits (not `:normal`/`:shutdown`) | children that terminate themselves intentionally when done |
| `:temporary` | never | run-once work, task-like children, things recreated on demand |

- ✅ `:temporary` + explicit `start_child` is how you hand out workers without them resurrecting.

### DynamicSupervisor

```elixir
children = [{DynamicSupervisor, name: MyApp.DynSup, max_children: 10_000}]   # strategy is always :one_for_one

DynamicSupervisor.start_child(MyApp.DynSup, {MyApp.Session, session_id})     # child_spec built at runtime
DynamicSupervisor.start_child(MyApp.DynSup, %{id: nil, start: {MyApp.Job, :start_link, [job]}, restart: :temporary})
DynamicSupervisor.count_children(MyApp.DynSup)   # %{specs: n, active: n, supervisors: n, workers: n}
DynamicSupervisor.children(MyApp.DynSup)
DynamicSupervisor.terminate_child(MyApp.DynSup, pid)   # ⚠️ by PID, not by id
```

- Use it when children are created/removed **at runtime** with unknown ids/scale: sessions, per-user processes, jobs.
- Prefer `restart: :temporary` for most dynamic children — because "dynamic" usually means "the creator decides whether to re-create", not the supervisor.
- ⚠️ One DynamicSupervisor = one start-rate chokepoint with many children; pair with `PartitionSupervisor` for hot paths (below).
- `max_children` gives you a ceiling; exceeding returns `{:error, :max_children}` — handle it (reject/backpressure), don't ignore.

### PartitionSupervisor (hot-partition pattern)

```elixir
children = [
  {PartitionSupervisor, child_spec: DynamicSupervisor, name: MyApp.SessionSupervisors, partitions: System.schedulers_online()}
]

# Route work by key (pid or any term); hash determines partition:
DynamicSupervisor.start_child({:via, PartitionSupervisor, {MyApp.SessionSupervisors, user_id}},
                              {MyApp.Session, user_id})
```

- Why: a single supervisor serializes starts/stops/monitor churn. Partitioning by `:erlang.phash2(key)` spreads that across `partitions` supervisors — ✅ standard fix for "DynamicSupervisor is my hot spot".
- Default partitions = `System.schedulers_online()`. Same trick works with `Registry, keys: :unique, partitions: :auto` (or explicit int).

### Task

| API | Links to caller? | Await? | Notes |
|---|---|---|---|
| `Task.async/1,3` | ✅ yes | `Task.await/2` (default 5_000 ms) | caller crashes if task crashes — even **without** awaiting (link) ⚠️ |
| `Task.async/1,3` + `Task.yield/2` / `Task.shutdown/2` | yes | yield returns `{:ok, _}`/`{:exit, _}`/`nil`; MUST call `Task.shutdown` on `nil` or the task keeps running | ✅ pair for "give it X ms then give up" |
| `Task.start/1,3` | no | no | fire-and-forget; failures only in logs |
| `Task.Supervisor.start_child(sup, fun)` | no | no | supervised fire-and-forget — ✅ over `Task.start` (crashes are visible/restartable semantics) |
| `Task.Supervisor.async(sup, fun)` | links caller to task | await works | supervised but still linked |
| `Task.Supervisor.async_nolink(sup, fun)` | no | await/yield | ✅ fan-out where one failure shouldn't kill the request |
| `Task.async_stream(enum, fun, max_concurrency:, timeout:, on_timeout: :kill_task)` | streams; each item's task linked to *stream consumer* | `Stream.run/Enum.to_list` | ✅ bounded parallelism; default `on_timeout: :exit` kills the *caller* — almost always pass `:kill_task` |

- ⚠️ `Task.await` twice, or `await` after the task exited and was reaped — raises. Collect results as you stream; don't stash tasks.
- ⚠️ Default `Task.async_stream` timeout is 5_000 ms per task; long jobs need explicit `timeout: :infinity` **or** chunked work.
- Supervisor-owned tasks (a `Task.Supervisor` in your tree) give crash visibility + a place to bound concurrency; raw `Task.async` under Phoenix's request process is fine for "parallel awaits within this request" precisely *because* the link ties lifecycles together.
- ⚠️ `Task.async` inside a GenServer callback + later `Task.await` in another callback = the server can't await while serving others (it's just a blocking call in the server) — for background work from a GenServer use `Task.Supervisor.start_child` + `handle_info({ref_result...})` via monitor, or async_nolink + await in the *same* callback.

### Agent

- `Agent` = a GenServer whose whole job is "hold a value, run funs against it": `Agent.start_link(fn -> %{} end, name: ...)`, `Agent.get/3`, `Agent.get_and_update/3`, `Agent.update/3`, `Agent.cast/3`.
- ✅ Acceptable for: trivial, small, low-traffic state with no timers/monitoring/complex messages — because you get a process boundary with ~zero boilerplate.
- ❌ Not for: hot paths (every op = full message round trip + a fun shipped to the process), anything needing `handle_continue`, timeouts, or non-state side effects — ✅ then use GenServer (the Agent can be swapped 1:1 later if you kept ops behind your module's API).
- ⚠️ Anonymous funs shipped to `Agent.update` capture the *caller's* environment — big closures mean big copies.

### GenStateMachine (`:gen_statem`)

```elixir
defmodule MyApp.Door do
  @behaviour :gen_statem
  @impl true
  def callback_mode, do: :handle_event_function

  def start_link(opts), do: :gen_statem.start_link(__MODULE__, :locked, opts)

  @impl true
  def init(:locked), do: {:ok, :locked, %{}}

  # event types: {:call, from}, :cast, :info
  @impl true
  def handle_event({:call, from}, :insert_coin, :locked, data) do
    {:next_state, :unlocked, data, [{:reply, from, :ok}]}
  end
  def handle_event(:cast, :push, :unlocked, data), do: {:next_state, :locked, data, []}
end
```

- Prefer `:gen_statem` over a GenServer encoding states as data — when you have real states × events matrices, timeouts per state (`{:next_state, s, d, timeout}`), or need `:postpone`/`:hibernate` event actions; (no official Elixir wrapper as of 2026-09 — use the Erlang module directly; verify for third-party wrappers).

### Registry

```elixir
{Registry, keys: :unique, name: MyApp.Reg, partitions: System.schedulers_online()}   # one name → one pid
{Registry, keys: :duplicate, name: MyApp.PubSub}                                     # broadcast/pattern keys

Registry.lookup(MyApp.Reg, {:session, uid})          # [{pid, value}] — fast, unsynchronized
Registry.register(MyApp.Reg, {:session, uid}, meta)  # auto-unregisters when caller dies ✅
Registry.dispatch(MyApp.PubSub, topic, fn entries ->
  for {pid, meta} <- entries, do: send(pid, {:event, meta})   # ✅ dispatch keeps failures isolated to caller
end)
Registry.put_meta(MyApp.Reg, key, value); Registry.values/2   # {pid, value} tuples
```

- ✅ Prefer Registry over a "name server GenServer" — because lookup is a concurrent read with no central process.
- `lookup/2` is a plain read: the pid may be on its deathbed — ✅ prefer calling *through* the registry (`{:via, Registry, {MyApp.Reg, key}}` with `GenServer.call`) so dead targets fail loudly.
- ⚠️ Registry is **local-only**; for cross-node naming you need `:global` (usually avoid) or distribution-aware tools.
- `keys: :duplicate` + `Registry.dispatch` = minimal pubsub; for heavy fan-out prefer `Phoenix.PubSub` (which is Registry-based) — because it adds batching/sharding on top.
- `partitions: :auto` (or integer) shards the internal ets to cut hot-key contention on the registry itself.

### Application module

```elixir
defmodule MyApp.Application do
  use Application

  @impl true
  def start(_type, _args) do
    children = [...]
    Supervisor.start_link(children, strategy: :one_for_one, name: MyApp.Supervisor)
  end

  # def stop(_state) — only for whole-app teardown; rarely needed
end
```

- `use Application` gives the behaviour; `start/2` must block until the tree is up; return `{:error, reason}` to abort boot.
- App env: `Application.get_env(:my_app, :key)` reads **at call time**; `Application.compile_env(:my_app, :key)` (or `Application.compile_env/3`) pins at compile time — ✅ prefer `compile_env` for module-attribute-time constants so releases behave deterministically; ⚠️ `Application.get_env` in hot paths → move to `:persistent_term` (see ets-and-persistent-term).
- `Application.put_env/4` at runtime works in dev/test; in releases it's typically immutable — ✅ config that changes at runtime belongs in `:persistent_term`/ETS, not app env.
- Optional/temporary applications: `mod: {MyApp.Application, []}` in `mix.exs`; start phases via `start/2` returning `{:ok, pid, phase}` are a legacy path — prefer ordering inside the supervision tree.

## Supervision tree design principles

- **One supervisor per concern**; the application supervisor holds only the top supervisors: `[MyApp.RepoSup? → actually keep flat: Repo, Cache.Sup, Web.Endpoint, JobSup]`. ⚠️ Anti-pattern: one giant supervisor with 40 mixed children + `:rest_for_one` — one early crash restarts everything after it.
- **Who supervises whom = who starts it with `start_link`.** If module A `start_link`s B, A's tree must guarantee B's lifecycle; ❌ don't `spawn_link` long-lived processes from arbitrary request code — ✅ start runtime processes under a DynamicSupervisor.
- **Keep the tree shallow, siblings independent**: order matters only for genuinely dependent children (`:rest_for_one`), and independent children should not share restarts.
- **"Let it crash" applied correctly**:
  - ✅ Validate at the edges (function heads, `init`, input parsing) and return `{:error, reason}` for *expected* failures — a malformed request is data, not an anomaly.
  - ✅ Crash (raise/exit) on *anomalies*: impossible states, broken invariants, downstream infrastructure lying. The supervisor restarts into a clean state; state corruption is worse than downtime.
  - ❌ Catch-all `rescue` in every callback — converts anomalies into zombies holding corrupt state.
  - Rule of thumb: would retrying from scratch fix it? → crash. Is it the caller's fault? → reply `{:error, ...}`.
- ⚠️ Avoid bottleneck supervisors at runtime: the *supervisor* isn't in the message path, but starting children through one DynamicSupervisor is — partition when child churn is hot (see PartitionSupervisor).
- ✅ Give every supervisor a descriptive `name:` — crash reports then read "MyApp.SessionSup" not `#PID<...>`.

## Testing OTP

```elixir
# start under the test supervisor; auto-shutdown; raises (with reason) on failure
pid = start_supervised!({MyServer, arg: 1})
pid = start_supervised!(%{id: MyServer, start: {MyServer, :start_link, [1]}, restart: :temporary})

# verify restarts: kill the child, observe a new one
pid1 = start_supervised!({MyServer, []})
Process.exit(pid1, :kill)                      # brutal → :permanent restarts, :temporary doesn't
assert_receive {:restarted, _}                 # e.g. parent sends :DOWN/monitor, or:
ref = Process.monitor(pid1)
assert_receive {:DOWN, ^ref, :process, ^pid1, :killed}
pid2 = :sys.get_state(MyServer) |> ... # or look up by name — pid2 != pid1

# deterministic state inspection
:sys.suspend(MyServer)
assert %{data: 42} = :sys.get_state(MyServer)
:sys.resume(MyServer)
```

- ✅ Prefer `start_supervised!/1` over `start_link` in tests — because cleanup is automatic (children are shut down after each test) and startup failures raise instead of leaving zombies. (Test helper lives in `ExUnit.Callbacks`; async tests + `start_supervised!` are fine — the test supervisor is per-test.)
- ⚠️ Named processes in `async: true` tests collide across tests — ✅ generate names (`:"#{test_name}-#{System.unique_integer()}")`) or keep those tests serial.
- Kill-and-restart tests: `:permanent` children restart immediately; give the supervisor a name and re-resolve by name, or monitor before killing. For intensity-exceeded behavior use `max_restarts: 0` (or low) in a test-local supervisor.
- Assert on effects, not sleeps: `assert_receive` on messages the server sends, `:sys.get_state` only when nothing better exists.
- `capture_log: true` (or `ExUnit.CaptureLog.with_log/1`) keeps restart storm logs from flooding test output.
- For `terminate/2` tests: `Process.flag(:trap_exit, true); pid = start_supervised!({...}); :ok = GenServer.stop(pid)` then assert the cleanup message.

## Worked GenServer skeleton (annotated)

```elixir
defmodule MyApp.Session do
  use GenServer, restart: :transient, shutdown: 10_000   # transient: don't restart clean exits

  @idle_timeout :timer.minutes(30)
  @enforce_keys [:session_id]
  defstruct [:session_id, data: %{}, timer: nil]

  # -- Client API (runs in CALLER process) --------------------------------
  def start_link(session_id) do
    GenServer.start_link(__MODULE__, session_id,
      name: {:via, Registry, {MyApp.SessionRegistry, session_id}})
  end
  def put(session_id, key, val),  do: GenServer.call(via(session_id), {:put, key, val})
  def snapshot(session_id),       do: GenServer.call(via(session_id), :snapshot)
  def fire_and_forget(session_id, msg), do: GenServer.cast(via(session_id), {:log, msg})
  defp via(id), do: {:via, Registry, {MyApp.SessionRegistry, id}}

  # -- Server (runs in the SESSION process) -------------------------------
  @impl true
  def init(session_id) do                          # FAST — the tree blocks on this
    state = %__MODULE__{session_id: session_id}
    {:ok, state, {:continue, :restore}}            # slow load happens next turn
  end

  @impl true
  def handle_continue(:restore, state) do
    state = %{state | data: MyApp.Store.load(state.session_id)}
    {:noreply, arm_idle_timer(state)}
  end

  @impl true
  def handle_call({:put, k, v}, _from, state) do
    {:reply, :ok, arm_idle_timer(%{state | data: Map.put(state.data, k, v)})}
  end
  def handle_call(:snapshot, _from, state), do: {:reply, state.data, state}

  @impl true
  def handle_cast({:log, msg}, state), do: {:noreply, %{state | data: log(state.data, msg)}}

  # catch-all: monitors, EXITs, stray sends — an unhandled message CRASHES the server
  @impl true
  def handle_info({:DOWN, _ref, :process, _pid, _reason}, state), do: {:noreply, state}
  def handle_info(:idle, state) do
    MyApp.Store.persist(state.session_id, state.data)
    {:stop, :normal, state}                        # clean exit; :transient ⇒ no restart
  end
  def handle_info(_other, state), do: {:noreply, state}

  @impl true
  def terminate(_reason, state), do: MyApp.Store.persist(state.session_id, state.data)  # best-effort only

  defp arm_idle_timer(%{timer: t} = state) do
    t && Process.cancel_timer(t)
    %{state | timer: Process.send_after(self(), :idle, @idle_timeout)}
  end
end
```

- Note the split: client API functions run in the **caller**, callbacks in the **server** — never call client API from inside a callback with the same name (that's the self-call deadlock).
- ✅ Prefer `handle_call` + Registry `via` over raw `send` to by-name pids — because a dead target then fails loudly instead of silently vanishing.

## Supervisor tree sketch

```elixir
children = [
  MyApp.Repo,                                                  # DB, own pool
  {Registry, keys: :unique, name: MyApp.SessionRegistry, partitions: System.schedulers_online()},
  {PartitionSupervisor, child_spec: DynamicSupervisor, name: MyApp.SessionSupervisors},
  {Task.Supervisor, name: MyApp.TaskSup},                      # supervised background work
  {MyApp.Cache, name: MyApp.Cache},                            # ETS owner (protected by supervision)
  {MyApp.CacheSweeper, []},                                    # periodic TTL sweeper
  {MyApp.Web.Endpoint, []}                                     # last: depends on everything above
]

Supervisor.start_link(children, strategy: :rest_for_one, name: MyApp.Supervisor)
```

- `:rest_for_one` order = dependency order: if the Registry dies, the session supervisors and everything after restart; if the endpoint dies, nothing before it churns.
- ⚠️ Put caches (ETS owners) *before* their consumers so a cache restart invalidates dependents rather than the reverse.

## Restart-intensity tuning

- Defaults (`max_restarts: 3, max_seconds: 5`) are sensible; lower `max_seconds` (e.g. 1-2s) for fast crash-loop detection in tests, raise `max_restarts` only for trees with many intentionally flaky external dependencies.
- ⚠️ Restarts cascade: a child that exceeds intensity exits its supervisor, which counts against the *parent's* intensity. A tree of deep `:rest_for_one` chains can take the whole app down from one bad leaf — that's by design (fail visibly), but keep chains shallow.
- ✅ For dependencies that flap (DB down), prefer crashing the child quickly (short timeouts) — fast, loud failures recycle cleanly — over retry loops inside `init` that mask the outage.
- ExUnit trick: `start_supervised!({Supervisor, ...})` with `max_restarts: 0` reproduces "give up immediately" behavior deterministically.

## `format_status` and observability

- `use GenServer` registers callbacks; override `format_status/1` (return `[:ok_state... | map()]`-style) to redact secrets from crash reports and `:sys.get_state` output — ⚠️ default dumps your whole state struct, tokens included; (signature is the modern 1-arity callback; the old 2-arity `format_status/2` is deprecated — verify on your Elixir version).
- ✅ Add a `telemetry` event on start/stop in `init`/`terminate` for process count tracking of dynamic populations.

## Crash-report anatomy

- A GenServer crash logs: pid, registered/via name, last messages in/out (recent), state (via `format_status`), ancestors (`$ancestors`), and initial call. The **initial call** tells you which module's `start_link` created it — the fastest "who owns this process" answer in a live system.
- `{:EXIT, pid, reason}` where `reason` is `:killed` = someone `Process.exit(pid, :kill)`ed it (supervisor shutdown `:brutal_kill`, or a human); `:shutdown` = ordered supervisor stop; anything else = an exception/crash.
- ✅ When reading crash logs: find the *initial call* first (ownership), then the *last message received* (what triggered it) — that pair resolves most incident reports without a repro.

## Common GenServer mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| `GenServer.call(self(), ...)` inside a callback | guaranteed deadlock ⚠️ | call the function; or `{:noreply}` + `handle_continue` |
| Long/blocking work in `handle_call` (DB, HTTP, huge loop) | one mailbox = all clients queue behind it; cascading call timeouts | move work out (Task + reply later), shard the server, or add a queue with backpressure |
| `cast` for reads or must-succeed writes | no delivery guarantee, no error path | use `call`; reserve `cast` for lossy updates |
| Call timeout `:infinity` by default | hung callers pile up invisibly ⚠️ | explicit generous-but-finite timeouts; handle `exit: {:timeout,...}` |
| No catch-all `handle_info` | any stray message (monitor, timer, port) crashes the server | `def handle_info(_other, state), do: {:noreply, state}` + log |
| Bare map/tuple state, no struct | silent key typos, no typespec, unreachable pattern-match errors | struct + `@enforce_keys` + `@type t` |
| Heavy work in `init/1` | blocks whole supervision tree boot | `handle_continue` chain; lazy-load |
| Leaked `Process.send_after` refs | ghost messages hit `handle_info` after restart; timer buildup | store timer ref in state; `Process.cancel_timer/1` before re-arm |
| Shared mutable-ish state in one named GenServer as global bottleneck | throughput ceiling = one process; tail latency | partition (`PartitionSupervisor`, Registry keys, sharded ETS) |
| `rescue` all exceptions in callbacks | corrupt state survives, system degrades silently | validate at edges; crash on anomalies |
| Relying on `terminate/2` for critical cleanup | skipped on kills, non-trapping normal exits, node loss ⚠️ | ownership + monitors; external resources managed by their pools |
| `GenServer.cast` from one server to itself in a chain with `call` | cycles = deadlock; casts to self are OK but `call` to self is not | audit message graph; break cycles with `handle_continue`/`send_after(self(), ..., 0)` |
| `Task.await` stored for later (across callbacks) | raises / blocks the whole server while awaiting | `Task.Supervisor.async_nolink` + `handle_info` on task messages, or await in the same callback |
| Treating `{:error, reason}` from `start_link` as "retry later" | burns restart intensity → takes supervisor down ⚠️ | fail after init, or supervision-level retry design |
| Global ETS/name lookup assumptions across nodes | Registry/local names don't exist remotely | explicit distribution design (see concurrency-and-scalability) |
