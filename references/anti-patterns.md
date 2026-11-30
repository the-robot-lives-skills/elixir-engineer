# Anti-Patterns & Don'ts

> Catalogue of recurring Elixir/OTP anti-patterns with why-they-hurt and concrete fixes, grouped by area.
> Read when: reviewing or writing Elixir code and something works but smells; before merging loops, GenServers, Ecto code, or anything process-shaped; when a design conversation needs a citation for "don't do it this way".

## Language

### String building in loops
```elixir
❌ Enum.reduce(rows, "", fn r, acc -> acc <> r.name <> "," end)
✅ IO.iodata_to_binary(for r <- rows, do: [r.name, ","])
```
Why: `<>` copies the whole accumulator every iteration — O(n²). Iodata appends O(1) and flattens once. Prefer iodata over string concat — because it avoids quadratic copying.

### Enum on unbounded/possibly-huge lists
```elixir
❌ File.stream!(path) |> Enum.map(&parse/1) |> Enum.filter(&valid?/1) |> Enum.to_list()
✅ File.stream!(path) |> Stream.map(&parse/1) |> Stream.filter(&valid?/1) |> ...consume
```
Why: eager Enum materializes and iterates the whole collection per stage. Prefer Stream (or hand recursion) over chained Enum — because streams fuse stages and bound memory. ⚠️ For small known-size lists, plain Enum is faster (stream setup overhead) — verify sizes before defaulting to Stream.

### `String.to_atom` on user input
```elixir
❌ String.to_atom(user_param)
✅ String.to_existing_atom(user_param)   # still validate against an allowlist
```
Why: the atom table is not garbage-collected and has a hard VM limit — unbounded user-driven atoms is a remote DoS. ⚠️ `to_existing_atom` raises on unknown input, which is the correct behavior; handle the error.

### Process dictionary as state
```elixir
❌ Process.put(:current_user, user)
✅ pass it as an argument / put it in a struct / Logger.metadata for logging-only concern
```
Why: invisible in traces, breaks multiple concurrent flows in one process, not cleared on error paths, untestable. Prefer explicit data flow over proc-dict — because implicit state multiplies debugging cost.

### Rescue-everything / rescue-to-nil
```elixir
❌ result = try do risky() rescue _ -> nil end
✅ rescue specific exceptions; handle expected failure via tagged tuples: {:ok, v} | {:error, reason}
```
Why: swallowing hides genuine bugs (function_clause tells you your assumption broke), converts failures into downstream nil crashes far from the cause. Prefer expected-failure-as-values over rescue — because rescue is for unexpected exceptions, not control flow.

### `throw` for control flow across layers
```elixir
❌ throw({:early_exit, reason})   # caught in a library four layers up
✅ {:error, reason} returns, or `catch, throw` ONLY inside your own scoped helper
```
Why: throw is for Elixir/Erlang internal constructs (Enum protocols, ExUnit assertions); crossing layers with it makes code paths invisible in types/specs and fragile to library changes.

### Mixing `and`/`or` with `&&`/`||`
```elixir
❌ if is_binary(x) and Enum.member?(list, x)   # ⚠️ and requires boolean args
✅ if is_binary(x) && Enum.member?(list, x)
```
Why: `and`/`or` require strict booleans (raise on nil/non-boolean); `&&`/`||` accept truthiness. Choosing wrong produces surprising ArithmeticError/CaseError-adjacent crashes or silently wrong branches. Rule of thumb: guard-style boolean logic → `and`/`or` (they work in `when`); general truthiness → `&&`/`||`.

### Deep nesting instead of `with`
```elixir
❌ case a() do {:ok, x} -> case b(x) do {:ok, y} -> case c(y) do ... end end end
✅ with {:ok, x} <- a(), {:ok, y} <- b(x) do :ok else err -> {:error, err} end
```
Why: nesting hides the happy path and duplicates error plumbing. Prefer `with` over nested case — because it flattens happy path and centralizes failure in `else`. ⚠️ Don't over-`with` single steps or hide non-fallible calls inside it.

