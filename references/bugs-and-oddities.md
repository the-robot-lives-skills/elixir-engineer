# Gotchas: Bugs & Oddities

> Compendium of Elixir/BEAM surprises — each item: the surprise, why it happens, the rule to remember.
> Read when: code behaves differently than it reads, a test fails only sometimes, a doctest or equality check inexplicably fails, or before writing tricky numeric/string/process code.

Format per item: **Surprise** → ❌ trap, **Why**, **Rule** → ✅. Marked `(verify)` where behavior may be version-dependent (as of 2026-09).

## Language & literals

### 1. `and`/`or` vs `&&`/`||`
**Surprise:** ❌ `nil and x` raises `ArgumentError`; `nil && x` returns nil.
**Why:** `and`/`or` require real booleans (argue in guards, short-circuit strictly); `&&`/`||` use truthiness (only `nil`/`false` falsy) and return an operand, not a boolean.
**Rule:** ✅ `and`/`or` for boolean logic (esp. in `when`); `&&`/`||` for truthy-chaining. Never mix assumptions about return values.

### 2. `rem` sign follows the dividend
**Surprise:** ❌ `rem(-7, 2)` → `-1`, not `1`.
**Why:** remainder takes the sign of the left operand (C-style), unlike Euclidean mod.
**Rule:** ✅ need non-negative modulo? `Integer.mod(-7, 2)` → `1` or `rem(a, b) |> abs()` with care for negative b.

### 3. `div` truncates toward zero
**Surprise:** ❌ `div(-7, 2)` → `-3`, not `-4` (floor division).
**Why:** `div/2` is truncating integer division; `1/2` returns a float (`0.5`) — different operators, different results.
**Rule:** ✅ `div` truncates; `/` always floats. Never assume floor behavior for negatives.

### 4. Float equality with `===`
**Surprise:** ❌ `1 === 1.0` → `false` but `1 == 1.0` → `true`.
**Why:** `==` coerces across number types; `===` doesn't.
**Rule:** ✅ use `===` in tests/guards when int-vs-float distinction matters; beware maps holding `1` vs `1.0` keys (item 10).

### 5. Float inspect e-notation breaks doctests
**Surprise:** ❌ doctest expects `100000000.0`, actual output prints `1.0e8`.
**Why:** `inspect`/doctest output for floats uses the shortest round-trip representation, which switches to exponent notation for large/small magnitudes — the literal you wrote and the printed literal differ.
**Rule:** ✅ in doctests, paste the ACTUAL output from running it; don't hand-write float expectations. ⚠️ Same class: `0.30000000000000004`-style artifacts.

```elixir
iex> 100_000_000.0 * 1.0
1.0e8          # ← doctest MUST read "1.0e8", not "100000000.0"
iex> 0.1 + 0.2
0.30000000000000004
```

### 6. `''` vs `""` — the charlist trap
**Surprise:** ❌ `'hello'` is a charlist (`[104, 101, ...]`); `String.length('hello')` raises `FunctionClauseError`.
**Why:** single quotes are Erlang-flavored charlists (lists of codepoints); only double quotes are UTF-8 binaries.
**Rule:** ✅ strings in Elixir code are always `""` (or `~c` sigil for charlists made explicit: `~c"hello"`). Charlists appear in Erlang interop and some configs — convert deliberately, don't pattern-match on them as strings.

### 7. `~s` interpolates, `~S` doesn't
**Surprise:** ❌ `~S(a #{b})` → `"a \#{b}"` literal; `~s` builds the value.
**Why:** sigil case controls interpolation/escaping (`~S` = raw).
**Rule:** ✅ `~S` for regexes/paths/backslash-heavy content; `~s` when you want interpolation. Same convention for `~w`/`~W`.

### 8. Keyword list duplicate keys
**Surprise:** ❌ `[a: 1, a: 2][:a]` → `1` (first wins) but `Enum.into(kw, %{})` keeps `2` (last wins).
**Why:** keyword lists allow repeated keys; `Access`/`Keyword.get` take the first occurrence, conversion to a map keeps the last.
**Rule:** ✅ never treat keyword lists as unique-key maps; when order-independence matters, convert once and explicitly.

