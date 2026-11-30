# Debugging & Troubleshooting

> Field manual for debugging live Elixir/BEAM systems: triage, crash-report decoding, runtime introspection, tracing, and per-area playbooks.
> Read when: a process crashes or restart-loops, a request hangs, latency or memory degrades, a node must be attached to, or a supervisor report / erl_crash_dump needs decoding.

## 1. Triage — classify before touching anything

Four symptom classes. First move differs per class; misclassifying wastes hours.

```
Symptom?
├─ CRASH (process died / restart loop)
│   1. Read the log around the FIRST occurrence (not the restart noise)
│   2. Extract: errorContext, reason tuple, offender id/mfargs, Last message, State
│   3. reason :shutdown / reached_max_restart_intensity → real cause is EARLIER in log
│   4. No log line? Check crash loop is restart-intensity, then look at kernel/exit reasons (§2-3)
├─ HANG (no error, no reply, CPU idle)
│   1. :recon.proc_count(:message_queue_len, 10)  → unbounded mailbox?
│   2. :erlang.process_info(pid, :current_stacktrace) → stuck in receive? gen call?
│   3. Map the sync-call chain A→B→A (deadlock) or find missing reply clause
│   4. :erlang.system_monitor state → busy_dist_port / busy_port?
├─ SLOW (alive, latency up)
│   1. Ecto? [:repo, :query] telemetry: queue_time vs query_time vs decode_time (§12)
│   2. :etop / :observer.start → reductions + memory per process
│   3. :msacc → scheduler time distribution (NIF/scheduler thrash is visible here)
│   4. Message queue on :user / group leader → IO saturation (§14)
└─ WRONG OUTPUT (no crash, no latency)
    1. Bisect layer by layer: params → controller → context → query → response
    2. dbg() at boundaries; Logger.metadata(request_id) for correlation
    3. Check the boring causes: wrong env loaded, stale module attr (§bugs), cached value, timezone
```

✅ Prefer classifying first over "let me add some puts" — because random instrumentation on the wrong branch burns a redeploy cycle.

### Triage quick-start — one copy-paste block

Attach (§11), then run this battery; it answers 80% of "what hurts" in under a minute:

```elixir
:erlang.memory(:total); :erlang.system_info(:process_count); :erlang.system_info(:atom_count)
:recon.proc_count(:message_queue_len, 10)   # hangs / backpressure
:recon.proc_count(:memory, 10)              # leaks
:recon.proc_count(:reductions, 10)          # CPU (sample twice, diff)
:recon.bin_leak(10)                         # retained binaries
length(:ets.all())
# then:
:erlang.system_monitor(self(), [busy_dist_port: true, busy_port: true, long_gc: 300, long_schedule: 300])
```

✅ Prefer this fixed battery over one-off introspection — because it is comparable between "before" and "after" and misses nothing by memory. Keep output in the incident notes: the *trend* between two samples is usually the diagnosis.

## 2. Decoding supervisor reports

```console
=SUPERVISOR REPORT==== 2-Sep-2026::10:44:12.881 ===
    supervisor: {local,'Elixir.MyApp.Supervisor'}
    errorContext: start_error
    reason: {{:badmatch, {:error, :econnrefused}},
             [{'Elixir.MyApp.Cache', :init, 1, [...]}]}
    offender: [{:pid, :undefined},
               {:id, :cache},
               {:mfargs, {'Elixir.MyApp.Cache', :start_link, []}},
               {:restart_type, :permanent},
               {:shutdown, 5000},
               {:child_type, :worker}]
```

Anatomy:

| Field | Meaning | How to read it |
|---|---|---|
| `errorContext` | why supervisor is reporting | `start_error` = child failed to start; `child_terminated` = child ran then died; `shutdown` = supervisor giving up (restart intensity) |
| `reason` | child's raw exit reason | the actual error — match this against §3 |
| `offender` `:id` | child id in the supervisor spec | names the module to open |
| `offender` `:mfargs` | `{mod, fun, args}` used to start | shows `start_link` args — errors often hide in these |
| `offender` `:restart_type` | `:permanent/:transient/:temporary` | tells you if it *should* survive this fault |
| `offender` `:shutdown` | shutdown timeout / `:brutal_kill` | how long a graceful stop is allowed |

Restart intensity exceeded — the classic misread:

```console
=SUPERVISOR REPORT==== ... ===
    supervisor: {local,'Elixir.MyApp.Supervisor'}
    errorContext: shutdown
    reason: reached_max_restart_intensity
    offender: [{:id, :worker_pool}, ...]
```