### Bang functions without a non-bang twin in APIs
```elixir
❌ def create_user!(attrs), do: ...   # only form offered
✅ def create_user(attrs) :: {:ok, t} | {:error, Changeset.t}  + def create_user! wrapper
```
Why: callers in pipelines and supervisors need recoverable failures; bang-only APIs force rescue-as-control-flow (see above).

### Magic numbers instead of module attributes
```elixir
❌ if attempt > 3 and timeout_ms < 250, do: :drop
✅ @max_attempts 3 / @min_timeout_ms 250
```
Why: duplicates drift; attributes are greppable, documented in one place, and compute once at compile time.

### `IO.puts` in libraries
```elixir
❌ IO.puts("connecting to #{host}")
✅ require Logger; Logger.debug("connecting to host")
```
Why: IO writes go to the group leader — in a GenServer that's whoever spawned it (can be a client process or a channel); it bypasses levels/formatters/metadata. Prefer Logger over IO — because it composes with the operator's pipeline.

### `Enum.at` / list indexing in hot loops
```elixir
❌ Enum.reduce(ids, 0, fn id, acc -> acc + Enum.at(prices, id) end)
✅ Map.new/MapSet lookup, or Enum.zip when indices align once
```
Why: `Enum.at/2` walks the list from the head — O(n) per call, O(n²) in a loop, with a non-list-friendly tail raise for good measure. Prefer maps/MapSet for random access — because lists are sequential structures; reaching into them by index is a data-structure smell.

## OTP

### God GenServer (bottleneck + single point of serialization)
```elixir
❌ MyApp.Store.call({:get, key})   # ALL reads+writes through one process
✅ ETS for reads + per-key/partitioned processes for writes; Registry for names
```
Why: one process ≈ one scheduler's throughput; a god server caps the whole system and couples all failure domains. Prefer partitioned state over a single central process — because BEAM parallelism dies at the first serialization point.

### `GenServer.call(self(), ...)` — instant deadlock
```elixir
❌ def handle_call(:sync_refresh, _from, state) do GenServer.call(self(), :refresh); ... end
✅ do the work in this handler, or send self() an async handle_info message
```
Why: a process cannot answer its own call — the call waits for a reply the process can never send until the call returns. ⚠️ Same class: A calls B, B's handler calls A.

### Blocking work in `init/1`
```elixir
❌ def init(_) do {:ok, data} = huge_setup_with_network_io() end   # whole tree waits
✅ init returns quickly; use handle_continue(:setup, ...) for heavy init
```
Why: init runs synchronously inside the supervisor's start — slow init stalls the whole supervision tree (and boot), and a crash-here looks like a boot-loop. Prefer `handle_continue` over blocking init — because the supervisor sees a healthy child immediately.

### `handle_cast` on critical paths
```elixir
❌ cast(:withdraw, amount)   # then assume it happened
✅ call for must-succeed flows; cast only where fire-and-forget is genuinely acceptable
```
Why: cast errors vanish — no caller gets told the server crashed mid-handle; backpressure is zero (cast always returns :ok instantly). Prefer `call` when the caller needs the outcome — because cast failures are silent by design.

### Unbounded mailboxes (no backpressure)
```elixir
❌ cast(job) from a producer that runs 100x faster than the consumer
✅ bounded queue (e.g. :queue + length checks returning :full), GenStage/Broadway-style demand
```
Why: mailbox growth means memory growth + O(n) selective-receive scans; the symptom is delayed latency hours after the burst. Prefer explicit demand/bounded queues over cast storms — because BEAM has no built-in mailbox limits by default (verify: `:erlang.process_flag` offers mailbox limit opts in newer OTP; treat as addition, not replacement).

### Naked `spawn` in app code
```elixir
❌ spawn(fn -> process_order(order) end)
✅ Task.Supervisor.start_child(MyApp.TaskSup, fn -> ... end)
```
Why: an unsupervised crash is silent and permanent; no restart, no report. Prefer supervised tasks over naked spawn — because "temporary work" still deserves a supervisor and a log line on crash. ⚠️ `async` vs `start_child`: `async_nolink` if you don't want the caller to die with the task.

