# Idioms and Cookbook

> Task-oriented recipes for the operations real codebases need daily: files, JSON, dates, collections, strings, errors, pipes, logging, concurrency, caching, and IEx triage.

> Read when: implementing I/O, JSON, date math, collection/string wrangling, option handling, error wrapping, retries, background work, rate limiting, caching; debugging in IEx; writing a standalone script.

## File IO

```elixir
# Whole file (small files only — loads it all into memory)
{:ok, bin} = File.read("config.json")     # {:error, :enoent} on failure
File.read!("config.json")                  # raises File.Error

# Write (creates/truncates); :append to add; mkdir_p for dirs
File.mkdir_p!("out")
File.write!("out/report.txt", iodata)      # accepts iodata — no need to pre-flatten
File.write!("log.txt", line <> "\n", [:append])

# Copy / move / exists / rm
File.cp_r!("src_assets", "dist/assets")
File.exists?("f.txt")
File.rm_rf!("tmp/build")
```

```elixir
# Big files: stream line-by-line — constant memory, backpressured
"huge.log"
|> File.stream!()                          # each element = one line WITH trailing \n
|> Stream.map(&String.trim_trailing/1)
|> Stream.filter(&String.contains?(&1, "ERROR"))
|> Stream.run()

# Raw chunks instead of lines
File.open!("data.bin", [:read, :binary])
|> IO.binstream(65_536)                    # 64KB binaries
|> Enum.reduce(0, &(&1 |> :erlang.phash2() |> +(&2)))
```

- Prefer `File.stream!/2` over `File.read/1` whenever the file can exceed memory or the pipeline is lazy.
- ✅ `File.write!/3` (crash on failure, let the caller decide) for scripts; ✅ tagged-tuple `File.*` variants in libraries.
- Paths: `Path.join/2` (never `"dir/" <> name`), `Path.expand/1`, `Path.absname/1`, `Path.extname/1`, `Path.wildcard("lib/**/*.ex")`.
- Temp files: `Path.join(System.tmp_dir!(), unique_name)` — no random suffix hand-rolled; `Plug.Upload` paths already exist when handling uploads.

## JSON

```elixir
# Elixir 1.18+ ships a built-in JSON module; OTP 27 has :json (as of 2026-09 — verify
# which your project standardizes on; Jason remains common in older codebases)
{:ok, map} = JSON.decode(~s({"a": 1}))
map = JSON.decode!(body)                    # raises on malformed input
json = JSON.encode!(%{a: 1})                # structs need Jason.Encoder/JSON.Encoder derive

# Jason (still the most common dependency)
Jason.encode!(%{ok: true})                  # maps with atom keys encode fine
defimpl Jason.Encoder, for: MyApp.User do
  def encode(u, opts), do: Jason.Encode.map(Map.take(u, [:id, :name]), opts)
end
```

- ✅ `decode!/encode!` where malformed input is exceptional; tagged variants at trusted boundaries you validate yourself.
- ⚠️ Keys: JSON objects decode to maps with **string keys** — atom-key access on decoded JSON raises KeyError. Use string keys, or a decoder step into structs (`Ecto` changesets, custom `new/1`).
- ⚠️ Non-finite floats and non-string map keys raise at encode time — sanitize before encoding.
- Streaming/huge payloads: `Jason` has no streaming decode — line-delimit (NDJSON) and stream lines.

## Date and time

| Need | Type | Why |
|---|---|---|
| Calendar day, no zone | `Date` | `~D[2026-09-02]`, comparisons, `Date.range/3` |
| Wall-clock time | `Time` | `~T[08:30:00.123]` |
| Timestamp without zone | `NaiveDateTime` | DB columns without tz; ambiguous across DST ⚠️ |
| Real instants, APIs, logs | `DateTime` | Always UTC internally + zone info; the default for "now" |
| ISO8601 parsing | `DateTime.from_iso8601/1` | Returns `{:ok, dt, offset}` |
| Durations | `Duration` + `DateTime.shift/2` | Calendar-aware month/day math |

