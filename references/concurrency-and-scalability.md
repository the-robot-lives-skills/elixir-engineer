# Concurrency & Scalability

> Reference for the BEAM execution model, process design, backpressure (GenStage/Broadway/Flow), pooling, hot-spot partitioning, distribution, mailbox health, and VM tuning in containers (as of 2026-09).
> Read when: designing or scaling concurrent Elixir systems, a process/ETS/pool is a bottleneck, wiring GenStage/Broadway pipelines, clustering nodes, tuning VM flags under Docker/k8s, or investigating mailbox buildup/latency.

## BEAM execution model

| Concept | Fact | Consequence |
|---|---|---|
| Schedulers | one scheduler thread per logical core by default (`+S Schedulers:Online`) | CPU-bound work scales across cores; processes migrate between schedulers |
| Preemption | **reduction-counted**: each process runs ~4000 reductions then yields | one runaway process cannot starve others (unlike thread-based VMs); BIFs/NIFs that skip reductions DO starve |
| Dirty schedulers | dirty CPU + dirty IO schedulers run NIFs/BIFs that can't yield (default dirty IO = 10; verify defaults per OTP) | ✅ blocking NIFs must be marked dirty or they freeze a normal scheduler |
| `busy_dist_port` | processes writing to a busy distribution port are scheduled on dirty IO schedulers | remote-slow ≠ node-dead; rest of system keeps running |
| Process cost | ~2-3 KB minimum per process (default heap few hundred words) | thousands of processes are normal; memory pressure comes from *data*, not process count |
| GC | per-process, generational, stop-the-world **per process only** | no global GC pause; huge heaps = longer per-process pauses — size heaps or hibernate idle processes |

- ✅ Trust the scheduler for concurrency; ⚠️ distrust any code that doesn't yield: NIFs, huge BIF loops (`:lists` on giant lists is reduc-able, fine), `:binary` module on giant binaries is mostly reduc-able, port/driver bugs are not.

## Process design principles

- ✅ **Process per request / connection / message / session / tenant**: one process = one unit of failure, backpressure, and cleanup. Crash isolation is free; scaling is "more processes".
- ✅ Prefer *many small stateless-ish processes* over *few stateful hubs* — a hub's mailbox is a serialization point; a per-entity process has none.
- ❌ Don't share mutable state across processes except through the primitives designed for it (ETS, persistent_term, atomics — see ets-and-persistent-term). There is no mutex; the "lock" is a process, and that process is your bottleneck.
- When a process is *worth* having: state with invariants, serialization of side effects, lifecycle/ownership, or crash isolation. When it isn't: pure computation (just run it in the caller), or a read-only lookup (ETS/persistent_term).
- ✅ Group processes under a supervisor per concern; runtime-created ones via DynamicSupervisor (see otp-behaviours).
- ⚠️ Process-per-thing with unbounded keys (per-user, per-download) needs: a registry for lookup, a temporary restart policy, and eviction — otherwise you've built a leak.

## Backpressure

### GenStage — demand-driven pipelines

```elixir
defmodule MyProducer do
  use GenStage
  def handle_demand(incoming, buffer) when incoming > 0 do
    events = take_from_source(incoming)          # take AT MOST what was demanded
    {:noreply, events, buffer}
  end
end

defmodule MyConsumer do
  use GenStage
  def init(:ok), do: {:consumer, :ok, subscribe_to: [{MyProducer, max_demand: 100, min_demand: 25}]}
  def handle_events(events, _from, state), do: {:noreply, state}   # batches up to max_demand
end
```

- Demand flows **upstream**: consumers ask for N, producers may only emit N — the queue lives in bounded `max_demand`, not an unbounded mailbox. ✅ Default to GenStage whenever a producer can outrun a consumer.
- `:producer_consumer` stages transform/batch mid-pipeline; `demand: :accumulate | :forward` controls buffering during startup.
- Producers buffer internally when demand is 0 (`buffer_size`, `buffer_keep` opts) — ⚠️ set these deliberately; default buffer is finite but your choice of drop vs keep matters.
- Dispatchers: `:demand` (default, round-robin-ish to consumers), `GenStage.BroadcastDispatcher` (each consumer gets everything), `GenStage.PartitionDispatcher` (hash by key — hot-spot fix inside the pipeline).