### Restart intensity mis-tuned (crash loops)
```elixir
❌ restart: :permanent + max_restarts: 1_000_000   # or default intensity hiding real bugs
✅ let it crash-loop to the point of visibility; alert on restart rate; fix the cause
```
Why: an effectively-unlimited restart budget turns a bug into a silent hot loop; too tight (1/5s default) escalates to parent shutdown on transient blips. Tune deliberately per child, and treat `reached_max_restart_intensity` in logs as a bug report, not noise.

### `:permanent` where `:temporary` belongs
```elixir
❌ worker(SyncWorker, restart: :permanent)   # sync fails hard when API down
✅ restart: :temporary + explicit rejoin logic
```
Why: permanent restarts of a doomed child burn the restart budget and take the tree down (intensity → parent :shutdown). Prefer `:temporary` for work that must not outlive the node and for known-transient externals; `:transient` (restart only on abnormal exit) for meaningful workers.

### ETS owned by an unsupervised process
```elixir
❌ :ets.new(:cache, [:named_table])   # in a naked spawn or plain function
✅ dedicated cache GenServer under a supervisor (heir pattern only if you know why)
```
Why: when the owner dies, the table dies with it — readers crash with `ArgumentError` mid-flight and the table vanishes silently. Prefer a supervised owner process — because ownership must be observable and restartable.

### `:global` for coordination
```elixir
❌ :global.register_name(:leader, self())
✅ :global only for tiny clusters with sanity checks; prefer Horde-like registry/supervisors or DB leases
```
Why: `:global` is a global lock over synchronous, all-node consensus on every op — slow, and a net-split recovery storm source. Prefer scoped Registries or a lease in your datastore — because coordination should scale with the thing coordinated, not node count.

### App env as mutable runtime state
```elixir
❌ Application.put_env(:my_app, :mode, :dark)   # then read per-request
✅ explicit state holder (GenServer/ETS/persistent_term) with semantics you control
```
Why: env is process-global, uncached-per-node, invisible in code review; mixing config-time and runtime writes makes behavior node-dependent. Prefer reading config once and holding state explicitly — because "what is the mode" should have one answer.

### Blocking NIFs on normal schedulers
```elixir
❌ (C side) dirty work in a normal NIF that takes 2 seconds
✅ dirty schedulers (ERL_NIF_DIRTY_JOB_IO_BOUND/CPU_BOUND) or chunked yields
```
Why: a normal scheduler pinned = that scheduler's entire run-queue stalls (timers, IO, other processes) → latency variance across the whole node. Prefer dirty schedulers or chunked NIF work — because BEAM's latency guarantees stop at the NIF boundary.

### Legacy `:simple_one_for_one` / hand-rolled pools instead of DynamicSupervisor
```elixir
❌ Supervisor.start_child(sup, spec) against a simple_one_for_one strategy
✅ DynamicSupervisor (Elixir 1.6+): start_child/2 with a child spec, max_children opts
```
Why: `:simple_one_for_one` is an Erlang legacy pattern with awkward child-spec handling; Elixir's DynamicSupervisor wraps it with a sane API. Prefer DynamicSupervisor for runtime-spawned children — because it is the documented, supported path (verify removal status of the old strategy before copying old code).

### `Task.async` inside a server's own init/handlers without await
```elixir
❌ def init(_), do: Task.async(fn -> warm_caches() end)   # linked, unawaited
✅ Task.Supervisor.start_child(...); reply via handle_info when done
```
Why: `Task.async/1` links the caller — inside a GenServer that means the server dies when the task dies (or crashes later on an unhandled DOWN with `handle_info` gaps). Prefer supervised tasks with explicit `handle_info` result handling — because fire-and-forget with hidden links is neither fire-and-forget nor safe.

## Data / Ecto