```elixir
now = DateTime.utc_now()                        # always UTC — naive "now" is a trap
{:ok, dt, _off} = DateTime.from_iso8601("2026-09-02T08:30:00Z")

# ✅ shift/2 is calendar-aware (Elixir 1.15+): handles month lengths/DST
DateTime.shift(dt, days: 3, hours: 2)
Date.shift(~D[2026-01-31], days: 1)             # => ~D[2026-02-01]

# ⚠️ add/2 is raw unit math (seconds for DateTime, days for Date) — use shift for units ≥ day
DateTime.add(now, 3600)                          # exactly 3600s — fine for timeouts
ConfiguredTZ = "Europe/Berlin"
{:ok, local} = DateTime.shift_zone(dt, ConfiguredTZ)  # requires tz database, see below
```

- Time zone database: add `tzdata` dep and `config :elixir, :time_zone_database: Tzdata.TimeZoneDatabase` (verify exact key spelling in your project config — misconfig makes every `shift_zone` return `{:error, :utc_only_time_zone_database}`).
- ✅ Store UTC (`DateTime`) everywhere; convert to local only at display. ❌ `NaiveDateTime.utc_now/0` for business timestamps.
- Comparison: `Date.compare/2` → `:lt/:eq/:gt`, or `Date.before?/2`. `==` works but fails across types (`Date` vs `DateTime`).
- Formatting: `Calendar.strftime(dt, "%Y-%m-%d %H:%M")` — stdlib; skip Timex unless you need heavy locale work (verify current ecosystem preference per project).
- `DateTime.diff/3` gives seconds (float with sub-second precision); humanized durations: hand-roll or use a lib — stdlib has no "3 days ago".

## Collections recipes

```elixir
# Group / count
Enum.frequencies(~w(a b a))                    # %{"a" => 2, "b" => 1}
Enum.frequencies_by(users, & &1.role)
Enum.group_by(orders, & &1.customer_id, & &1.total)   # third arg = value transform

# Chunking / windows
Enum.chunk_every(list, 100)                     # batches (last may be short)
Enum.chunk_every(list, 100, 100, :discard)      # drop partial tail
Enum.chunk_while(list, [], &chunk_fn/2, &after_fn/1)  # custom boundaries

# Reduce patterns
Enum.reduce(items, %{}, fn item, acc -> Map.update(acc, item.key, [item], &[item | &1]) end)
Enum.map_reduce(list, 0, fn x, i -> {x * 2, i + 1} end)   # map + state in one pass
Enum.reduce_while(items, 0, fn x, acc ->
  if x == :stop, do: {:halt, acc}, else: {:cont, acc + x}
end)

# Selection / partition
Enum.split_with(users, & &1.active?)            # {%{active}, %{inactive}}
Enum.min_max_by(users, & &1.age)
Enum.sort_by(users, &{&1.last, &1.first})       # multi-key: tuple
Enum.sort_by(users, & &1.score, :desc)
Enum.uniq_by(events, & &1.dedup_key)

# Build maps directly (one pass, beats reduce+put)
Map.new(users, fn u -> {u.id, u} end)           # index by id
Map.new(entries, &{&1.key, &1.value})

# Nested access
get_in(data, ["user", "address", Access.all(:lines)])  # Access DSL for deep paths
put_in(prefs[:theme], :dark)
update_in(user.name, &String.upcase/1)
```

- ⚠️ `Access` (`data[:k]`, `get_in`) does not work on structs — use `.field` and explicit functions.
- ✅ One-pass `map_reduce`/`reduce` over multiple traversals in hot paths; ❌ `Enum.map |> Enum.filter |> Enum.sort` chains over big lists (see language-core Enum vs Stream).
- Multi-key sort with mixed direction: `Enum.sort_by(&{desc_key, neg(other)}, ...)` or `Enum.sort/2` with a full comparator.
- MapSet for dedupe+membership: `MapSet.new(list)`, `MapSet.union/intersection/difference`.

