# ETS & persistent_term

> Reference for Erlang Term Storage (ETS) tables, the sibling primitives `:counters`/`:atomics`, and `:persistent_term` — when to use each, how to avoid their costs (as of 2026-09).
> Read when: storing shared/looked-up state, replacing hot `Application.get_env` reads, caching with TTL, counters/rate limiters, choosing between ETS / persistent_term / process dictionary / app env, or an ETS table vanished/owner crashed.

## ETS fundamentals

- In-memory key→term tables owned by a process; concurrent reads/writes from any process per access rights; contents are copies of caller terms (except large binaries, shared as refc binaries).
- ⚠️ **Owner dies ⇒ table dies** (all contents gone). The owner is the process that called `:ets.new/2`. Always: supervise the owner, or use `:heir`, or treat the table as disposable/rebuildable.

```elixir
table = :ets.new(MyApp.Cache, [:set, :named_table, :public, read_concurrency: true])
:ets.insert(table, {key, value, expiry})
:ets.lookup(table, key)                    # [{key, v, e}] or []
```

### Table types

| Type | Keys | Lookup | Order / traversal | Typical use |
|---|---|---|---|---|
| `:set` (default) | unique, unordered | O(1) hash | `first/next` arbitrary | ✅ default cache/state table |
| `:ordered_set` | unique, ordered by term order | O(log n) | `first/next/last/prev` in sort order; range selects | sorted views, time-series windows, prefix scans |
| `:bag` | many objects per key, **no exact duplicate objects** | O(m) per key | — | inverted indexes (key → list of rows) |
| `:duplicate_bag` | many objects per key, exact duplicates kept | O(m) per key | — | append-only collections per key |

- `:ets.insert/2` on `:set`/`:ordered_set` **replaces** the object for an existing key; on bags it appends. Use `:ets.insert_new/2` when existence must be tested atomically.
- `:ets.lookup_element(tab, key, pos)` — grab one field; returns `:badarg`-exit (not `[]`) if missing — wrap or prefer `lookup`.
- `:ets.member/2`, `:ets.delete(tab, key)`, `:ets.take(tab, key)` (read + delete atomically — handy for claim-then-process queues).

### Options that matter

| Option | Effect | Guidance |
|---|---|---|
| `:named_table` | address by atom name | ✅ prefer names over table ids across processes (id invalid after owner death; `:ets.whereis(name)` finds the live one, OTP 23+) |
| `:public` / `:protected` (default) / `:private` | anyone rw / anyone read+owner write / owner only | ✅ `:protected` by default — public only when non-owner writes are deliberate |
| `read_concurrency: true` | read-optimized locks/cache lines | read-heavy tables; per-reader costs slightly higher when idle |
| `write_concurrency: true` | concurrent writers on disjoint keys | write-heavy tables; ✅ combine both for read+write hot tables |
| `write_concurrency: {true, :auto}` | auto-tuned shard count | since OTP 26 (verify on older OTP) |
| `compressed: true` | compresses non-key elements | memory-bound tables; CPU cost on every access ⚠️ |
| `keypos: n` | which element is the key | ⚠️ default 1 breaks record layouts starting with an atom tag (`{User, id, name}`) — set `keypos: 2` for records |
| `heir: pid` / `heir: :none` | transfer ownership on owner death | `:ets.give_away/3` for explicit handover; heir gets `{:ETS-TRANSFER, tab, from_pid, data}` |
| `decentralized_counters: true` | spreads ref-count contention | OTP 24+; niche — verify before use |

### Access patterns and their true costs

| Operation | `:set` | `:ordered_set` | Note |
|---|---|---|---|
| `lookup/2` (exact key) | O(1) | O(log n) | ✅ the only "free" read |
| `match_object/2`, `select/2` with unbound key | **O(n) full scan** | O(n) full scan | ⚠️ each match spec compiles/loads per call; on big tables this is a stop-the-world-ish latency spike for that caller |
| `select/2` on `:ordered_set` with key-range guards | — | only scans the range | ✅ bound scans with `{:"$1", ...}` guards on key or `select(tab, [{{:"$1", :_}, [{:is_integer, :"$1"}], ...}])` patterns |
| `tab2list/1` | O(n) + full copy | same | ⚠️ never on hot paths or big tables |
| `update_counter/3` | O(1) atomic | O(log n) atomic | set/ordered_set only; value element must be an integer |