⚠️ This entry is the EFFECT, not the cause. When a child exceeds the restart budget (default: more than 1 restart per 5 seconds), the supervisor terminates and its children exit with `:shutdown`, cascading upward until a higher supervisor (or the VM) stops. **Scroll up in the log** — the first crash entry for that child is the root cause. `reached_max_restart_intensity` with the earliest error is the pair to grep for.

GenServer crash reports (Elixir Logger format):

```console
[error] GenServer MyApp.Worker terminating
** (FunctionClauseError) no function clause matching in MyApp.Worker.handle_call/3
    (my_app 1.0.0) lib/my_app/worker.ex:45: MyApp.Worker.handle_call({:process, nil}, {#PID<0.234.0>, :ref}, %{})
    ...
Last message (from #PID<0.234.0>): {:process, nil}
State: %{queue: [], retries: 3}
Client #PID<0.234.0> is alive
```

- exception + stacktrace = what and where.
- `Last message` = the call/cast that triggered it (often the input that matters).
- `State` = current state snapshot — very frequently the actual culprit.
- `Client ... is dead` — the *caller* crashed first; investigate the client.

### Erlang-format crash lines (what the shell itself prints)

```
=ERROR REPORT==== 2-Sep-2026::10:44:12.881 ===
    ** State machine #Ref<0.1.2.3> terminating
    ** Last event = {timeout, ...}
    ** When server state = ...
    ** Reason for termination = error:function_clause
```

- `=ERROR REPORT=` / `=SUPERVISOR REPORT=` / `=PROGRESS REPORT=` (child started/stopped — noise in an incident, gold when reconstructing a timeline) come from Erlang's logger, formatted differently than Elixir Logger lines.
- `proc_lib`-started processes (all GenServers/Tasks/Supervisors) get the rich report; a naked `spawn` that crashes prints only a bare process exit (or nothing) — another reason to never spawn unsupervised (see anti-patterns).
- Task crashes surface in the caller (linked): `** (Task exit) ... exited in: Task.await/2` with the original stacktrace under `The following exceptions happened at delegate start` — read the DELEGATE trace, not just the await line.

## 3. Exit-reason catalogue

| Exit reason | Elixir exception | Typical causes / first check |
|---|---|---|
| `{:badmatch, v}` | `MatchError` | `{:ok, x} = f()` where f returned `{:error, _}`; map pattern with wrong shape; destructuring a changed API |
| `{:case_clause, v}` | `CaseError` | `case` with no matching clause and no catch-all; unexpected value fell through |
| `{:function_clause, args}` | `FunctionClauseError` | no function head matched — wrong type/shape argument, or a clause assumption (e.g. non-empty list) violated |
| `{:with_clause, v}` | `WithClauseError` | a `<-` step in `with` returned something unmatched and there is no `else` |
| `badarg` | `ArgumentError` | invalid arg: bad binary/bitmap, `String.to_existing_atom` miss, `:erlang` primitives, regex compile |
| `badarith` | `ArithmeticError` | arithmetic on nil/atom/binary: `nil + 1`, division semantics, int overflow of :erlang ops that expect integers |
| `{:badarity, {fun, args}}` | `ArgumentError` | anonymous fn applied with wrong arity — common in `spawn/Enum` callbacks after refactor |
| `undef` | `UndefinedFunctionError` | typo'd module/fn, module not loaded (release missing dep), app not started, module name differs dev vs prod (config-driven module) |
| `noproc` | `ArgumentError` | `GenServer.call` to a dead or never-started process; process name unregistered where you called it |
| `killed` | — | untrappable `:kill` exit — supervisor escalation, `:erlang.exit(pid, :kill)` |
| `normal` | — | graceful exit. ⚠️ A linked process receiving `:normal` exit does NOT die (unless it traps exits and propagates). A `Task` that returned normally is not an error |
| `shutdown` | — | supervisor-ordered shutdown, or restart-intensity cascade (§2) |
| `:timeout` | exit `{:timeout, {GenServer, :call, [...]}}` | `GenServer.call` exceeded 5s default — server slow, overloaded, or deadlock (§14) |
| `noconnection` | — | distributed call to a node that lost connection (net tick) — `:global`/`:rpc`/global GenServers |
| `system_limit` | — | VM limit hit: atoms, processes, ports, ETS tables, distribution channels. Check `:erlang.system_info(:process_count)` etc. |

⚠️ Elixir wraps Erlang exit reasons: the log shows the *tuple*, not the exception — learn both forms.

### Exact strings worth grepping (log-friendly forms)