### Broadway — opinionated data pipelines

```elixir
Broadway.start_link(__MODULE__,
  name: MyPipeline,
  producers: [
    default: [module: {MyProducer, []}, stages: 1,
              rate_limiting: [allowed_messages: 5_000, interval: 1_000]]   # built-in rate limiting
  ],
  processors: [default: [stages: System.schedulers_online() * 2, max_demand: 100]],
  batchers: [default: [batch_size: 100, batch_timeout: 200, stages: 4]]
)

def handle_message(_processor, message, ctx) do        # per-message: validate, transform, route
  message |> Broadway.Message.put_data(transform(message))
end
def handle_batch(_batcher, messages, _batch_info, ctx) do   # per-batch: bulk DB writes, API calls
  messages
end
```

- ✅ Prefer Broadway over hand-rolled GenStage for queue/sink ingestion (SQS, Kafka via broadway_kafka, RabbitMQ) — because batching, rate limiting, graceful draining, restart accounting, and telemetry are built in.
- Batching exists for *bulk* efficiency (one INSERT of 100 rows, not 100 INSERTs) — size to your sink, not "bigger is faster".
- Retries: do them in `handle_message`/`handle_batch` with backoff, or mark `Broadway.Message.failed/2` and handle in a batcher/failure pipeline; ⚠️ unbounded retries in a processor stall its demand slot — bound attempts.
- Rate limiting lives on the **producer** (`rate_limiting`); per-tenant fairness = partition producers or dispatch by key.

### Flow — batch data parallelism

- `Flow.from_enumerable/2` → `Flow.partition/2` (stages, key) → `Flow.reduce/3` → `Flow.run/1`: one-shot parallel batch compute over big in-memory/enumerable data (file/DB dumps), windowed aggregations.
- ✅ Flow for finite batch jobs; ✅ Broadway/GenStage for continuous streams; ❌ Flow as a long-running server pipeline — it's a computation, not a topology.

## Pooling patterns

| Pattern | How | Notes |
|---|---|---|
| **poolboy** | `:poolboy.checkout(pool)`, worker module, `size`/`max_overflow` | ⚠️ effectively unmaintained (as of 2026-09, verify) — fine for small internal pools; ⚠️ `fullsweep_after`/leaked checkouts hide bugs; always `checkin` in an `after` |
| **NimblePool** | checkout_with/handover-style callback pool | maintained alternative; ✅ prefer for custom protocols (verify current status) |
| **DBConnection built-in pool** | `pool_size` on Repo config | DBs don't need poolboy — Ecto's pool is DBConnection's own |
| **Finch (HTTP)** | pools per host: `pools: %{default: [size: conn_count_per_pool, count: pools_per_host]}` | ✅ default HTTP client for new code (Req builds on it); size = connections, count = pool replicas for host hot spots |
| **DynamicSupervisor + Registry** | per-key workers: `start_child` into partitioned DynamicSupervisor, address via `{:via, Registry, {Reg, key}}` | ✅ the "pool" for per-entity processes (sessions, downloads); partition both (below) |
| **GenServer as semaphore** | checked-out tokens in ETS + `insert_new` | quick locks; sweep stale holders |

- ⚠️ Every pool has two failure modes: exhaustion (all checked out → callers queue/timeout — this *is* your backpressure, set pool size = downstream capacity, not CPU count) and leak (no `after checkin`). Monitor checkout wait time, not just pool size.
- ⚠️ Pool of connections to one slow downstream = global latency floor. Add per-call timeouts (Finch `receive_timeout`) and a circuit breaker (below) so the pool drains.

## Hot-spot elimination

- A single named GenServer, a single ETS key, a single `:global` name, a single queue — any of these serializes all traffic. Find them by asking "what does every request touch?"