## String recipes

```elixir
String.split("a,b,,c", ",")                     # ["a", "b", "", "c"]
String.split("a b  c", " ", trim: true)         # ["a", "b", "c"] — drops empties
String.split("key=val", "=", parts: 2)          # limit splits — parse "a=b=c" safely
String.replace(s, "old", "new", global: true)
String.replace_prefix/suffix(s, "v", "")        # ⚠️ only strips ONE occurrence

Regex.run(~r/(\d+)-(\d+)/, s)                   # [full, g1, g2] | nil
Regex.named_captures(~r/(?<major>\d+)\./, s)    # %{"major" => "1"}
Regex.replace(~r/\s+/, s, " ")                  # collapse whitespace
String.match?(s, ~r/^\d+$/)
```

- Regex flags: `~r/pat/i` (case), `~r/pat/u` (unicode — needed for `\p{L}` classes), `~r/pat/x` (free-spacing). Compile hot regexes once into a module attribute: `@re ~r/.../`.
- ⚠️ Unicode: `String.length("α")` counts graphemes; `byte_size` differs; composed vs decomposed accents are unequal strings — normalize before comparing user input (see language-core).
- Case: `String.upcase/1` is Unicode-aware; ASCII-only fast path: `:string.casefold`? No — use `String.upcase(s, :default)`; for identifiers, prefer `String.downcase` + trim.
- Building: interpolation or iodata lists, never `<>` in a loop (see language-core iodata section).
- Joining: `Enum.join(list, ", ")` for strings, `Enum.map_join(list, ", ", &render/1)` to fuse map+join.
- Padding: `String.pad_leading("7", 3, "0")` → `"007"`; truncation: `String.slice(s, 0, 140)` ⚠️ grapheme-safe but slow on huge strings.

## Options as keyword lists — convention

```elixir
def fetch(url, opts \\ []) do
  opts = Keyword.validate!(opts, timeout: 5_000, retries: 1)  # raises on unknown keys
  timeout = Keyword.fetch!(opts, :timeout)                    # required option
  ...
end

fetch("https://x", timeout: 1_000)
fetch("https://x", [timeout: 1_000, retries: 2])   # same thing
```

- ✅ Keyword lists for options (last value wins with `Keyword.get/3`, self-documenting call sites); ✅ `Keyword.validate!/2` (Elixir 1.13+) to reject typos.
- ⚠️ Duplicate keys: `Keyword.get` silently takes the first — validate or use maps when callers may double-pass options.
- Struct-as-options for wide, stable option surfaces (> ~6 options or shared across functions).

## Error-handling recipes

```elixir
# with-chain: happy path flat, failures localized in else
def create_order(params) do
  with {:ok, user} <- Users.fetch(params.user_id),
       {:ok, cart} <- Carts.lock(user),
       {:ok, order} <- Orders.build(cart, params) do
    {:ok, order}
  else
    {:error, %Ecto.NoResultsError{}} -> {:error, :unknown_user}
    {:error, :out_of_stock} = e -> e
    {:error, reason} -> {:error, {:create_order, reason}}   # wrap w/ context
  end
end

# Wrapping external calls: never leak vendor errors upward
def put_object(key, data) do
  ExAws.S3.put_object(@bucket, key, data) |> ExAws.request()
rescue
  e -> {:error, %MyApp.StorageError{op: :put, key: key, cause: e}}
end

# Bundling multiple reasons: first-failure-wins list
defp first_error(results) do
  results |> Enum.find({:ok, nil}, &match?({:error, _}, &1)) |> elem(1)
end
```

- Contract discipline: public functions return `{:ok, _} | {:error, reason}`; internal pre-conditions raise (`FunctionClauseError` documents itself). (Rationale table: language-core.)
- ✅ Reasons: atoms for known kinds (`:not_found`), structs for context (`%StorageError{}`). ❌ Raw vendor exceptions escaping your module boundary; ❌ binary messages as reasons.
- ⚠️ `rescue e -> {:error, e.message}` discards the stacktrace — use `__STACKTRACE__` if you log, and prefer `reraise` when you can't handle.
- Logging errors: log once, at the boundary that converts to a tagged tuple; nested layers return, don't log-and-return (double logs).