| Log string | Underlying problem |
|---|---|
| `no match of right hand side value` | `{:badmatch, ...}` — see table above |
| `no function clause matching in` | `function_clause` — open the listed module:line |
| `no case clause matching` | `case_clause` |
| `no with clause matching` | `with_clause` (missing/too-narrow `else`) |
| `exited in: GenServer.call/3` + `:timeout` | call timeout (§12/§16) — identify the server from the tuple |
| `connection not available and request was dropped from queue` | Ecto pool exhaustion (§12) |
| `DBConnection.OwnershipError` | sandbox checkout missing (test env, §12) |
| `reached_max_restart_intensity` | restart budget blown (§2) — root cause is ABOVE |
| `bad return value` | wrong handler return shape (e.g. `{:ok, state}` from `handle_call`) |
| `noproc` / `no process` | call to dead/unregistered process (§3) |
| `you attempted to apply ... which is not a fun` | `badarity`/fun-shape problem in spawn/Enum callback |
| `cannot find ownership process` | test-process not allowed by sandbox (§12) |
| `too many processes` / `system_limit` | VM limit hit (§3) |

## 4. Stacktrace mechanics

- **Tail-call optimization erases frames.** `def loop(x), do: loop(x + 1)` runs in constant stack — and its stacktrace shows only the entry point, not the 10_000 recursive hops. ⚠️ Do not conclude "this function was never called" from a short trace.
- **Body recursion keeps frames** (`x = step(y); x + 1`): better for debugging and for natural accumulation, but deep inputs grow the stack → crash on huge data.
- ✅ Prefer tail recursion for unbounded loops (streams, sockets, FSM loops); prefer body recursion when depth is bounded by data shape and you value traceable frames.
- `__STACKTRACE__/0` inside `rescue`/`catch` returns the live stacktrace. ✅ Re-raise with context + `__STACKTRACE__` rather than logging-and-swallowing:

```elixir
rescue
  e ->
    Logger.error("wrap failed: #{Exception.message(e)}")
    reraise e, __STACKTRACE__
end
```

- Stacktrace format: `{module, fun, arity, [file: ..., line: ...]}`; `arity` is an integer or a `_.._` range list for ambiguous calls.
- `Process.info(pid, :current_stacktrace)` / `:backtrace` introspect a *running* process without interrupting it (§7).

## 5. IEx toolbox

```elixir
# in an IEx session (or remote shell):
h Enum.chunk_every    # docs
i "abc"               # type info (value info: byte_size, data structure)
v 3                   # re-evaluate history item 3
flush()               # drain inbox — critical after debugging pings
open MyApp.Worker     # jump to source; also open/2 with fun, open in stacktrace
recompile()           # recompile current Mix project in-place
whereami()            # show source around current position (in pry/break)

require IEx
IEx.pry()             # pause THIS process when run under iex; needs `require IEx`
                      # ⚠️ blocks the process; requires an attached shell (iex, not mix run)

IEx.break! MyApp.Worker.handle_call / 3   # set breakpoint (stop after 1 hit by default)
IEx.break! MyApp.Worker.handle_call / 3, limit: 10   # fire N times before stopping
# when stopped: whereami(), scope inspection, `continue`, `n`/`s` stepping
```

- ✅ Prefer `IEx.break!` over `IEx.pry` — because it needs no code change and works on code you cannot edit (deps).
- ⚠️ `dbg()` (Elixir 1.14+) prints value + AST + location; chains beautifully: `data |> transform() |> dbg()`. Prefer it over IO.inspect for throwaway tracing — because it shows the pipeline context, not just a value. Returns the value, so it composes into the pipeline non-destructively.
- Breakpoints only work on interpreted code paths under IEx; NIF and some macro-heavy code paths may not stop cleanly (verify per-project).
- ⚠️ `IO.inspect`/`dbg` output is TRUNCATED by default (`Inspect.Opts` limit: 50 elements, printable_limit: 4096 chars) — a "missing" field in debug output may be truncation, not absence. Raise temporarily: `IEx.configure(inspect: [limit: :infinity])` (careful on huge structures).
- In a stopped breakpoint or pry session, `Process.info(self())` works like anywhere else — you are inside the real process, with its real state and mailbox visible via `:sys` tools.

### Debugging workflow inside IEx

```elixir
# 1. Reproduce with visibility
recompile()                    # after a targeted code change
:sys.trace(Process.whereis(MyApp.Worker), true)   # watch messages live
# 2. Poke the real server
send(Process.whereis(MyApp.Worker), {:probe, self()})   # only if handle_info tolerates it
:sys.get_state(Process.whereis(MyApp.Worker))
# 3. Time something
:timer.tc(fn -> MyApp.Expensive.run() end)   # {microseconds, result}
```