### Match specs

```elixir
# Compile a match spec from a fun — always fun2ms at compile/macro level, not string parsing:
ms = :ets.fun2ms(fn {key, val, expiry} when expiry > :erlang.system_time(:millisecond) -> {key, val} end)
:ets.select(MyApp.Cache, ms)

# Paginated scan: limit + continuation — keeps latency bounded
{objects, cont} = :ets.select(tab, ms, 100)
objects2 = (match?({[|], _}, :ets.select(cont)) && elem(:ets.select(cont), 0)) || []   # :ets.select/1 continues
:ets.select_reverse(cont)   # ordered_set: continue in reverse

# Atomic bulk delete with a spec:
count = :ets.select_delete(MyApp.Cache, [{{:"$1", :_, :"$2"}, [{:<, :"$2", cutoff}], [true]}])
```

- Prefer `:ets.fun2ms/1` over hand-written specs — because the compiler checks it.
- ⚠️ Match specs on `:set` scan the **whole table**; wrap full scans behind a sweeper process (off the request path) or use `:ordered_set` ranges.
- `{:"$1", :_}` placeholders: `:"$n"` capture vars, `:"$_"` whole object, `:"$$"` list of captured vars; guards = Erlang guard BIFs only (no arbitrary code).

### Traversal safety: safe_fixtable

```elixir
:ets.safe_fixtable(MyApp.Cache, true)      # pins table against compaction during traversal
try do
  scan(MyApp.Cache)                        # first/next or select continuation loop
after
  :ets.safe_fixtable(MyApp.Cache, false)   # MUST release — fixed tables can't be GC'd/reclaimed
end
```

- Without it, concurrent `delete` during a scan can make `next/2` skip or revisit objects. `select/1,2,3` continuations already fix the table internally; manual `first/next` loops don't.
- ⚠️ Forgotten release = table memory pinned forever — always `after`-release, and monitor sweeper crashes.

### update_counter and insert_new-as-mutex

```elixir
# Atomic integer ops — no GenServer needed:
:ets.update_counter(MyApp.Counters, key, 1)                          # increments element at keypos+1... the counter element
:ets.update_counter(MyApp.Counters, key, {2, 1}, {key, 0})           # {pos, incr} + default object if missing
:ets.update_counter(MyApp.Counters, key, [{pos, incr, threshold, set_value}])  # wrap-around/threshold form (verify exact op list per OTP docs)

# Mutex / single-flight via atomic test-and-set:
true = :ets.insert_new(MyApp.Locks, {key, self()})
# ... do exclusive work, then :ets.delete(MyApp.Locks, key)
```

- ✅ `update_counter` over a GenServer counter — because it's atomic, wait-free, and horizontally scalable with `write_concurrency`.
- ⚠️ `insert_new` mutexes have no ownership check — pair with `:ets.delete` in an `after`, and store the owner for debugging; the lock table outlives crashed lockers unless you sweep (store `self()` + timestamp and reap stale entries in the sweeper).

## ETS patterns

### Cache with TTL

```elixir
def put(key, val, ttl_ms) do
  :ets.insert(MyApp.Cache, {key, val, :erlang.monotonic_time(:millisecond) + ttl_ms})
end

def get(key) do
  case :ets.lookup(MyApp.Cache, key) do
    [{^key, val, expiry}] when expiry > :erlang.monotonic_time(:millisecond) -> {:ok, val}
    [{^key, _val, _expired}] -> :ets.delete(MyApp.Cache, key); :miss   # lazy eviction
    [] -> :miss
  end
end
```

- ✅ Use `monotonic_time` — wall clock jumps break TTLs.
- Add a periodic sweeper (`Process.send_after` in a supervised process + `select_delete` on `expiry < now`) so expired-but-unread entries don't accumulate.
- Single-flight on miss: `:ets.insert_new` lock key → fetch → `:ets.insert` → delete lock (prevents thundering herd on one key).

### Counter / rate-limit tables

```elixir
:ets.new(MyApp.Counters, [:named_table, :public, write_concurrency: true])
:ets.update_counter(MyApp.Counters, {bucket, key}, {2, 1}, {{bucket, key}, 0})
```