### N+1 queries (missing preload)
```elixir
❌ Repo.all(Post) |> Enum.map(fn p -> p.author.name end)
✅ Repo.all(Post) |> Repo.preload(:author)
```
Why: first access of an unloaded assoc raises in dev but only because of Ecto warnings; in some setups it queries per record — latency scales with row count. Prefer explicit `preload` (or composition queries) — because data shape should be declared, not discovered lazily.

### Repo calls in controllers/views bypassing contexts
```elixir
❌ Repo.get(User, id) in a Phoenix controller / view
✅ context functions: Accounts.get_user(id); views receive data, never query
```
Why: bypassing contexts duplicates query logic, makes business rules unauditable, and spreads schema coupling. Prefer contexts as the only Repo callers — because the boundary is where you add auth, caching, and telemetry once.

### Migrations without concurrent index on big tables
```elixir
❌ create index(:events, [:user_id])                       # table lock on 100M rows
✅ @disable_ddl_transaction true; @disable_migration_lock true
   create index(:events, [:user_id], concurrently: true)
```
Why: a plain CREATE INDEX locks writes for the build duration on large tables — a production outage. ⚠️ `concurrently: true` REQUIRES disabling the migration's DDL transaction (it cannot run inside one) and (recommended) the migration lock; verify your Ecto version's guidance.

### Manual `Repo.transaction` nesting vs `Ecto.Multi`
```elixir
❌ Repo.transaction(fn -> ... Repo.transaction(fn -> ... end) end)   # nesting surprises
✅ Multi.new |> Multi.insert(...) |> Multi.update(...) |> Repo.transaction()
```
Why: nested transaction calls use savepoints with different rollback semantics across adapters; Multi makes steps explicit, named, and rollback-safe. Prefer Multi over ad-hoc transaction lambdas — because each step is inspectable and composable.

### Loading entire tables into memory
```elixir
❌ Repo.all(Event) |> Enum.count()
✅ Repo.aggregate(Event, :count); Repo.stream(q) |> Stream.run for batched work
```
Why: `Repo.all` materializes every row/struct at once — memory spikes, GC pauses, pool checkout held for the whole load. Prefer aggregates/`Repo.stream` + `max_rows` — because the DB does counting/filtering better than the VM.

### Changeset validations skipped "for tests"
```elixir
❌ if @skip_validations do struct |> change() else ...cast_validate... end
✅ factories that produce valid data (ExMachina-style)
```
Why: a flag that removes validation in one env trains everyone to build bypasses and lets invalid data slip into integration paths. Prefer valid fixtures — because the test suite should exercise the real write path.

### Floats for money
```elixir
❌ price * 1.19 |> Decimal.from()   # or Decimal.new(0.1) from float
✅ integer minor units (cents) or Decimal.from_string("19.99")
```
Why: binary floats can't represent 0.1 — rounding drift compounds into reconciliation bugs. Prefer integer minor units or Decimal parsed from strings — because `Decimal.from_float` inherits the float's error.

### `:binary_id` everywhere
```elixir
❌ @primary_key {:id, :binary_id, autogenerate: true} on high-volume tables by default
✅ bigserial/bigint for internal high-volume tables; :binary_id for external-facing/exposed ids
```
Why: 16-byte random UUIDs bloat indexes, destroy locality (random inserts across the B-tree), and slow joins vs 8-byte sequential ids. Prefer sequential PKs + a separate exposed public_id (or UUIDv7-style ordering where supported — verify your DB version).

### `fragment` with interpolated user input
```elixir
❌ fragment("... WHERE name = '" <> user_input <> "'")
✅ fragment("WHERE name = ?", ^user_input)
```
Why: string interpolation into fragments is direct SQL injection. ⚠️ Also audit raw `Repo.query!` calls and `sql` logging for the same pattern.

### Naive datetimes
```elixir
❌ field(:starts_at, :naive_datetime)   # + NaiveDateTime in app code
✅ :utc_datetime / :utc_datetime_usec + DateTime (or timestamptz columns)
```
Why: naive timestamps lose the offset; comparison bugs and DST-shifted data follow. Prefer UTC-everywhere + tz-aware boundaries at the edges. ⚠️ `:utc_datetime` truncates to seconds — use `_usec` variants when sub-second matters.