```elixir
kw = [retries: 3, retries: 5]
kw[:retries]          # => 3
Keyword.get_values(kw, :retries)   # => [3, 5]
Enum.into(kw, %{})    # => %{retries: 5}
```

### 9. Map key ordering is arbitrary — sorted print lies
**Surprise:** ❌ `%{b: 1, a: 2}` prints as `%{a: 2, b: 1}`; but larger/mixed-key maps print in arbitrary (hash) order, sometimes differing run-to-run.
**Why:** small maps with atom keys are order-preserving-ish (sorted up to 32 keys, verify current threshold); big maps use hashed ordering.
**Rule:** ✅ never rely on map iteration order. ⚠️ Test snapshots comparing printed maps can flake on key order for large maps — compare with `==` (order-independent) instead.

### 10. Map key `==` vs `===` (int/float keys)
**Surprise:** ❌ `%{1 => :a} == %{1.0 => :a}` → `true`; `Map.get(%{1 => :a}, 1.0)` → `:a`; but `fn %{1.0 => _} -> :m end.(%{1 => :a})` does NOT match.
**Why:** map equality/lookup use `==` semantics; pattern matching on map keys uses exact (`===`-like) matching for numbers.
**Rule:** ✅ normalize numeric map keys (always int or always float) before matching; don't mix.

## Strings & binaries