- Fixed windows are trivial; sliding windows = one entry per sub-bucket, sum on read.
- ⚠️ Unbounded key space (per-user counters) = memory leak without TTL sweep — pair counter tables with eviction.

### Central vs per-process tables

| Shape | When | Cost |
|---|---|---|
| One central named table (owner = supervised process) | shared cache, moderate size, uniform access | one table lock structure; contention = per-key under `write_concurrency` |
| Table per process/tenant (e.g. per-session ETS) | isolated lifetimes, big per-owner data | lifecycle management: ✅ owner holds it, death cleans up automatically |
| ETS as a "blackboard" mutated by many + read by many | counters, locks, dedupe | ✅ exactly what `write_concurrency` is for |

## :counters and :atomics (fixed-size primitives)

```elixir
ref = :counters.new(64, [:write_concurrency])      # array of 64 counters
:counters.add(ref, 3, 1); :counters.get(ref, 3); :counters.sub(ref, 3, 1)

ref = :atomics.new(64, signed: true)               # array of 64-bit ints
:atomics.add_get(ref, 5, 1)
:atomics.compare_exchange(ref, 5, 0, 1)            # CAS → :ok | {:error, actual}
```

- ✅ Prefer `:atomics`/`:counters` over an ETS counter table when keys are a **fixed small set** of integers — because they're lock-free and faster (no hashing, no per-op tuple alloc).
- ⚠️ Fixed size at creation (no growth), integer-only, 1-indexed by position. Keys must map to positions (`:erlang.phash2(term, size)` if you can tolerate collisions — usually you can for counters).
- ⚠️ `:atomics` are 64-bit signed integers; overflow wraps in place.

## persistent_term

### Semantics

```elixir
:persistent_term.put({MyApp, :routes}, route_table)     # global, survives process death
:persistent_term.get({MyApp, :routes})                  # O(1), no lock, no message
:persistent_term.get({MyApp, :routes}, %default{})      # with default
:persistent_term.get_keys()                             # all keys (also get_keys(value))
:persistent_term.erase({MyApp, :routes})
:persistent_term.info()                                 # %{count: n, memory: bytes, ...}
:persistent_term.info({MyApp, :routes})                 # per-key memory
```

- One shared global term per key, node-local (not distributed). Reads are a single cheap lookup — **no GC scanning** of the stored term (lives outside the process heap, like literals) and no synchronization on read.
- ⚠️ **Write cost is the point**: `put/erase` copies the new value in and then triggers a **global scan** — every process on the node is (asynchronously) scheduled to scan its heap for references to the old term. Cost scales with process count × heap sizes; the scan is amortized by the GC system but is a real, sometimes seconds-long, global tax on big/busy nodes.
- ⚠️ Old values aren't freed until all scans complete — rapid rewrites of big terms stack up memory.
- Rule: **write rarely (deploy/config-time, minutes+), read freely (per-message).**

### Use cases

| Use | Why persistent_term wins |
|---|---|
| hot-reloadable config read per-request | replaces `Application.get_env` (which takes a read lock + is slower) and per-read DB hits |
| lookup/match tables (routes, feature flags, permission maps) | O(1) read of a big immutable structure without copying it into every caller's heap |
| "pointer" to config referenced from GenServer callbacks (see otp-behaviours) | keeps GenServer state small |
| feature-flag snapshot swapped by a background poller | readers never block; swap is a single put |

### Update pattern: build new, swap once

```elixir
def reload! do
  new = MyApp.Config.build()          # pure function: compile the whole term OUTSIDE any reader's view
  old = :persistent_term.get({MyApp, :config}, nil)
  :persistent_term.put({MyApp, :config}, new)
  if old, do: :persistent_term.erase({MyApp, :config})   # or keep versioned keys and erase the previous version
  :ok
end
```

- ✅ One `put` per logical update, never per-field — each put is a full global scan; batching N changes into one swap is N× cheaper.
- ✅ Versioned keys (`{MyApp, :config, gen}`) let readers on old versions finish before `erase` — but every version holds memory until erased; erase promptly.
- ⚠️ Don't put per-user/per-request values in persistent_term — that's the frequent-write anti-pattern (global scan per user event).
- OTP 25+ supports `:persistent_term.put(Key, Val, Callbacks)` — funs triggered when the key is updated/deleted (useful to invalidate ETS caches atomically with the swap; verify exact callback signature on your OTP).