### Missing `on_delete` on schema references
```elixir
❌ belongs_to(:org, Org)   # child rows survive org deletion → orphans
✅ references(:org_id, on_delete: :delete_all / :nilify_all / :restrict) chosen deliberately
```
Why: default `on_delete` is `:nothing` at the FK level (verify per adapter version) — deleting a parent either fails or strands children depending on constraint order, and neither is what you intended. Prefer explicit cascade semantics per association — because orphan policy is a business rule, not an accident.

### Selecting full rows when a few columns suffice
```elixir
❌ Repo.all(from e in Event, where: e.tenant_id == ^tid) |> Enum.map(& &1.id)
✅ Repo.all(from e in Event, select: e.id, where: ...)
```
Why: every unselected-in-SQL column still deserializes into structs — wide tables make a trivial loop a memory spike. Prefer `select`-projection (or distinct/count aggregates) — because the cheapest row is the one never transferred.

### Queries built (or run) inside loops
```elixir
❌ for id <- ids, do: Repo.get_by(Item, external_id: id)
✅ Repo.all(from i in Item, where: i.external_id in ^ids)
```
Why: N round-trips where one would do; each holds a pool checkout. Prefer set-based queries with `in ^list` — because round-trip count, not query complexity, is usually the latency budget.

### Unique constraint checked in changeset without a DB index
```elixir
❌ |> unique_constraint(:email)   # with no unique index in the migration
✅ create unique_index(:users, [:email])  AND |> unique_constraint(:email)
```
Why: `unique_constraint/3` only MAPS the DB's unique-violation error into a changeset error — without the actual index, no violation ever occurs and duplicates flow through, "validated" but unchecked. Prefer index + changeset-constraint as one unit — because they are two halves of one guarantee (index enforces, constraint translates).

## Testing

### `Process.sleep` for coordination
```elixir
❌ start_worker(); Process.sleep(100); assert worker_done()
✅ synchronously wait on a real signal: `call`, Task.await, test process `receive` with explicit message
```
Why: sleep-100 fails randomly on slow CI and wastes 100ms everywhere else; it tests timing, not behavior. Prefer deterministic synchronization — because flaky tests destroy trust in the suite.

### Async tests sharing DB rows without the sandbox
```elixir
❌ @tag :async; create(user) using hard-coded phone "+15550100"
✅ Ecto sandbox per-test checkout; unique/factory data; `async: false` only with a stated reason
```
Why: async tests that share rows or global state pass alone and collide in the suite. Prefer sandbox isolation + unique fixtures — because async correctness requires zero shared mutable state.

### Mocking the module under test
```elixir
❌ test "handle_order" with a mock of OrderProcessor (the module being tested)
✅ mock only externals (HTTP client, mailer); assert on the real unit's behavior
```
Why: mocking the unit under test asserts the mock, not the code. Prefer testing real units with stubbed boundaries — because tests must survive refactors of internals, not pin them.

### Time/random dependence without injection
```elixir
❌ assert expiry == DateTime.utc_now() |> DateTime.add(3600)
✅ inject clock: def expires_at(now \\ Clock.now()); assert on now + 3600
```
Why: real-clock assertions flake at boundaries (midnight, DST, CI lag); random seeds make failures irreproducible. Prefer injecting time/randomness — because determinism is a design property, not a test trick. ⚠️ Elixir randomizes `mix test` order by default (seed printed per run) — reproduce with `mix test --seed <printed>`.

### Stale doctests
```elixir
❌ @doc """ ... iex> sum(1, 2) 3 """ when the impl changed to return 4   # and doctest excluded
✅ doctests enabled (`doctest MyApp`), run in CI
```
Why: doctests are executable docs; excluding them turns docs into lies. Prefer keeping doctests green — because they're the cheapest spec you have.

### Assertion-free or tautological tests
```elixir
❌ test "parses" do parse("2026-01-01"); :ok end          # no assertion at all
✅ assert parsed == ~D[2026-01-01]
```
Why: a test that cannot fail is worse than no test — it reports green coverage of nothing, and `:ok`-ending tests pass forever by construction. Prefer asserting exact expected values (and once, verify the test fails against the buggy version) — because a test's worth is its ability to fail.