### 11. `String.length` counts graphemes; `byte_size` counts bytes
**Surprise:** ❌ `String.length("é")` → `1`; `byte_size("é")` → `2`.
**Why:** grapheme clusters vs UTF-8 bytes vs codepoints are three different counts.
**Rule:** ✅ `byte_size` for wire/size concerns; `String.length` only when human-visible length matters (it's also slower — verify hot paths).

### 12. Composed vs decomposed Unicode (NFC/NFD)
**Surprise:** ❌ `"é"` written two ways (U+00E9 vs `e`+U+0301) are `==` false, `byte_size` different — same-looking strings fail equality, DB unique constraints, and joins.
**Why:** Unicode allows both forms; macOS/other producers emit NFD.
**Rule:** ✅ compare with `String.equivalent?/2` or normalize (`:unicode` module helpers / String.normalize where available — verify) before hashing, deduping, or indexing user text.

```elixir
a = "é"                     # U+00E9, 2 bytes
b = <<101, 204, 129>>       # "e" + combining acute, 3 bytes
a == b                      # false
String.equivalent?(a, b)    # true
String.byteslice(a, 0)      # 195 — byte-level access sees the encoding, not the letter
```

### 13. Binary pattern size units: bits vs bytes, `::utf8`
**Surprise:** ❌ `<<x, rest::binary>>` — x takes ONE BYTE; `<<x::size(3), rest::binary>>` raises (non-byte-aligned `::binary` must be last or sized).
**Why:** integer segments default to 8 bits (unit: byte); `::binary` is the remainder; `::utf8` decodes one full codepoint.
**Rule:** ✅ be explicit: `<<len::size(16), payload::binary-size(len)>>`; use `::utf8` to walk codepoints; remember `::binary` without size must be last.

```elixir
def decode(<<len::unsigned-integer-size(16), payload::binary-size(len), rest::binary>>) do
  {payload, rest}   # explicit sizes; rest aligned or the clause doesn't match
end
def first_codepoint(<<cp::utf8, _::binary>>), do: cp   # one FULL codepoint, not one byte
```

### 14. iodata vs binary
**Surprise:** ❌ passing iodata (list of segments) to a function expecting a binary raises; `:erlang.list_to_binary/1` rejects nested-improper/integer edge cases differently than `IO.iodata_to_binary/1`.
**Why:** many APIs accept iodata (appends are cheap), but callers must flatten for pattern matching/byte ops.
**Rule:** ✅ `IO.iodata_to_binary/1` to flatten; `IO.chardata_to_string/1` when codepoints may be present; build output as iodata, convert at the boundary.

### 15. Improper list display
**Surprise:** ❌ `[1, 2 | 3]` prints exactly like that, but `length/1` raises `ArgumentError` and Enum raises.
**Why:** the `|` tail cell points at a non-list; such values sneak in from bad recursion accumulators.
**Rule:** ✅ if you see the `[a | b]` print in output where b isn't a list, hunt the recursion/accumulator that built it.

### 16. `?a` char literals
**Surprise:** ❌ `?a` is the integer `97` — `?a + "bc"` style mixing raises; `?é` is the codepoint 233, not its UTF-8 bytes.
**Why:** `?x` is sugar for the codepoint integer.
**Rule:** ✅ fine in guards/patterns for single chars (`<<c>> when c == ?a`); don't confuse with strings.

### 17. Heredoc indentation follows the CLOSING quotes
**Surprise:** ❌ indenting the closing `"""` differently than body lines changes (strips) leading whitespace of every line — SQL/YAML built with heredocs silently malformed.
**Why:** the heredoc strips based on the closing delimiter's indentation.
**Rule:** ✅ align body and closing delimiter; ⚠️ interpolation and escapes are active inside plain heredocs (use `~S'''`-style raw sigil heredocs when not wanted).

```elixir
sql = """
    SELECT *
      FROM users
   WHERE id = $1
    """   # ← the CLOSING delimiter's 4-space indent sets what is stripped from every line
```

## Compile-time & macros

### 18. Module attributes are evaluated once — at compile time
**Surprise:** ❌ `@now DateTime.utc_now()` then using `@now` — value frozen at compile time, identical across all calls and restarts until recompile.
**Why:** attributes are compile-time constants baked into the module.
**Rule:** ✅ runtime values belong in runtime storage (app env read at call time, GenServer state, `:persistent_term`). ⚠️ This is why "works in dev, stale in prod" config bugs happen (see 23).

```elixir
@cookie System.get_env("SECRET")    # baked from the BUILD machine's env — empty in prod
def cookie, do: @cookie             # every caller gets the build-time value
```

### 19. Default args + multiple clauses need a clauseless head
**Surprise:** ❌ `def f(a, b \\ 1)` followed by `def f(a, b) when is_integer(b)` → compile warning/error about defaults with multiple clauses.
**Why:** defaults are compiled into generated heads; they must be declared in a separate head with no body, exactly once.
**Rule:** ✅ `def f(a, b \\ 1)` (head only), then each clause as `def f(a, b) ...`.

### 20. Capture `&` binds values now; imports affect resolution
**Surprise:** ❌ `x = 1; f = &(&1 + x); x = 2; f.(1)` → `2` (x captured by value at capture time). Also `&fun/2` resolves against imports/aliases visible AT THE CAPTURE SITE.
**Why:** captures close over current bindings and current lexical scope.
**Rule:** ✅ don't expect captures to see later rebinding or scope changes; be deliberate with imports when captures resolve.

```elixir
x = 10
double = &(&1 * x)     # x's CURRENT value (10) is baked in here
x = 2                  # rebinding has no effect on the capture
double.(3)             # => 30, not 6
```

### 21. `cond` uses truthiness — and needs a matching clause
**Surprise:** ❌ `cond do x -> :ok end` with `x = 0` matches (0 is truthy); with `x = nil` → `CondClauseError` (no clause matched).
**Why:** `cond` selects the first clause whose value is neither `nil` nor `false`; nothing matching is a raised error, not a fall-through.
**Rule:** ✅ write an explicit `true ->` catch-all when fall-through is acceptable; don't confuse cond truthiness with `case` exact-match or `and` strictness.

### 22. `with` `<-` fall-through returns the unmatched value silently
**Surprise:** ❌ `with {:ok, x} <- fetch() do x end` — when `fetch()` returns `:error`, the whole `with` evaluates to `:error` with no error raised and no log.
**Why:** without an `else`, a failed pattern is just the result of the expression.
**Rule:** ✅ always add `else` (or match the result) for `with` used in anything non-trivial; ⚠️ silent fall-through is a top source of "where did my error go" bugs.

⚠️ The inverse trap: an `else` that doesn't cover every failure shape raises `WithClauseError` from the `else` itself. Add a final `other -> {:error, other}` catch-all when inputs aren't fully known.

### 23. `Application.compile_env` bakes values at compile time
**Surprise:** ❌ `@mode Application.compile_env(:app, :mode)` — changing runtime env or restarting with new config has no effect on this module.
**Why:** `compile_env` reads at compile time (with change tracking for recompile); only `Application.get_env/fetch_env` reads at runtime.
**Rule:** ✅ runtime-tunable config must be read at call time (or better, injected). Prefer explicit injection over either — because env reads hide dependencies.

⚠️ Same family: `config/config.exs` (and imports) is evaluated at BUILD time — `System.get_env/1` there bakes the build machine's env. Boot-time env expansion belongs in `runtime.exs` (`:system`-style via `System.get_env` there, or `{:system, var, default}` tuples supported by some libs — verify per lib).

### 24. Macro hygiene: variables don't leak; escape runtime terms
**Surprise:** ❌ macro body referencing caller's `x` grabs the wrong binding or fails; injecting a runtime value without `Macro.escape/1` builds invalid AST.
**Why:** hygiene isolates macro and caller variables; AST needs AST, not values.
**Rule:** ✅ `var!(x)` to deliberately touch caller vars; `Macro.escape/1` for runtime terms; `unquote` only inside `quote`.

### 25. `__ENV__`/`__CALLER__` scope
**Surprise:** ❌ `__CALLER__` is only meaningful inside macros; `__ENV__` in a module body reflects compile-time env (aliases/imports at that point), not runtime state.
**Why:** they expose the lexical compilation context.
**Rule:** ✅ use for DSLs (`__ENV__.file/line` in errors); never as a runtime-config mechanism (see 18/23).

### 26. `@impl` enables compiler callback checks
**Surprise:** ❌ a typo'd callback (`handle_cal`) without `@impl` compiles silently as a plain function and the behavior silently misbehaves (missing callback → default or crash later).
**Why:** `@impl true` (or `@impl BehaviourName`) makes the compiler verify the next function is a real callback of the behaviour.
**Rule:** ✅ use `@impl` on every callback implementation — it converts silent bugs into compile errors/warnings and documents intent.

### 27. `raise "string"` raises `RuntimeError`
**Surprise:** ❌ `rescue RuntimeError` catches your generic raises; catching `e -> ... rescue e in ArgumentError` misses them.
**Why:** a bare string argument to `raise` constructs `RuntimeError` with that message.
**Rule:** ✅ define/raise specific exceptions for anything a caller may want to catch; keep `raise "..."` for truly impossible states.

### 28. `throw` crossing library boundaries
**Surprise:** ❌ catching `catch, x` around library calls can capture throws used INTERNALLY by Enum/ExUnit-style machinery; your own thrown values escape to a `try` you don't control.
**Why:** throw has no type/channel — it's a single global channel.
**Rule:** ✅ `throw/catch` only within one tightly-scoped construct you own (e.g. early-exit in your own comprehension helper); use tagged tuples/exceptions across layers.

### 29. `Protocol.UndefinedError` on nil
**Surprise:** ❌ `Enum.map(nil, f)` / `String.length(nil)` raise `Protocol.UndefinedError` instead of a friendly "nil" message pointing at your bug.
**Why:** protocols have no nil implementation; the error lists the value but the *cause* is upstream.
**Rule:** ✅ when you see it, walk backwards to find where nil was produced (missing row, absent key) rather than defending at the call site. Same family: `hd([])`/`tl([])` raise `ArgumentError`; `Enum.max([])`/`Enum.min([])` raise `Enum.EmptyError`; `List.first([])`/`Enum.at(list, i)` return nil — know which family each function is in.

### 30. Tail calls erase stack frames
**Surprise:** ❌ a stacktrace inside a 10_000-iteration recursive loop shows one frame, not the recursion.
**Why:** last-call optimization runs loops in constant stack; intermediate frames don't exist.
**Rule:** ✅ don't conclude "not called" from a missing frame; for debuggable recursion in dev, a body-recursive variant preserves frames (see debugging-troubleshooting §4).

## Processes & OTP

### 31. `GenServer.call` default timeout is 5s
**Surprise:** ❌ a slow handler → caller crashes with `{:timeout, {GenServer, :call, [...]}}` after exactly 5s, even though the server eventually finishes.
**Why:** the default `timeout` arg is 5000ms; on timeout the caller EXITS (uncaught unless trapped/rescued — in a Task, the task dies).
**Rule:** ✅ size timeouts consciously; if 5s is routinely tight, the design (or the server's mailbox) is the problem, not the constant.

### 31b. Wrong `handle_call` return crashes with "bad return value"
**Surprise:** ❌ `def handle_call(:get, _from, state), do: {:ok, state}` — crash: `bad return value: {:ok, %{...}}`.
**Why:** handlers must return `{:reply, reply, state}`-shaped tuples (or `{:noreply, ...}` etc.); returning an ordinary tagged value — muscle memory from other callbacks or Task-style code — is a protocol violation, raised at runtime, not compile time.
**Rule:** ✅ same discipline for `handle_cast`/`handle_info` (`{:noreply, state}`); the compiler will not save you here (verify: Dialyzer/typing tools can, when wired up).

### 32. `:infinity` call timeout hangs forever
**Surprise:** ❌ `GenServer.call(pid, req, :infinity)` on a deadlocked server hangs the caller and its whole call chain — permanently, silently.
**Why:** no timeout means no safety net; the wait survives everything except process death.
**Rule:** ✅ reserve `:infinity` for calls into processes you fully control and can prove can't stall; prefer generous-but-finite numbers with monitoring.

### 33. ETS `:ordered_set` costs ~2x memory of `:set`
**Surprise:** ❌ switching a big table to `:ordered_set` doubles memory and slows inserts.
**Why:** ordered tables maintain an additional balanced-tree structure per row.
**Rule:** ✅ pay for ordering only when you need ordered traversal/range queries; `match_object` on `:set` + external sort may be cheaper (verify with your data size).

### 34. ETS has no multi-operation transactions
**Surprise:** ❌ two `:ets.insert`s are not atomic together; a reader between them sees half the update.
**Why:** ETS ops are individually atomic and isolated, but there is no cross-op/cross-table transaction.
**Rule:** ✅ serialize writers through the owner process, use `:ets.safe_fixtable` for consistent traversals, or keep truly transactional data in the DB.

⚠️ Two more ETS shape traps: `:ets.lookup(:t, key)` returns a LIST of matching tuples (`[{key, val}]`), not the value — pipe through `hd/1` or use `:ets.lookup_element/3` (which raises on absence). And on `:bag`/`:duplicate_bag` tables, `:ets.insert/2` REPLACES all existing tuples with the same key — appending requires read-modify-insert.

### 35. `:persistent_term` writes cause a global scan pause
**Surprise:** ❌ updating a large `:persistent_term` stalls ALL schedulers/ processes briefly (GC-scan of the term), proportional to term size.
**Why:** writes invalidate a globally-shared term; the VM must rescan heaps that reference it.
**Rule:** ✅ store config-like, rarely-changing values; put per-request data anywhere else. Reads are O(1) and cheap — writes are the cost.

### 36. refc binaries are shared — and pin memory
**Surprise:** ❌ keeping a small slice of a large binary keeps the WHOLE parent alive in memory.
**Why:** binaries >64 bytes live off-heap, refcounted, shared by reference; sub-binaries point into them.
**Rule:** ✅ `:binary.copy/1` slices you intend to keep long-term; watch `:recon.bin_leak/1` for processes holding giant parents (see debugging-troubleshooting §14).

### 37. `Process.monitor` DOWN-race — demonitor with `[:flush]`
**Surprise:** ❌ demonitor then `receive` → the `{:DOWN, ...}` already enqueued sits in the inbox and crashes an unprepared `handle_info`.
**Why:** monitors are async; DOWN can arrive any time between monitor and demonitor.
**Rule:** ✅ `Process.demonitor(ref, [:flush])` to drop a pending DOWN; ensure `handle_info` handles `{:DOWN, _, _, _, _}` or you crash on stray monitors.

```elixir
ref = Process.monitor(pid)
...
send(pid, :stop)
receive do
  {:DOWN, ^ref, _, _, _} -> :ok
after
  5_000 -> Process.demonitor(ref, [:flush]); :timeout   # flush: no stray DOWN later
end
```

### 38. Exit signals cascade unless trapped
**Surprise:** ❌ a linked process dying with an abnormal reason kills every linked process in turn (each forwarding the exit), unless each traps.
**Why:** links propagate exits by default; only reason `:normal` is ignored by non-trapping links.
**Rule:** ✅ supervision exists for this — let supervisors own lifecycle; trap exits only in processes that genuinely manage children manually; ⚠️ a trapping process that ignores `{:EXIT, ...}` messages will crash on them via handle_info gaps instead.

### 39. `:timer.send_after` is the legacy path
**Surprise:** ❌ high-volume `:timer.send_after/3` funnels through the `:timer` server process — contention and overhead.
**Why:** the `:timer` module's server serializes timer management; `:erlang.send_after/3` is a direct BIF on the VM timer wheel.
**Rule:** ✅ use `:erlang.send_after/3` (and `:erlang.start_timer/3`) everywhere in prod code. (Verify per-OTP: the timer server has improved, but the BIF remains the right default.)

### 40. `:timer.sleep` blocks the process
**Surprise:** ❌ `:timer.sleep(5_000)` in a GenServer handler freezes the server for 5s (mailbox untouched, callers queueing).
**Why:** it is a genuine blocking sleep of that process (receive with timeout under the hood).
**Rule:** ✅ for "do X later": `:erlang.send_after/3` + `handle_info`; for pacing retries: backoff + timer, not sleep loops.

### 41. Selective receive scans the mailbox
**Surprise:** ❌ `receive do {:reply, ref, _} -> ... end` over a 50k-message inbox scans from the head for EVERY message — O(n²) total.
**Why:** selective receive has no index; each attempt walks the queue.
**Rule:** ✅ use refs (make receive clauses match only your message — the ref usually does that), keep mailboxes short, drain-then-process patterns; GenServers should never accumulate mailboxes (see debugging-troubleshooting §14).

```elixir
ref = make_ref()
send(server, {:query, ref, self()})
receive do
  {:answer, ^ref, val} -> val     # ^ref pins THIS exchange; older messages skip fast
after
  5_000 -> :timeout
end
```

### 42. Unhandled `handle_info` crashes the GenServer
**Surprise:** ❌ a stray message (`:ssl_closed`, a monitor DOWN, a late timeout) crashes a GenServer that defined only call/cast clauses.
**Why:** unmatched messages hit `handle_info`, whose default impl raises.
**Rule:** ✅ every GenServer that monitors, timers, or receives anything should have a catch-all `handle_info(msg, state)` that logs-and-continues (deliberately, not silently).

## Data & Ecto

### 43. `:utc_datetime` truncates to seconds
**Surprise:** ❌ casting a `DateTime` with microseconds into `:utc_datetime` silently drops them; two distinct timestamps compare equal.
**Why:** the type's precision is seconds by design.
**Rule:** ✅ use `:utc_datetime_usec` (and `:naive_datetime_usec` where naive is truly intended) when sub-second matters. ⚠️ Distinct-event timestamps (`DateTime.utc_now()` per item) can COLLIDE at second precision under load — ordering and idempotency logic built on them breaks nondeterministically.

### 44. `fragment` interpolation is injection
**Surprise:** ❌ `fragment("... = '" <> input <> "'")` executes arbitrary SQL.
**Why:** fragments splice strings into the query verbatim.
**Rule:** ✅ pin values: `fragment("? = ?", column, ^input)`; audit every `fragment` and `Repo.query` for the pinned-placeholder pattern.

### 45. Concurrent index requires disabling the DDL transaction
**Surprise:** ❌ `create index(..., concurrently: true)` alone fails/behaves as a plain index because the migration runs inside a transaction.
**Why:** CREATE INDEX CONCURRENTLY cannot run in a transaction.
**Rule:** ✅ `@disable_ddl_transaction true` (and typically `@disable_migration_lock true`) in that migration module; verify against your Ecto version's docs.

### 46. Jason `keys: :atoms` creates unbounded atoms
**Surprise:** ❌ decoding attacker-supplied JSON with `keys: :atoms` grows the atom table per unique key — eventual `system_limit` crash (and atoms are never GC'd).
**Why:** the option is literally `String.to_atom` per key.
**Rule:** ✅ keep string keys and access with `Map.get(payload, "key")`, or `to_existing_atom` over a known set; reserve `:atoms` for trusted, fixed schemas.

### 47. String keys vs atom keys in decoded data
**Surprise:** ❌ `%{"name" => n}` doesn't match `%{name: n}`; `payload.name` raises KeyError/UndefinedError on JSON maps.
**Why:** external formats decode to string-keyed maps; Elixir literals are atom-keyed.
**Rule:** ✅ normalize once at the boundary (explicit mapping into structs) — don't scatter `Map.get(x, "string")` deep in business logic.

## Tooling & tests

### 48. `mix test` order is randomized by seed
**Surprise:** ❌ suite fails in CI, passes locally — or vice versa; rerunning "fixes" it.
**Why:** Mix randomizes test order (default seed per run, printed in output) to surface inter-test dependencies.
**Rule:** ✅ reproduce with the printed seed: `mix test --seed <seed>`; `--seed 0` restores file order. A seed-dependent failure = hidden shared state (see anti-patterns, testing section).

```console
$ mix test
Randomized with seed 421789      # ← copy this exact number to reproduce a flake
$ mix test --seed 421789         # same order as the failing run
$ mix test --seed 0              # deterministic file order (debugging only)
```

### 49. Doctests pin exact inspect output
**Surprise:** ❌ doctest fails because the actual output prints a charlist, an e-notation float, or different key order — the code is correct.
**Why:** doctests compare printed representation, not values.
**Rule:** ✅ paste real REPL output into the doc; prefer `iex> ... |> inspect()`-friendly examples (maps with atom keys, ints).

### 50. `_` never binds; `_x` binds silently
**Surprise:** ❌ `fn _ -> ... end` can't reference the argument later even "just for debugging"; `_x` CAN be referenced but suppresses the unused-variable warning.
**Why:** `_` is a non-binding pattern; underscore-prefixed names are real bindings with warnings muted.
**Rule:** ✅ `_` for genuinely ignored; `_x` only when you intend to use it in a branch (e.g. rescue/guard fallback) — and expect readers to question it.

### 51. `inspect` truncates by default — debug output lies
**Surprise:** ❌ `IO.inspect(huge_map)` shows `...` and you conclude a key is absent.
**Why:** `Inspect.Opts` defaults: `limit: 50` collection elements, `printable_limit: 4096` chars; strings/binaries get elided too.
**Rule:** ✅ `inspect(x, limit: :infinity, printable_limit: :infinity)` when auditing structure (careful on big terms); in IEx: `IEx.configure(inspect: [limit: :infinity])`.

### 52. GenServer `terminate/2` is not guaranteed
**Surprise:** ❌ cleanup written in `terminate/2` never runs on abnormal exits, restart-intensity kills, node shutdown, or `:erlang.exit(pid, :kill)`.
**Why:** terminate runs only on ordinary `:stop` exits from within, or trapped exits (incl. supervisor shutdown when trapping); brutal paths skip it entirely.
**Rule:** ✅ invariant-preserving cleanup must live in monitors on the OTHER side (a parent/partner `{:DOWN, ...}` handler) or in storage-level TTLs — design as if terminate never runs.

### 53. `Task.async` links the caller
**Surprise:** ❌ `task = Task.async(fn -> flaky() end)` and NOT awaiting → when the task crashes, the CALLER dies too (`Task exit`), possibly much later and far away.
**Why:** `async/1` links and monitors; an unawaited task still propagates its exit through the link.
**Rule:** ✅ `Task.Supervisor.async_nolink/2` for results-without-coupling, or `Task.Supervisor.start_child/2` for true fire-and-forget; await with a timeout and handle the exit.

### 54. `Enum.zip` truncates to the shortest list
**Surprise:** ❌ zipping `[1,2,3]` with `[:a]` silently drops `2` and `3` — mismatched data disappears without an error.
**Why:** zip stops when any input is exhausted.
**Rule:** ✅ when list lengths encode meaning, assert equality first (`length/2` compare) or zip with a padding stream; treat silent truncation as data loss, not convenience.

### 55. `Integer.parse/1` parses prefixes; `String.to_integer/1` raises
**Surprise:** ❌ `Integer.parse("42abc")` → `{42, "abc"}` (silently ignores the tail); `String.to_integer("42abc")` raises; both fail differently on `""` and unicode digits.
**Why:** `parse/1` is lenient-and-partial (returns `:error` on no leading int), `to_integer/1` is strict-or-crash.
**Rule:** ✅ validate with a changeset/regex first; use `parse/1` + pattern-match `{:ok, ""}` remainder when the whole string must be numeric.

## Quick-strike appendix — related one-liners

Each: surprise → rule. All same spirit as the items above.

- `1 <<< 3`, `x ||| y` are undefined until you `import Bitwise` — the operators are macros, not kernel.
- `1/0` raises `ArithmeticError` — no infinities/NaN on the BEAM; guard divisions by zero explicitly.
- `1 < :a` and `:a < "x"` are both `true` — term ordering (number < atom < reference < fun < port < pid < tuple < map < list < binary). Sorting mixed-type collections "works" and lies; sort homogeneous types only.
- `"Z" < "a"` is `true` — `<` on strings is codepoint order, not locale collation; use a collation-aware path for user-facing sorting (verify library choice per app).
- `Enum.map(%{a: 1}, fn {k, v} -> {k, v + 1} end)` returns a LIST of tuples, not a map — use `Map.new`/`:into` for map-shaped results.
- `map.missing` raises `KeyError`; `map[:missing]` returns nil; `Map.fetch` returns `:error`; `Map.fetch!` raises — pick per "absence is a bug" vs "absence is data". Bracket access does not work on plain structs (they don't implement Access).
- `get_in(user, [:profile, :address])` returns nil silently at the first nil hop — fine for reads, dangerous when absence should surface; `Access.key!/2` or explicit matches for must-exist paths.
- `length(list) == 0` walks the whole list (O(n)) — match `[]` or use `Enum.empty?/1` where clearer; `length/1` in guards on hot paths shows up in profiles.
- Logger metadata is per-process and NOT inherited — a `Task.async` inside a request has empty metadata; pass ids explicitly and re-set `Logger.metadata/1` in the task.
- `term_to_binary` of anonymous funs is not portable across OTP versions/code versions (lambda terms embed module + version info) — send data, not closures; (verify specifics for your upgrade path).
- `match?({:ok, _}, res)` evaluates without binding — trying to use variables from `match?` fails; it's a predicate, not a match.
- Regex literals (`~r/.../`) compile at compile time in module bodies; `Regex.run("pattern-string", s)`-style dynamic patterns recompile per call — hoist or precompile hot patterns (verify per Elixir version).
- `defstruct` field defaults are evaluated once at compile time — a default like `DateTime.utc_now()` freezes; use `struct()`/init-time assignment instead.
- `assert raised` classes: `ExUnit` assertions themselves use `raise`/`throw` machinery — catching broadly around assertions breaks the test framework's own signaling (see item 28).