### Measuring scan cost

```elixir
:persistent_term.info()                                    # count + total memory
Benchee.run(%{ "read" => fn -> :persistent_term.get(k) end })    # reads: ~ns-µs, stable
# write cost: benchmark with Benchee under representative process counts —
# measure via :timer.tc around put on a node loaded with N busy processes
```

- ✅ Benchmark writes on a production-shaped node (thousands of processes with real heap sizes), not an empty IEx — the scan cost lives in the process population.
- Recon/`:erlang.system_info(:process_count)` gives the population your scans will pay for.

### When NOT to use persistent_term

- ❌ Any write on the request/message path (per-session, per-job) — use ETS (`write_concurrency`) or atomics.
- ❌ Mutable evolving state — it's a config/pointer store, not a database.
- ❌ Huge terms swapped often (each swap re-scans globally) — use ETS with `read_concurrency`.
- ✅ Right size: dozens of keys, each rewritten minutes-to-hours apart, read every message.

### ordered_set range scans

```elixir
# Time-window scan: only touches the range — O(log n + k), not O(n)
now = :erlang.system_time(:millisecond)
window_ms = 60_000
ms = :ets.fun2ms(fn {ts, _event} = o when ts >= now - window_ms and ts <= now -> o end)
events = :ets.select(MyApp.Events, ms)          # MyApp.Events is :ordered_set keyed by timestamp
```

- ✅ Key ordered_set tables by the dimension you range over (timestamp, score) — guards on the key position make `select` a bounded scan.
- ⚠️ Same select with an unbound key on a `:set` table = full scan every call; that distinction is the whole reason to pick `:ordered_set` for series data.

### Table owned by a supervised GenServer (the standard shape)

```elixir
defmodule MyApp.Cache do
  use GenServer, restart: :permanent          # owner restart ⇒ table rebuilt (contents are cache; acceptable)

  @table :my_app_cache
  def start_link(_arg),
    do: GenServer.start_link(__MODULE__, nil, name: __MODULE__)

  @impl true
  def init(_arg) do
    :ets.new(@table, [:set, :named_table, :protected, read_concurrency: true])
    {:ok, %{}, {:continue, :warm}}            # readers use @table directly; writes go through this process
  end
end
```

- `:protected` + named table = any process reads, only the owner writes through `GenServer.call` — the standard read-heavy cache shape. `:public` only when writers are trusted code paths.
- ⚠️ Re-creating the table on restart invalidates every reader mid-flight — readers hitting a dead named table get `:badarg` exits; wrap reads in the accessor module, or supervise consumers with `:rest_for_one` after the table owner.
- Alternative: `heir: {owner_pid, data}` so a failed owner's table transfers instead of dying — but then *something* must re-take ownership on the next crash; most caches are cheap to rebuild and supervision is simpler (verify `ETS-TRANSFER` handling code before choosing heir).

### persistent_term: pointer pattern (full form)

```elixir
defmodule MyApp.Config do
  @key {MyApp, :config}
  @gen  {MyApp, :config_gen}

  def get, do: :persistent_term.get(@key)                       # hot path: no locks, no copies
  def get(field, default), do: Map.get(get(), field, default)

  def reload! do
    new = build()                                               # pure build outside reader view
    :persistent_term.put(@key, new)
    :ok
  end

  defp build, do: %{routes: compile_routes(), flags: fetch_flags(), version: now_ms()}
end
```

- Reads inside GenServer callbacks (`otp-behaviours`) share this module — state stays a small struct, config lives globally.
- Versioned variant when readers must finish on old snapshots: bump `{MyApp, :config, gen}` key, read `gen` once, then `get({@key, gen})`; erase generation `n` only after a grace period. ⚠️ Every un-erased generation holds full memory.
- Size sanity: `:persistent_term.info(@key).memory` — MBs are fine for a rarely-swapped table; 100s of MBs re-scanned every deploy deserve ETS instead.

### ETS + persistent_term invalidation combo