✅ Prefer `:timer.tc/1` over wall-clock arithmetic in the shell — because it measures the actual call, not your typing latency.

## 6. Logger configuration for debugging

```elixir
# levels: :debug < :info < :warning < :error < :none
Logger.configure(level: :debug)          # runtime, affects all future messages

Logger.metadata(request_id: req_id)      # per-process metadata
Logger.metadata(Map.new(opts))           # merge form
Logger.debug(fn -> "expensive #{compute()}" end)   # lazy — avoids computing when level is off
```

- (as of 2026-09) **Logger backends are deprecated** (removal targeted for the Elixir 2.0 era). ✅ Prefer Erlang `:logger` handlers — because backends are a compatibility shim over them; configure the default handler or add your own via `:logger.add_handler/3`.
- Compile-time pruning: messages below the *compile-time* level are compiled out entirely; setting runtime level lower than compile-time level yields nothing (a classic "why don't my debugs appear" trap — check both).
- ⚠️ Logger with default sync threshold can become a bottleneck under heavy load; for debugging spikes, temporary level raises are safer than permanent debug-level prod.
- **Request correlation**: a debugging session lives or dies on being able to group one request's lines:

```elixir
# plug/router entry:
Logger.metadata(request_id: req_id, tenant_id: tid)   # per-process; child processes do NOT inherit it
# spawned Task/cast target: pass req_id explicitly and Logger.metadata(request_id: req_id) there
# formatter (1.15+ default handler):
config :logger, :default_formatter,
  format: "[$level] $time $metadata$message\n",
  metadata: [:request_id, :tenant_id]
```

✅ Prefer metadata + formatter over string-embedded ids — because fields stay structured for log systems, and `Logger.metadata/1` merges instead of overwriting.

## 7. Runtime introspection

```elixir
:sys.get_state(pid)                    # GenServer state snapshot (no stop)
:sys.get_state(pid, 5_000)             # with timeout — safe-ish on busy servers
:sys.trace(pid, true)                  # every message in/out printed to the shell
:sys.log(pid, {:stdout, 100})          # ring buffer of last 100 messages
:sys.statistics(pid, true)             # enable per-process statistics collection

:erlang.process_info(pid)              # full keyword list
:erlang.process_info(pid, :message_queue_len)
Process.list()                         # all pids
Process.registered()                   # all registered atom names
Process.whereis(:my_server)            # pid or nil (dead / unregistered)

:erlang.system_info(:process_count)    # live process count (vs :process_limit)
:erlang.system_info(:atom_count)       # vs :atom_limit — atom exhaustion watch
:erlang.system_info(:port_count)       # vs :port_limit — sockets/files
length(:ets.all())                     # ETS table count (vs :ets_limit)

:observer.start()                      # GUI: apps, supervision trees, processes, ETS, sockets
:etop.start(interval: 5_000, lines: 20)  # top-like process table (reds, memory, mq)
:msacc.start(1_000); :msacc.print()    # microstate accounting — scheduler time breakdown
```

Key `:erlang.process_info` fields:

| Field | Read it as | ⚠️ Signal |
|---|---|---|
| `:message_queue_len` | inbox length | sustained growth = consumer slower than producer (backpressure missing) |
| `:memory` | bytes | climb over time = leak candidate |
| `:reductions` | work units since spawn | *delta between two samples* ≈ CPU share |
| `:binary` | refc binary refs held | leak of >64KB binaries (§13) |
| `:dictionary` | process dictionary | ⚠️ should be small/empty; abuse hides state here |
| `:initial_call` | spawn-time fn | shows `:proc_lib` wrapper for gen processes — not the real loop |
| `:registered_name` | atom name | nil for anonymous |
| `:status` | `:waiting/:running/:garbage_collecting/...` | `:waiting` + stuck stacktrace = hang candidate |
| `:current_stacktrace` | live stack | where it is blocked right now |
| `:links`, `:monitors`, `:monitored_by` | topology | who else dies / watches this |

⚠️ `process_info(pid, :messages)` copies the ENTIRE mailbox to the caller — on a 100k-message queue this can OOM the shell. ✅ Prefer `:message_queue_len` for diagnosis and `recon` for inspection — because recon avoids the copy.

Remote observer: start `:observer.start()` from a shell attached to the target node; the GUI lets you switch nodes. Requires same cookie and reachable EPMD ports (firewall note for k8s: this is why a pod-local attach is often easier).

## 8. recon essentials