## Pipe style — tap/then

```elixir
result =
  payload
  |> parse()
  |> validate()
  |> then(&authorize(conn, &1))       # two-arg step: wrap non-pipe-shaped call
  |> transform()
  |> tap(&Audit.record/1)             # side effect, value flows through
  |> encode()
```

- ✅ `then/2` for calls whose subject is not the first arg; ✅ `tap/2` for logging/auditing mid-pipeline.
- ❌ Pipes where the *return value* is ignored for 3+ segments (`|> Repo.update()` then using nothing) — that's procedural code in pipe costume; assign explicitly.
- Debugging inside pipes: `|> tap(&dbg/1)` or `|> IO.inspect(label: "after validate")` — remove before commit.

## Debugging — inspect/tap/dbg

```elixir
IO.inspect(value, label: "parsed")           # prints "parsed: <val>", returns value
value |> IO.inspect(label: :pre) |> f() |> IO.inspect(label: :post)
dbg(x)                                        # Elixir 1.14+: prints value + file:line + full pipe trace
pipe |> dbg()                                 # shows every intermediate step
```

- `dbg/1` output goes to the `:stdio` group leader; in tests it intermixes with ExUnit output — prefer `IO.inspect(label:)` with a distinctive label there, and strip both before merging.
- ⚠️ Never `IO.inspect` in committed library code paths (noise in prod logs); `Logger.debug` + metadata instead.

## System.cmd and Port

```elixir
# One-shot external command (no shell → no injection)
{out, status} = System.cmd("git", ["rev-parse", "HEAD"], cd: repo_path, stderr_to_stdout: true)
case status do
  0 -> {:ok, String.trim_trailing(out)}
  _ -> {:error, {:git, status}}
end

# Env for the child only
System.cmd("kubectl", ["get", "pods"], env: %{"KUBECONFIG" => path})

# Streaming / long-running / interactive: Port
port = Port.open({:spawn_executable, System.find_executable("tail")},
                [:binary, :exit_status, args: ["-f", "log"], line: 1_024])
# receive do {^port, {:data, line}} -> ... end in your own GenServer loop
```

- ✅ `System.cmd` with an arg list — args pass verbatim, no quoting needed. ❌ `System.cmd("sh", ["-c", "rm " <> user_input])` — shell injection.
- `System.find_executable/1` returns nil when missing — fail loudly with a helpful message.
- `System.shell/1` (Elixir 1.14+) exists when you truly need a shell — quote deliberately, treat input as hostile.
- Exit status 0 = success; `{:exit_status, code}` messages arrive on the port owner for `Port.open`.

## Environment variables

```elixir
case System.fetch_env("API_KEY") do
  {:ok, val} -> val
  :error -> raise "API_KEY not set"          # ✅ required var: fail at boot
end
fallback = System.get_env("POOL_SIZE", "10")  # ⚠️ string default — convert explicitly

pool = System.get_env("POOL_SIZE", "10") |> String.to_integer()
```

- ⚠️ All env values are strings — `"0"`, `"false"`, `""` are all truthy; parse at the edge into typed config.
- ⚠️ Compile-time capture: config read via `Application.compile_env`/module attributes freezes at build — releases won't see runtime env changes. Runtime: `Application.get_env`/`fetch_env!` in `config/runtime.exs`. (See language-core attributes section.)
- Never log env dumps; secrets ride in env/secret managers, not in source.

## Mix.install scripts — standalone .exs

```elixir
# script.exs — run: elixir script.exs
Mix.install([{:jason, "~> 1.4"}, {:req, "~> 0.5"}], consolidate_protocols: false)

deps_resolved = true   # Mix.install runs once per VM; a second call raises

body = Req.get!("https://api.github.com/repos/elixir-lang/elixir").body
File.write!("out.json", Jason.encode!(body, pretty: true))
```