```elixir
:persistent_term.put(@key, new_config)
:ets.delete_all_objects(@table)          # sweep the cache in the same reload step (owner-side)
```

- ✅ Keep one reload entry point that does both — partial reloads (config new, cache stale) are the classic subtle-bug class.
- OTP 25+ `:persistent_term.put/3` callbacks can trigger the ETS sweep automatically on key change (verify callback arity on your OTP) — but an explicit sweep in your `reload!/1` is easier to reason about.

### :atomics / :counters worked rate limiter

```elixir
buckets = 256
counters = :counters.new(buckets, [:write_concurrency])

defp bucket(key), do: :erlang.phash2(key, 256) + 1          # 1-indexed

def allow?(key, limit, window_ms) do
  slot = System.system_time(:millisecond) |> div(window_ms)
  # two-level key → counters.add on position; on rotate, reset via :counters.put
  :counters.add(counters, bucket({key, slot}), 1)
  :counters.get(counters, bucket({key, slot})) <= limit
end
```

- ⚠️ `:counters` positions are fixed-size — hashing keys into them gives approximations (collisions share a budget). For exact per-key limits use ETS `update_counter` with a TTL sweep.
- ✅ `:atomics.compare_exchange/4` for "only one process may claim X" without an ETS round trip when the claim fits an integer (slot numbers, generation counters).

### Debugging ETS

```elixir
:ets.info(@table)                    # size, memory, owner pid, protection, counters
:ets.info()                          # all tables visible to this node
:ets.tab2list(@table)                # ⚠️ debugging only — full copy
:ets.whereis(@table)                 # live table id for a named table (OTP 23+)
:ets.i()                             # shell pretty-printer
```

- "table doesn't exist" (`:badarg` on a named table) almost always = the owner process died and nobody restarted it — ✅ check `:ets.whereis(name)` and the owner's supervisor first, not the reader code.

## Full decision table: state primitives

| Need | Use | Why / notes |
|---|---|---|
| Private state of one process | process state (GenServer struct) | default; free, local, supervised |
| Per-request scratch data | function args / process dictionary (`Process.put/get`) | ⚠️ dictionary acceptable only for framework-hidden per-request context (Loggers/tracing); never for domain data — invisible in state, survives across callbacks, untestable |
| Config, read at compile time | `Application.compile_env` | deterministic in releases |
| Config, read at boot | `Application.get_env` | fine off hot paths |
| Config/flags, read per-message, changed at runtime rarely | **`:persistent_term`** | O(1) lock-free read |
| Shared cache / lookup table, read-heavy | **ETS** `read_concurrency: true` | O(1) reads, supervised owner or heir |
| Shared counters/locks/flags, write-hot | **ETS** `write_concurrency: true` + `update_counter`/`insert_new`, or `:atomics` if fixed-size ints | atomic, no bottleneck process |
| Cross-process mutable state with invariants (transactions over state) | a GenServer | ETS gives no atomicity across multi-key updates |
| Pub/sub / per-key process registry | Registry (see otp-behaviours) | — |
| Distribution-transparent shared state | none of the above — DB/Redis | ⚠️ ETS/persistent_term/atomics are node-local |

### Choosing a state primitive — decision tree

```text
Is the state shared across processes?
├─ No  → keep it in the owning process's state (GenServer struct). Done.
└─ Yes →
   Is it a handful of integers/flags with fixed keys?
   ├─ Yes → :atomics / :counters (fixed-size int arrays). Done.
   └─ No →
      Is it read-mostly, written rarely (config/routing/flags, minutes+ between writes)?
      ├─ Yes → :persistent_term (one key, one atomic swap per reload). Done.
      └─ No →
         Need multi-key atomic updates / invariants / side effects on change?
         ├─ Yes → GenServer(s) owning the state (shard if hot — see concurrency-and-scalability).
         └─ No  (key-value reads/writes, no cross-key transactions) →
            Need it to outlive its creator / be shared by name?
            ├─ Yes → supervised ETS table (named, correct concurrency opts, TTL sweeper if keyed dynamically).
            └─ No  → reconsider: per-process state or Registry-owned lifecycle instead.
```

- ⚠️ Every shared primitive above is **node-local**. The moment "state must survive node loss or be visible cross-node" appears, the answer is the database, not ETS/persistent_term.