### `assert` after `cast` with no synchronization
```elixir
❌ Server.cast(pid, :tick); assert :sys.get_state(pid).count == 1
✅ assert_received / call-back pattern / explicit :sys.get_state(pid, timeout) retry loop
```
Why: cast is async — the assert races the handler and passes/fails by scheduler mood. Prefer synchronizing on an observable signal (`call`, `assert_received`, wait-until helper) — because a test that depends on timing is a flake with extra steps.

## Architecture

### Business logic in controllers/channels/templates
```elixir
❌ controller computes pricing, writes via Repo, formats in a template
✅ controller translates HTTP ⇄ context calls; context owns rules; views render only
```
Why: logic in edge layers is untestable without HTTP, duplicated per entry point (web/CLI/channel), and unreviewable. Prefer thin edge layers — because every entry point should reuse one context API.

### Config-as-dependency overuse
```elixir
❌ every function reads Application.fetch_env deep in the call tree
✅ read config at composition root (application.ex / init), pass values down
```
Why: hidden config reads make behavior env-dependent, testing awkward, and refactors blind. Prefer explicit injection at the boundary — because a module's deps should appear in its function signatures.

### Premature umbrella / premature multi-node
```
❌ umbrella with one app, or :distributed setup for a single node deployment
✅ single app + clean contexts; extract when a real boundary emerges
```
Why: umbrellas multiply compile config and dep graphs with no boundary benefit; distribution adds failure modes (partitions, global, cookies) before the load requires them. Prefer the smallest topology that meets current load — because distribution costs compound; verify need with numbers first.

### Ignoring releases (deploying via git-on-box)
```bash
❌ git pull && mix deps.get && mix compile (prod, on the host)
✅ mix release → self-contained artifact; bin/<app> start|remote
```
Why: build-on-host is unreproducible, needs Elixir+deps on prod boxes, has no config/overlay story, and no proper remote shell. Prefer `mix release` — because the artifact pins the ERTS+deps combination that you actually tested.

### Treating the BEAM like a thread-pool JVM (blocking IO without pools)
```elixir
❌ 500 concurrent requests each doing a blocking TCP read in-process, unbounded
✅ bounded pools (Finch/hackney pools, DBConnection pool, worker pools) for blocking resources
```
Why: processes are cheap but downstream resources are not — unbounded concurrency against one DB/HTTP endpoint collapses it. Prefer explicit bounded pools at every blocking boundary — because BEAM gives you cheap concurrency, not free downstream capacity.

### Long-running work inside the Plug/router request process
```elixir
❌ def show(conn, _), do: json(conn, generate_report())   # 3-minute work in the request
✅ enqueue to a worker (Oban-style / Task.Supervisor + polling or push), return 202
```
Why: request processes inherit the client's patience — reverse-proxy idle timeouts kill the work mid-flight, retries duplicate it, and the endpoint's concurrency is consumed by waiters. Prefer offloading slow work to supervised queues — because HTTP request/response is the wrong envelope for long jobs.

### ETS as the primary datastore
```elixir
❌ :ets.insert(:accounts, {user_id, balance})   # "the database", in-memory
✅ ETS as cache/scratch space only; durable state in the DB (or disk-backed store)
```
Why: ETS dies with the node — restart wipes accounts, queues, whatever "lived" there; no persistence, no replication, no audit trail, and the owner-process death wipes it early (see supervised-owner rule above). Prefer DB for truth + ETS for speed — because memory is a cache, not a system of record.

### Unsupervised "quick scripts" running in prod
```elixir
❌ mix run one_off.exs inside prod shell, backgrounded with nohup
✅ release env task (bin/<app> eval), supervised worker, or documented ops job
```
Why: unsupervised work dies silently halfway (leaving half-migrated data) and nobody notices. Prefer supervised or at-least-logged, restartable execution — because "quick" and "prod" rarely stay compatible.