- ✅ For one-off data munging/migrations without an umbrella project. Deps download to a shared cache — subsequent runs are fast.
- ⚠️ Can't re-call `Mix.install` with different deps in one VM run — script per toolchain.
- `System.cmd` + `Mix.install` compose fine inside `.exs` dev scripts; don't ship them as app runtime deps.

## Logger conventions

```elixir
require Logger

Logger.info("order processed", order_id: id, duration_ms: ms)  # metadata, not interpolation
Logger.warning("retry exhausted", attempt: 3)                  # :warning (not deprecated :warn)
Logger.error("payment failed", reason: inspect(reason))
Logger.debug(fn -> "heavy payload: #{inspect(payload)}" end)   # lazy: built only if enabled
Logger.metadata(request_id: conn.assigns.request_id)           # per-process context
```

| Level | Use |
|---|---|
| `:debug` | Dev-only detail, lazy-formatted |
| `:info` | Business milestones (deployed, order shipped) — not per-request chatter |
| `:warning` | Degraded but continuing (retry, fallback engaged) |
| `:error` | Operation failed and needs attention; include reason + context |

- ✅ Libraries: use `Logger` only; ❌ `IO.puts/IO.inspect` in library code — it bypasses backends/levels and pollutes test output.
- Metadata over string interpolation: keeps logs greppable and structured; configure backends to include `:request_id` etc.
- `require Logger` before use (it's a macro); without it calls still work but warn.
- Don't log secrets/PII — scrub or hash ids; ⚠️ exceptions via `Logger.error(Exception.format(:error, e, __STACKTRACE__))` when you need the full trace.

## Retry with backoff — recursive send_after pattern

```elixir
defmodule Worker do
  use GenServer
  @max_attempts 5
  @base_delay 500

  def start_link(task), do: GenServer.start_link(__MODULE__, task, name: __MODULE__)

  @impl true
  def init(task), do: {:ok, %{task: task, attempt: 0}, {:continue, :run}}

  @impl true
  def handle_continue(:run, s) do
    case run_task(s.task) do
      :ok ->
        {:noreply, s}
      {:error, reason} when s.attempt < @max_attempts - 1 ->
        delay = backoff(@base_delay, s.attempt)
        Logger.warning("task failed, retry in #{delay}ms", attempt: s.attempt, reason: inspect(reason))
        Process.send_after(self(), :retry, delay)
        {:noreply, %{s | attempt: s.attempt + 1}}
      {:error, reason} ->
        Logger.error("task failed permanently", reason: inspect(reason))
        {:stop, :shutdown, s}
    end
  end

  def handle_info(:retry, s), do: {:noreply, s, {:continue, :run}}

  # full jitter: 500 * 2^attempt, capped, randomized
  defp backoff(base, attempt) do
    (base * :math.pow(2, attempt))
    |> min(30_000)
    |> round()
    |> then(&Enum.random(div(&1, 2)..&1))
  end
end
```

- Prefer supervision restarts (`backoff` on the child spec) for "process died" retries; this pattern is for "call failed, retry with jitter" inside a long-lived process.
- ⚠️ Always add jitter — synchronized retries stampede the dependency.
- ⚠️ Cap attempts AND delay; give up loudly (`{:stop, :shutdown}` / `{:error, :retries_exhausted}`) rather than looping forever.
- One-shot retries in pipelines: `Enum.reduce_while` over attempt counts + `Process.sleep/1` is acceptable in scripts (not in apps — blocks the caller).

## Task.async_stream — concurrency recipes

```elixir
# Fan-out with bounded concurrency; results in input order, {:ok, _} | {:exit, _}
results =
  urls
  |> Task.async_stream(&fetch/1, max_concurrency: 20, timeout: 10_000, ordered: true)
  |> Enum.to_list()

# Fast path: collect successes, first failure aborts
Enum.reduce_while(stream_result, {:ok, []}, fn
  {:ok, v}, {:ok, acc} -> {:cont, {:ok, [v | acc]}}
  {:exit, r}, _ -> {:halt, {:error, r}}
end)

# Unordered: results as they finish (faster aggregation, own bookkeeping)
Task.async_stream(items, &process/1, max_concurrency: System.schedulers_online() * 2,
                  ordered: false, on_timeout: :kill_task)
```

- Defaults: `max_concurrency: System.schedulers_online()`, `timeout: 5_000`, `ordered: true` — set all three deliberately; a 5s default timeout kills slow-but-valid work ⚠️.
- ✅ `ordered: false` when order doesn't matter and you want to stream results. ⚠️ `ordered: true` buffers — a single slow item delays all output.
- `on_timeout: :kill_task` (default) turns a hung item into `{:exit, :timeout}`; without it the whole stream hangs to its own timeout.
- Inside a supervisor app: prefer `Task.Supervisor.async_stream/4` (linked, cleaned up) over bare `Task.async_stream/3` for untrusted work. `async_stream_nolink/4` when you want failures as values, not crashes.
- ⚠️ Each task is a process — a closure capturing huge data copies per task; batch or read from ETS instead. (More: concurrency-and-scalability reference.)

## Rate-limiting sketch

```elixir
# Fixed-window limiter in a GenServer: allows N per window_ms, callers block/queue
defmodule Limiter do
  use GenServer
  def start_link(opts), do: GenServer.start_link(__MODULE__, opts, name: __MODULE__)

  def run(fun, timeout \\ 5_000) do
    GenServer.call(__MODULE__, {:run, fun}, timeout)
  end

  @impl true
  def init(opts) do
    window = Keyword.fetch!(opts, :window_ms)
    max = Keyword.fetch!(opts, :max)
    {:ok, %{max: max, window: window, tokens: max, timer: schedule_refill(window)}}
  end

  @impl true
  def handle_call({:run, fun}, _from, s) when s.tokens > 0 do
    {:reply, safe(fun), %{s | tokens: s.tokens - 1}}
  end
  def handle_call({:run, fun}, from, s) do
    {:noreply, enqueue(s, from, fun)}          # FIFO queue; reply on refill
  end

  def handle_info(:refill, s) do
    s = %{s | tokens: s.max} |> drain_queue()
    {:noreply, %{s | timer: schedule_refill(s.window)}}
  end

  defp safe(fun), do: fun.()
  defp enqueue(s, from, fun), do: %{s | queue: :queue.in({from, fun}, s.queue)}  # add queue: :queue.new() to init
  defp drain_queue(s), do: s  # pop from s.queue while tokens > 0; GenServer.reply(from, safe(fun))
end
```

- In production prefer battle-tested libs (e.g. token-bucket via `: hammer` / `:ex_rated` — verify current maintenance) or upstream limits (API client config); hand-roll only for simple internal flows.
- ⚠️ A limiter GenServer serializes callers — keep the token grant O(1); never hold the queue through slow work; per-host limiters keyed by hostname beat one global one.
- Distributed rate limits live in the DB/Redis, not BEAM memory — multiple nodes don't share a GenServer counter.

## Caching sketch

```elixir
# Read-mostly, hot on every call: :persistent_term (see ets-and-persistent-term reference)
:persistent_term.put({MyApp, :feature_flags}, %{dark_mode: true})
:persistent_term.get({MyApp, :feature_flags}, %{})

# Larger/keyed: ETS with read_concurrency, public read, single writer
:ets.new(:cache, [:named_table, :set, :public, read_concurrency: true])
:ets.insert(:cache, {key, value, expire_at})
defp fresh?( {_k, _v, expire_at}), do: System.system_time(:millisecond) < expire_at
```

- Decision order: per-request memo → ETS cache (keyed, TTL) → `:persistent_term` (tiny, read-hot, rarely-changing) → external (Redis) when multi-node consistency matters.
- ⚠️ ETS `:public` tables let any process corrupt data — accept only through a writer API if integrity matters; ⚠️ unbounded caches leak memory — always pair with TTL or LRU eviction (see ets-and-persistent-term reference for the full treatment).
- Compute-then-insert races are usually fine for caches; when not, use `:ets.update_counter` or a single writer process.

## IEx console one-liners

| Command | Does |
|---|---|
| `recompile()` | Recompiles the Mix project inside IEx (pick fresh code without restart) |
| `flush()` | Drains the shell's mailbox (after `send`-ing yourself, stale messages) |
| `h Mod.f/1` | Docs for a function; `h Mod` for module |
| `i term` | Type/implementation info (`i :ok`, `i map`, `i "bin"`) |
| `v()` / `v(3)` | Last result / result from history line 3 |
| `open MyApp.Mod` / `open MyApp.f/1` | Jumps to (prints) source in editor |
| `break! MyApp.f/1` | Sets a breakpoint; `breaks()` lists, `breaks()` then `continue` |
| `whereami()` | Current file:line (post-break) |
| `c "lib/foo.ex"` | Compiles a file ad hoc; `r MyApp.Mod` recompiles one module |
| `ls`, `pwd`, `cd` | Filesystem conveniences |
| `respawn()` | Fresh IEx evaluator (recover from a wedged shell state) |
| `continue` | Resume after `IEx.pry`/breakpoint |
| `dbg` in IEx | Steps/pauses on pipe values — pair with `continue` |

- Start with `iex -S mix` (project context) or `iex --dbg prompt` (richer dbg UI — verify flag on your toolchain).
- Inspecting big terms: `inspect(x, pretty: true, limit: 10, printable_limit: 200)` — keeps a 50k-element list from flooding the shell.
- Prod shells: `remsh`/`:observer.start()` remote — never `eval` user input there; exit with `Ctrl+\` (hard) not `Ctrl+C` twice by habit in prod (kills the node? — no, Ctrl+C,C kills *your* shell; verify your release's remote conventions).

## Common tasks → approach index

| Task | Approach |
|---|---|
| Read huge log/CSV | `File.stream!` + Stream pipeline + `Stream.run` |
| Parse JSON from API | `JSON.decode!/Jason.decode!` → map with string keys → struct conversion at boundary |
| "Now + 30 days" | `DateTime.shift(now, days: 30)` (never `add` for day+ units) |
| Group by key | `Enum.group_by(list, &key, &value)` |
| Count occurrences | `Enum.frequencies` / `frequencies_by` |
| Batch process 10k items | `Task.async_stream(..., max_concurrency: N)` + handle `{:exit, _}` |
| Options for my function | `opts \\ []` + `Keyword.validate!/2` |
| Wrap vendor error | `rescue` → own error struct, `__STACKTRACE__` logged once |
| Call external command | `System.cmd(prog, args, cd:, env:, stderr_to_stdout: true)` |
| Retry flaky HTTP call | GenServer `send_after` + exponential backoff w/ jitter (or lib) |
| Rate-limit outbound calls | Token-bucket GenServer per host / established lib |
| Cache config read | `:persistent_term`; keyed data → ETS `read_concurrency` |
| Required env var | `System.fetch_env!` (or `fetch_env` + raise) at boot, parse to typed value |
| One-off data script | `Mix.install` in `.exs` |
| Log w/ context | `Logger.info(msg, key: val)` + `Logger.metadata` per request |
| Debug a pipe | `|> dbg()` / `IO.inspect(label:)`, strip before commit |
| Deep-map access | `get_in` + `Access` (maps only — not structs) |
| Deduplicate | `MapSet.new` or `Enum.uniq_by(&key)` |
| Multi-key sort | `Enum.sort_by(&{a, b}, direction)` |
| Delay/timeout work | `Process.send_after` in processes; `Task` `timeout:` opt; never `Process.sleep` in request paths |