| Technique | How |
|---|---|
| **PartitionSupervisor** | `child_spec: DynamicSupervisor, name: Parts` then `{:via, PartitionSupervisor, {Parts, key}}` — starts one supervisor per partition (default = schedulers), routes by `:erlang.phash2(key)` |
| **Sharded ETS** | N tables (`ets_a`..`ets_n`), `shard = :erlang.phash2(key, n)`; or `{write_concurrency, {true, :auto}}` (OTP 26+, verify) which shards internally |
| **Sharded Registry** | `Registry.start_link(keys: :unique, partitions: System.schedulers_online())` — registry ops no longer contend on one lock set |
| **GenStage.PartitionDispatcher** | key-based partitioning inside pipelines |
| **`PartitionSupervisor`-behind-Registry** | unique names per key: no shared mailbox at all |

```elixir
# Route to one of N processes deterministically:
idx = :erlang.phash2(user_id, 16)
GenServer.call(:"myapp_worker_#{idx}", msg)   # workers started via PartitionSupervisor or plain supervisor
```

- ✅ Partition by the natural key (user, tenant, stream id) — partition count = multiple of scheduler count for even load.
- ⚠️ `:global` for name resolution: every registration/lookup goes through a global lock process; under churn it's a cluster-wide hotspot, and during net splits it must run resolution algorithms (global name conflicts) that can block. ✅ Prefer Registry (local) + DB/coordination service for cross-node naming. If you must use `:global`, `:global.set_mode(:wait_for_global)`? — verify current sync/conflict options; treat `:global` as "smallest possible surface".

## Distribution

| Topic | Fact |
|---|---|
| Connecting | `Node.connect(:"a@host")`; same-name rule: full node name = `name@host`, alive checks on connect |
| Cookies | shared secret per node (`:erlang.set_cookie(node(), :cookie)` / `.erlang.cookie`); different cookies = rejected — ⚠️ cookie is auth-flavored but **not security** (weak, effectively plaintext on the wire) — only run clusters on trusted networks |
| EPMD | Erlang Port Mapper Daemon, TCP **4369**; nodes register a (dynamic) port with it — must open 4369 + the dist port range (`-kernel inet_dist_listen_min/max`) in firewalls |
| Hidden nodes | `start_distribution(..., hidden: true)` — invisible in `Node.list/0`'s fully-meshed graph (✅ for ops tooling/recon to avoid accidental full mesh) |
| Topology | default is **full mesh** — every node connects to every other; message to a pid goes direct, but global/pg are coordination-heavy |
| libcluster | strategies: `Cluster.Strategy.Gossip` (UDP multicast), `Kubernetes.DNS`, `Kubernetes.API`, `DNSPoll`, `Epmd`, `LocalEPmd` — ✅ prefer libcluster over hand-rolled connect loops in k8s |
| dns_cluster | tiny Fly.io/Phoenix-friendly clustering lib (DNS-based; default in new Phoenix apps on Fly) — ✅ fine for simple DNS-provider clusters (verify provider support) |

- ⚠️ **Split-brain**: after a net split each side keeps running, state diverges, and merges can't reconcile ETS/persistent_term/process state. ✅ Keep authoritative state in the database (with its own consensus/locks); treat node memory as **cache + coordination**, never as source of truth. Detect partitions (heartbeat/`:net_kernel` monitors, libcluster + quorum checks) before serving writes from cache-only state.
- ✅ Message passing between nodes copies data (no refc-binary sharing across nodes — actually refc binaries ARE shipped by reference over dist when possible; large binaries have dist-level sharing; small terms copy — verify exact semantics if it matters for your payloads) — keep payloads small; stream via chunks.
- ⚠️ Cross-node `GenServer.call` = network hop + remote serialization + remote queueing: latencies compose. Prefer local work + DB sync, or partitioned ownership (one node owns a shard).

## Message-passing costs

| Data | Send cost |
|---|---|
| Small terms (< ~64 bytes, immediates, small tuples) | copy into receiver heap — cheap, O(size) |
| Large binaries (≥ 64 bytes, refc binaries) | **shared by reference** — passing a 100 MB binary is pointer-cheap on-node ✅ |
| Large non-binary terms (big maps/lists/tuples) | deep copy — ⚠️ this is the expensive case |
| Across nodes | serialization (external term format) + network; refc binaries may be ref-shipped on dist too (verify per OTP version) |