```elixir
:recon.proc_count(:message_queue_len, 10)  # top 10 mailboxes — first tool for hangs
:recon.proc_count(:memory, 10)             # top 10 memory users
:recon.proc_count(:reductions, 10)         # sample twice, diff → CPU hotspots
:recon.bin_leak(10)                        # processes holding most refc-binary refs
:recon_trace.calls({MyApp.Repo, :insert, :_}, 50)   # trace calls, hard-capped 50 msgs/s
```

- ✅ Prefer recon over raw `:erlang.process_info` / `:dbg` — because it avoids copying big mailboxes and adds automatic rate limiting to tracing.
- `:recon_trace.calls/2,3` (verify arities on your recon version): rate-limited tracing; the second argument is a max messages/second cap after which tracing disables itself — this is the safety valve that makes prod tracing survivable.
- `:recon.bin_leak/1` prints processes holding most `:binary` refs with their *binary content samples* — the fastest route to "which HTTP body is retained".

## 9. Production tracing etiquette

- Tracing is not free: every traced send/receive/call costs scheduler time. ⚠️ Tracing a hot function on a busy prod node can take the node down faster than the bug.
- Rules of engagement:
  1. Always use a rate limit (`:recon_trace` max_rate). `:dbg` has no auto-limit — treat as dangerous on prod.
  2. Narrowest match first: one module/function/one pid, not all processes.
  3. Short windows; disable immediately after capture. `:recon_trace.clear()` stops everything.
  4. One node at a time; correlate by request id instead of tracing cross-node.
  5. Traced payloads are copied — avoid tracing functions whose args are huge binaries.
- ✅ Prefer telemetry (app-defined events, always-on, cheap) over tracing for steady-state observability; reserve tracing for "telemetry says where, tracing says why".

### Raw tracing (when recon is not enough)

```elixir
:dbg.start()
:dbg.tracer()
:dbg.p(:all, :c)                              # trace calls on all processes
:dbg.tp({MyApp.Worker, :handle_call, 3}, [:x])  # eXception return + calls
# ... capture, then ALWAYS clean up:
:dbg.stop(); :dbg.stop_clear()
```

- ⚠️ `:dbg` has no automatic rate limit; a hot traced function floods the tracer and degrades the node. Prefer `:recon_trace` on prod — because it self-disables at the rate cap. Use `:dbg` only in dev/test or on quiet nodes, and always `:dbg.stop_clear()` after (leaving a tracer attached outlives your shell).
- Match specs in `:dbg.tp/2` / `:erlang.trace_pattern/3` can filter by argument value (`[{:_, [{:==, ...}], []}]`-style) — powerful, terse, and easy to get wrong; build them with `:dbg.fun2ms/2`-style funs (verify availability in your shell context) rather than hand-writing.

## 10. Crash-dump analysis

```console
$ head -1 erl_crash_dump
Dump was written at 2026-09-02 10:44:12
eheap_alloc: Cannot allocate 1234567890 bytes of memory (of type "heap").
```

- erl_crash_dump is written when the VM hits fatal conditions (heap exhaustion, `erl +hmax` kills, `:erlang.halt(:abnormal)` variants, supervisor "kill whole node" paths).
- Sections (`=memory`, `=proc`, `=port`, `=fun`, ...) are a snapshot of the whole node — including every process' stack and dictionary. ⚠️ Dumps can be GB-scale; ensure the dump path has space (env `ERL_CRASH_DUMP`) and consider `ERL_CRASH_DUMP_SECONDS=0` to skip writing when disk is scarce.
- ✅ Prefer `:crashdump_viewer.start()` over grepping the raw file — because it renders process/memory/port tabs and call stacks from the dump offline (no code execution from the dump — safe to carry around).
- Quick greps that work: largest memory blocks under `=proc`, `=proc_stack` for what each process was doing at death, repeated identical stacks → single culprit.

### Evidence to collect BEFORE restarting a wedged node

Once you restart, everything above is gone. In order of value per second spent:

1. `Logger` flush + capture recent log lines (or `journalctl`/log-driver equivalent).
2. The §1 triage battery output (`proc_count` × 3 + `bin_leak`).
3. `:erlang.system_info(:process_count)`/`(:atom_count)` — proves/strikes limit theories.
4. Trace ONE high-value call briefly (`:recon_trace.calls({Mod, :fun, :_}, 20)`), capture, clear.
5. `:sys.get_state` on the 2-3 suspicious named processes.
6. Then (and only then) restart — often the restart fixes the incident and destroys the evidence.

## 11. Remote shells