- ✅ Encode big data as binaries (binaries share; maps/lists don't) or keep it in ETS/persistent_term and pass keys.
- ⚠️ Copying is also where "one big state" hurts: each `call` reply copies to caller. Big replies → chunk them or hand back keys/refs.
- ✅ `:erlang.process_info(pid, :memory)` and `recon:proc_count/2` find the processes actually holding the big terms.

## Mailbox health

```elixir
:erlang.process_info(pid, :message_queue_len)          # backlog for one process
:erlang.process_info(pid, :messages)                   # ⚠️ dumps the whole queue — huge result, debugging only
:erlang.statistics(:run_queue)                         # total runnable processes across schedulers (per-scheduler: :scheduler)
:msacc.start(1000); :msacc.print()                     # microstate accounting: scheduler time in checks/emulator/GC/...
```

- ✅ Monitor `message_queue_len` per critical process + alert on sustained growth (telemetry on GenServer start/stop + a periodic sweeper, or recon in prod).
- Mailbox buildup — causes and cures:

| Cause | Symptom | Cure |
|---|---|---|
| producer outpaces consumer | steady queue growth on consumer | GenStage/Broadway demand; or `call` (blocking = natural backpressure) |
| long `handle_call` per message | high latency, queue only when hot | shard the server, move work out of callbacks |
| self-spam: `send_after` loops, event fan-in | queue grows while process is busy elsewhere | coalesce/dedupe (drop if an identical event is pending — track pending refs in state) |
| broadcast to dead/slow subscribers | one slow subscriber slows dispatch loop | Registry.dispatch-style isolated sends; per-subscriber mailboxes + drop policies |
| casts used for writes | silent overload | switch to call, or add explicit queue + shedding |

- ⚠️ BEAM never drops messages from a mailbox for you — overload shows up as latency and memory, then OOM/kill. Design the drop/shed point yourself.

## Timeouts, degradation, circuit breakers

- ✅ Every cross-process/cross-service call gets an explicit timeout; ✅ treat `:timeout` as a *design state* (retry idempotent ops, fall back to cache/default, shed the request), not an error.
- Deadline propagation: pass a monotonic deadline (or `:"$call_timeout"`-style) with requests and compute remaining time at each hop — verify your library conventions (e.g. Finch `receive_timeout`, Broadway per-message deadlines are not built-in).
- Shed early: when queue/depth/saturation exceeds a threshold, reject cheaply (429-style) instead of degrading everyone's latency.

```elixir
# fuse (verify library status as of 2026-09; alternatives: hand-rolled in a GenServer)
:fuse.install(:my_downstream, {:standard, 10, 10_000}, {:reset, 60_000, 5_000})
case :fuse.ask(:my_downstream, :sync) do
  :closed -> call_downstream()                 # healthy
  :open    -> fallback()                        # tripped — fail fast
  :melt    -> try call_downstream() rescue e -> :fuse.melt(:my_downstream); raise e end
end
```

- ✅ Pair breakers with: bounded retries **with jitter** (fixed retries synchronize thundering herds), per-pool connection limits, and a health-check-based recovery (half-open probes).
- ✅ Circuit-break *dependencies*, not internal process calls — internal failures belong to supervision (let it crash), external failures belong to breakers.

## BEAM VM flags — tuning basics

| Flag | Meaning | Usually needed? |
|---|---|---|
| `+P` | max processes (default 262144) | rarely — raise for millions of tiny processes |
| `+Q` | max ports/sockets (default 65536) | raise for very high connection counts |
| `+S Schedulers:Online` | scheduler threads : online schedulers | ✅ YES in containers (below) |
| `+sbwt` / `+sbwtdcpu` / `+sbwtdio` | scheduler busy-wait thresholds (latency vs idle CPU burn) | niche; ⚠️ defaults changed across OTP versions — measure with `msacc` before touching; busy-wait burns CPU in containers with CPU billing |
| `+hmax` | max heap size per process | guard against runaway single-process memory |
| `+hmqd off_heap` | off-heap message queues per-process default | for huge message volumes / very many processes — niche, measure |
| `+MBas aobf`/`+MBcs` etc. | allocator tuning | ❌ don't touch without recon_alloc evidence |
| `+K`/kernel-poll | legacy (always effectively on for modern OTP) | ignore |
| `+sbt`/`+subt` | scheduler **binding** to cores | ✅ sometimes on bare metal (bind avoids migration/cache misses); ❌ usually wrong/ignored in containers — leave unset unless profiling proves otherwise |

- ✅ Default rule: set nothing except container-awareness (`+S`/`+SDio` where relevant) until telemetry shows a scheduler/GC problem; then change one flag at a time with `msacc`/`recon_alloc` before/after.

## Containers / k8s

- ⚠️ The VM sizes schedulers from **host** CPUs; a cgroup CPU limit (e.g. `limits.cpu: 500m` on a 64-core node) is not reliably reflected (verify per OTP/container-runtime — do not assume auto-detection). Result: 64 schedulers sharing half a core → catastrophic throttling (CFS) and latency.
- ✅ Set scheduler count explicitly to the CPU *limit* (round up): `ERL_FLAGS="+S 1:1"` for a 500m-1 core pod; for `limits.cpu: 4` use `+S 4:4`. Same thinking for dirty IO schedulers if NIF-heavy.
- CPU requests vs limits: prefer **requests == limits** for BEAM nodes — throttling (stolen time) is far worse for tail latency than underutilization.
- Memory: `limits.memory` must cover VM RSS: heaps + binary heap + allocator caches + code + distribution buffers. ⚠️ Don't use `%`-based JVM-style heap flags (none exist); watch `:erlang.memory(:total)` vs limit, alert ~70-80%.
- Health checks: ⚠️ a crashed BEAM node kills the pod, but a *deadlocked* one doesn't — add a liveness check that pokes real work (e.g. `GenServer.call` to a canary process with timeout) rather than only TCP port checks.
- Graceful shutdown: SIGTERM → app drains (Broadway draining, connection `:drain` on listeners) within `terminationGracePeriodSeconds`; ensure `shutdown:` values in your tree don't exceed the pod grace period (see otp-behaviours).

### GenStage producer buffering and demand modes

```elixir
use GenStage
def init(:ok) do
  {:producer, :no_state,
   dispatcher: {GenStage.PartitionDispatcher, partitions: 16},
   buffer_size: 10_000,            # hold at most this many while consumers catch up
   buffer_keep: :last}             # drop oldest (:first) or newest (:last) on overflow
end

# Mid-pipeline stage: consume upstream, produce downstream
def init(:ok), do: {:producer_consumer, :no_state, subscribe_to: [MyProducer]}
# Demand throttling during startup/teardown:
def handle_subscribe(:consumer, _opts, from, state), do: {:manual, state}   # or automatic + demand: :accumulate
```

- ⚠️ `buffer_keep: :first` (default) preserves order but the oldest work can starve behind a long backlog — for queues where recency wins, `:last`; for correctness-critical queues, size the buffer for your worst consumer stall and alert at 80%.
- ✅ Partitioning dispatcher + keyed events keeps per-key ordering while parallelizing across consumers — the standard "ordered per user, concurrent overall" pattern.

### Broadway failure handling

```elixir
def handle_message(_processor, message, _ctx) do
  case process(message.data) do
    {:ok, out}    -> Broadway.Message.put_data(message, out)
    {:error, e}   -> Broadway.Message.failed(message, "downstream: #{inspect(e)}")
  end
end

# dead-letter batcher — failed messages land here instead of blocking the main batcher
batchers: [
  default:     [batch_size: 100, batch_timeout: 200],
  dead_letter: [batch_size: 500, batch_timeout: 2_000]
]

def handle_batch(:dead_letter, messages, _info, _ctx) do
  for m <- messages, do: log_to_dlq(m)   # inspect the failure reason instead of hammering the sink
  messages
end
```

- ✅ Route failures to a `dead_letter` batcher or explicit retry queue — never `Broadway.stop_message`-and-hope; a poison message retried inline stalls its processor's demand slot.
- Telemetry: broadway emits per-pipeline events (processor stop durations, batcher sizes) — ✅ wire to your metrics from day one; a Broadway pipeline without telemetry is unobservable at exactly the moment it matters.

### Finch pool configuration

```elixir
Finch.start_link(
  name: MyApp.Finch,
  pools: %{
    "slow-partner-api.example" => [size: 10, count: 4, conn_opts: [protocols: [:http1]]],
    :default => [size: 50, count: 8]
  }
)

:post |> Finch.build(url, headers, body) |> Finch.request(MyApp.Finch, receive_timeout: 5_000, retry: :safe_transient)
```

- `size` = connections per pool, `count` = number of pools per host (client-side sharding for a single hot host).
- ✅ Set `receive_timeout` per request — the built-in default is version-dependent (verify on your Finch version) and easy to over-rely on; per-host pools isolate one slow partner from the rest.
- ⚠️ HTTP/2 multiplexing changes the "pool size = concurrency" math (one conn, many streams) — verify protocol choice per host before assuming size limits throughput.

### Cluster formation (libcluster topologies)

```elixir
config :libcluster,
  topologies: [
    k8s_dns: [strategy: Cluster.Strategy.Kubernetes.DNS,
              config: [service: "myapp-headless", application_name: "myapp", polling_interval: 5_000]]
  ]
```

- k8s: headless service + `Kubernetes.DNS` (or `Kubernetes.API` with RBAC for endpoints); multi-region: `DNSPoll` per region. ⚠️ full mesh across regions = chatty; consider regional clusters + a coordination service between them.
- ✅ Let libcluster own connect loops — hand-rolled `Node.connect` polling misses nodes on transient DNS/race conditions and has no reconnect bookkeeping.
- Boot order note: distribution starts before your supervision tree (`extra_applications`/VM args) — clustering topology failures should log loudly, not crash boot (libcluster's default: retry).

### Memory reality check

| Thing | Rough cost | Implication |
|---|---|---|
| Empty process | ~2-3 KB | a million processes ≈ GBs *before* any data |
| Small state struct | + hundreds of bytes | fine |
| 1 MB map in one process state | 1 MB *and* it's copied on every `call` reply containing it | chunk/reply-by-key instead |
| 1 MB binary in state | ~shared, not copied on send (on-node) | ✅ prefer binaries for big payloads |
| 100k-entry ETS set | data size + ~50-100 B/entry overhead | measure `:ets.info(tab).memory` (words) |

- ✅ Memory triage order: `recon:proc_count/2` (which processes × count), `:ets.info` per table, `:erlang.memory(:binary)` (leaked refc binaries held by live pids), `recon_alloc:allocation/1` for allocator-level bloat.

### Worked: partitioned write-hot counter set

```elixir
# 16 sharded ETS tables instead of one — writes no longer contend on one lock structure
tables = for i <- 0..15, do: :"myapp_counters_#{i}"
:ets.new(t, [:named_table, :public, write_concurrency: true] ||| ...) for t <- tables

def incr(key), do: :ets.update_counter(table(key), key, {2, 1}, {key, 0})
defp table(key), do: Enum.at(tables(), :erlang.phash2(key, 16))
```

- First try `write_concurrency: true` on a single table — sharding adds operational surface (N sweeps, N `:ets.info` calls). Shard only when single-table monitoring shows contention (measured, not assumed).
- ✅ Same shape works for Registry (`partitions:`) and DynamicSupervisor (`PartitionSupervisor`) — the principle "hash the hot key across replicas" transfers.

## Benchmark & profiling methodology

- **Benchee** for micro/meso benchmarks: warm up, multiple run times, report percentiles not just mean; ⚠️ benchmark in a release-like environment (dev shell JIT-free-ish flags, other load) — dev-mode Elixir (no compiled beams for deps? actually dev = compiled but slower config) skews results; `MIX_ENV=prod` + rel for meaningful numbers.
- ⚠️ BEAM benchmarks: watch for literal/GC effects (first runs allocate literals), per-run heap growth, and scheduler spin-up — use `:erlang.garbage_collect(self())` between variants when measuring allocation, and never compare across different `+S` settings.
- In prod: **recon** (`recon:proc_count(memory|reductions, 10)`, `recon_alloc:allocation/1`, `recon_trace`), **telemetry** for app-level events, `msacc` for scheduler time breakdown, `:erlang.statistics/1` for context switches/run queues. ✅ Prefer sampling/counts over full traces in prod — `recon_trace` with limits, not unbounded dbg.
- Latency targets: measure tail (p95/p99) per stage; a "fast median with 2s p99" usually = a shared bottleneck's queue — find it with mailbox monitoring, not more load tests.