```bash
# OTP release on the host:
bin/my_app remote        # new hidden node + remote console (preferred)
bin/my_app attach        # attaches to the node's own console (no separate node)

# manual (if releases are not in play):
iex --sname debug --remsh my_app@host --cookie $COOKIE
iex --sname debug --hidden --remsh my_app@host --cookie $COOKIE   # explicit hidden
```

- `remote` starts a *separate* node: your IEx crash does not take the target with it. ✅ Prefer `remote` over `attach` — because attach shares the VM's group leader and a bad interaction there is much more expensive.
- ⚠️ `q()` in a remote/attached shell stops the REMOTE node, not your shell. To leave, use the user switch command (Ctrl-G then `q`) or close the terminal — verify behavior for your release tooling.
- ⚠️ The distribution cookie is full code-execution trust for anyone holding it. Set via env/vm.args, never in git, never in shell history.
- Hidden nodes (`--hidden`, and release `remote` does this) do not appear in other nodes' `:nodes` lists — no cluster side effects, no global name visibility surprises.
- In containerized/k8s deployments you typically exec into the pod and run `bin/<app> remote` there rather than opening distribution ports to the world.

## 12. Ecto playbook

```console
** (DBConnection.ConnectionError) connection not available and request was dropped
from queue after 15401ms. This happens when the pool is overloaded and all the
connections are busy...
```

- = pool exhaustion. Every checkout is busy and the request waited past `queue_target` (default 50ms) measured over `queue_interval` (default 1000ms).
- Checklist, in order:
  1. **Transactions holding connections across external calls** (HTTP inside `Repo.transaction`) — the classic. ✅ Prefer keeping transactions DB-only.
  2. Missing check-in: manual `Repo.checkout` paths that raise before checkin.
  3. Genuinely undersized pool vs concurrency (`pool_size`), or DB-side max_connections smaller than sum of pool sizes × pods.
- Read telemetry instead of guessing:

```elixir
# :telemetry event [:my_app, :repo, :query]
# measurements: total_time, decode_time, query_time, queue_time  (nanoseconds)
queue_time high   → pool pressure (this §)
query_time high   → DB-side slowness (indexes, locks, plan)
decode_time high  → huge result sets / heavy types
```

Attaching a throwaway debugging handler:

```elixir
:telemetry.attach_many(
  :dbg_repo,
  [[:my_app, :repo, :query], [:my_app, :repo, :query, :error]],
  fn event, measurements, metadata, _ -> Logger.warning("#{inspect(event)} #{inspect(measurements)} #{metadata.query}") end,
  %{}
)
# later: :telemetry.detach(:dbg_repo)
```

- ✅ Prefer event name lists from `Ecto.Repo` docs for your version (also `[:my_app, :repo, :transaction]` family) — verify event names before writing dashboards around them.

- `Repo.explain(:analyze, query)` (also takes changesets) — prints the DB plan; verify the minimum Ecto version for your app before relying on it in older dep trees.
- Sandbox interplay in tests: `Ecto.Adapters.SQL.Sandbox` mode `:manual` + `async: true` checks out per-test; `DBConnection.OwnershipError` ("cannot find ownership process") = the code runs in a process that was never checked out (spawned tasks without explicit allow).
- ⚠️ A deadlocked/hung query also exhausts the pool — if queue_time exploded with no code change, check DB-side locks before blaming app code.

## 13. Phoenix playbook

- Telemetry first: `[:phoenix, :endpoint, :start/:stop]` (total request time), `[:phoenix, :router_dispatch, :stop]` (per-route with plug timings in metadata). ✅ Prefer attaching metrics to these events over ad-hoc timing wrappers.
- Channel lifecycle events exist (`[:phoenix, :channel_joined]`, `[:phoenix, :channel_handled_in]`) — join-rate vs handle-rate divergence flags topic storms.
- **Channel leaks**: every channel is a process. Symptoms: process count grows with unique clients/topics and never falls. Check: `:erlang.system_info(:process_count)` trend vs connection churn; supervise channels (they live under the socket's supervisor — a socket that exits should reap its channels; leaks usually come from custom tracking/presence state or subscriptions outside the channel process).
- ⚠️ Heavy work directly in `handle_in/3` blocks that channel process and grows its mailbox → client timeouts that look like "WebSocket is flaky". ✅ Prefer `Task.Supervisor.async_nolink` + reply in `handle_info`, or a dedicated worker with a queue.
- LiveView telemetry events exist per lifecycle (`[:phoenix, :live_view, :mount/:handle_params/:handle_event]`, `[:phoenix, :live_component, ...]` — verify exact names for your Phoenix version before alerting on them).
- Symptom decoder:
  - "socket connects, channel join hangs" → the channel's `join/3` is doing IO or `call`ing a busy server. Join must be fast; move work out.
  - "clients disconnect in waves" → :global/net-split events, or a supervised socket supervisor restarting (check PROGRESS REPORTs).
  - "process count == live user count forever" → presence/registry rows not cleaned on abnormal disconnect (socket `terminate` not running on kill — a common leak: cleanup must tolerate not being called; use monitors on the socket process instead).
- Presence and registry (`Phoenix.Presence`, `Registry`) are ETS-backed: unusual memory here is duplicate-tracking churn, not binary leaks.

## 14. Memory playbook

| Leak class | Detection | First moves |
|---|---|---|
| refc binaries (>64KB, off-heap, shared) | `:recon.bin_leak(10)`; `process_info(pid, :binary)` | processes retaining HTTP/upload bodies; proc-dict or ETS caches of raw payloads; missing early GC |
| atom table | `:erlang.system_info(:atom_count)` trend vs `:atom_limit` | dynamic `String.to_atom` on input; registry-style atom abuse |
| ETS | `:ets.all()`; `:ets.info(t, :memory)` (words) | unbounded inserts, missing TTL sweep, `:ordered_set` memory cost |
| process count | `:erlang.system_info(:process_count)` trend | leaked spawns, channel/session processes never reaped |
| mailbox growth | `:recon.proc_count(:message_queue_len, 10)` | consumer too slow / dead consumer, missing backpressure |

- Binary details: binaries ≤64 bytes are heap binaries; larger ones are refc binaries living off-heap with refcounts. A process holding a ref dies → refcount drops. Leaks happen when a *long-lived* process (cache, :persistent_term-like holder, giant ETS) keeps refs. ✅ Prefer copying small slices you need (`:binary.part`) into caches rather than retaining whole payloads.
- `:erlang.memory()` breakdown — read it top-down:

| Key | Meaning | When it matters |
|---|---|---|
| `:total` | whole-node | the trend line to alert on |
| `:processes` | heap+stack of all processes | mailbox/leak growth shows here |
| `:processes_used` | after GC | processes vs processes_used gap = GC-able garbage |
| `:binary` | refc binaries | upload/HTTP-body leaks |
| `:ets` | all tables | cache growth |
| `:atom` | atom table | grows only; never shrinks |
| `:code` | loaded modules | grows after hot upgrades; reset via code purge |

- Hibernation: gen_server `hibernate_after` start option forces GC+stack-shrink after idle; per-process `Process.flag(:fullsweep_after, n)` tuning via `:erlang.process_flag` is per-process, and spawn `:fullsweep_after` opts apply at spawn time. For a bloated-but-alive process: `:erlang.garbage_collect(pid)`.
- ⚠️ Summing `process_info(pid, :memory)` over `Process.list()` double-counts shared refc binaries — VM total memory (`:erlang.memory()`) is the truth for sizing, per-process for ranking.

## 15. CPU playbook

- Reductions are the work unit: sample `:recon.proc_count(:reductions, 20)` twice N seconds apart and diff — top deltas are your CPU consumers. `:etop` does this live (interval-based).
- Busy loops show up as one process with runaway reductions. Common sources: polling loops that should be `receive`-driven, O(n²) per-message work, retry storms.
- **NIFs spinning on normal schedulers**: one dirty-busy NIF pins a scheduler; with e.g. 8 schedulers you lose ~12% capacity per pinned scheduler and latency variance explodes. Detect: `:msacc` shows scheduler time dominated by "util/other" rather than sleeps; `:erlang.statistics(:scheduler_wall_time)` trends. Fix belongs in the NIF (dirty schedulers / chunked work), not in Elixir.
- GC pressure mimics CPU burn: many short-lived big terms → high minor GC counts; `:msacc` "gc" slice, plus per-process `:garbage_collection` info.
- Scheduler utilization: `:erlang.statistics(:scheduler_utilization)` (OTP 25+) or the older `:scheduler_wall_time` — compare against core count; balanced-but-maxed = real load, one pinned = NIF/lock-step problem.
- ✅ Prefer reductions-diff over wall-clock profiling for "which process" questions, and prefer real profilers (`:eprof`, `:fprof`, `:cprof`) for "which function" questions once the process is identified.

## 16. Hang playbook

- **Sync-call deadlock**: A `call`s B while B `call`s A (directly or transitively) → both wait forever, mailboxes idle, CPU idle. Detect: `process_info(pid, :current_stacktrace)` shows `gen_server receive`/`:gen.call` waits; walk the chain with `:sys.get_state`. ⚠️ Even a single self-`call` (`handle_call` that calls itself via API wrapper) deadlocks on one process.
- **Missing reply clause**: `handle_call` fell through (FunctionClauseError would crash — but `handle_continue`-style gaps or `handle_info` swallowing means caller just times out). Match caller timeout vs server log absence.
- **busy_dist_port**: distribution port saturated (large data over node links). Set `:erlang.system_monitor(self(), [{:busy_dist_port, true}, {:busy_port, true}, {:long_gc, 500}, {:long_schedule, 500}])` early in an investigation — messages arrive in your inbox as it happens.
- **IO saturation**: everything logging through one group leader (`:user`) — watch its `:message_queue_len`. ✅ Prefer async logger handlers and dropping hot-path debug logs.
- **External waits that look like hangs**: DB pool exhaustion (§12), HTTP client pool empty, DNS stalls. The stacktrace of a "stuck" process often ends in a queue-wait — read it before assuming BEAM-internal deadlock.
- **Net splits**: after a partition, `:global`-registered names conflict-resolve (a node's name can be killed), distributed `call`s exit `:noconnection`, and pending ops stall until net-tick detects the split (default detection window ~tens of seconds — verify your `net_ticktime`). Symptoms: random `:noconnection`/`:noproc` bursts plus duplicate-name conflicts in logs. `:erlang.nodes()` vs expected topology is the first check.

## 17. Root-cause quick table

| Symptom | Likely cause | First check |
|---|---|---|
| Periodic mass restarts | restart intensity exceeded (§2) | first crash entry ABOVE the SUPERVISOR REPORT |
| `connection not available ... dropped from queue` | Ecto pool exhaustion (§12) | repo telemetry `queue_time`; transaction-around-HTTP |
| Latency spikes under load | pool too small or DB slow | `queue_time` vs `query_time` split |
| Memory climbs steadily | refc binaries / ETS / mailboxes (§14) | `:recon.bin_leak(10)`, `:ets.all()`, `mq_len top 10` |
| One core pegged, others idle | NIF pinned scheduler / one hot process (§15) | `:msacc`, reductions diff |
| Requests hang, zero errors | call-chain deadlock / external pool (§16) | `current_stacktrace` of a stuck process |
| Atoms climb slowly | `String.to_atom` on dynamic input | `:atom_count` trend + grep call sites |
| Node died with crash dump | heap exhaustion (§10) | `head -1 erl_crash_dump`; largest `=proc` entries |
| `{:timeout, {GenServer, :call, ...}}` | server overloaded or stuck | target's `:message_queue_len`, status, stacktrace |
| `noproc` on a name that "should exist" | start-order / crash-before-registration | supervisor report for that child (§2) |
| `undef` only in prod | dep missing from release / config-driven module | release lib contents vs Mix deps |
| Client sees timeout, server sees nothing | request never reached server (cast drop, pool queue) | both sides' telemetry timelines |
| Random `:noconnection` / `:noproc` bursts | net split or node restart (§16) | `:erlang.nodes()` vs expected; global conflict logs |
| Process count grows with users, never shrinks | channel/session leak (§13) | process-count vs connection-churn correlation |
| Latency variance explodes node-wide | pinned scheduler (NIF) or GC pauses | `:msacc`; `long_schedule`/`long_gc` monitors |
| Debug output "missing" data | inspect truncation, not absence | raise `Inspect.Opts` limit temporarily (§5) |
| Crashes only under concurrency | race: monitor DOWN, demonitor-without-flush, call-to-dying-proc | audit monitor/demonitor pairs (bugs-and-oddities §37) |
| Works in dev, stale config in prod | compile-time baked config (module attrs, compile_env) | grep `@... Application.compile_env`, `System.get_env` in config.exs |
| Silent error swallowing suspected | `with` without `else`, rescue-all, cast-on-critical-path | grep `with` blocks lacking `else`; audit `rescue` clauses |
| Exactly-5s failures | `GenServer.call` default timeout hit (§3) | find the `call` and its server's mailbox/state |
| `ArgumentError` from ETS ops mid-request | table died with its owner (§13/anti-patterns) | who owns the table; is it supervised |
| Memory OK at idle, spikes under load | per-request garbage / unbounded query results (§12/§14) | `Repo.stream` vs `Repo.all`; decode_time telemetry |
| Node memory high but per-process sum low | shared refc binaries or many small processes (§14) | `:recon.bin_leak(10)`; process-count trend |

✅ Close every incident with the one-line lesson added to this file or the project's own runbook — because the second occurrence of the same bug should never require the same hunt.
