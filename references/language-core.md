# Core Language for Working Engineers

> Elixir language mechanics an experienced engineer must have exactly right: types, matching, control flow, modules, error contracts, and the functional design patterns that separate idiomatic Elixir from translated Ruby.

> Read when: writing or reviewing non-trivial Elixir code; choosing between map/struct/keyword-list/tuple; deciding case vs `with` vs multi-clause; deciding exceptions vs `{:error, _}`; reasoning about Enum vs Stream, binaries/iodata, or compile-time attributes; designing new module APIs.

## Data types and literals

| Type | Literal | Notes |
|---|---|---|
| Integer | `42`, `1_000_000`, `0x1F`, `0o777`, `0b1010` | Arbitrary precision. No overflow. |
| Float | `3.14`, `1.0e-3` | 64-bit IEEE 754 only. There is no decimal literal. |
| Atom | `:ok`, `:"with spaces"`, `Elixir.String` | Not GC'd until VM shutdown; do not create from user input (`String.to_existing_atom/1`). |
| String (binary) | `"hi"` | UTF-8 encoded binaries. Immutable. |
| Charlist | `'hi'` | List of codepoints. Erlang-interop only — see below. |
| Tuple | `{:ok, 1}` | Fixed size, constant-time element access, O(n) update (copy). |
| List | `[1, 2, 3]` | Singly linked. Prepend O(1), append O(n). |
| Keyword list | `[timeout: 5_000, retries: 3]` | Atom keys, ordered, duplicate keys allowed. |
| Map | `%{"a" => 1}`, `%{a: 1}` | Unique keys, any term as key. |
| Struct | `%User{name: "x"}` | Named map: compile-time key set, defaults, module identity. |
| Reference/PID/Port | self(), `#PID<0.1.2>` | Compare with `==`/`===`; never stringify for storage. |
| Function | `fn x -> x end`, `&Mod.f/1` | First-class values. |

### Atoms vs strings vs charlists — ⚠️

| | Atom `:ok` | String `"ok"` | Charlist `'ok'` |
|---|---|---|---|
| Memory | Not GC'd, global table | Binary, GC'd | List of ints, heavy per element |
| Pattern match | O(1) | O(n) | O(n) |
| Use | Internal identifiers, states, options | User data, I/O, everything external | Erlang APIs (`:crypto`, ODBC), module code repr |

- ✅ Atoms for fixed vocabulary a developer controls. ❌ Atoms for data that arrives at runtime (`String.to_atom/1` on untrusted input is a memory-exhaustion DoS — the atom table is unbounded and never shrinks).
- ⚠️ `inspect` renders short charlists as quoted charlists: `IO.inspect('abc')` → `'abc'`, and `#{[104, 105]}` in interpolation prints `[104, 105]` — a list of ints leaking into output means somewhere a charlist got in.
- Prefer strings over charlists everywhere except Erlang API calls that demand them.

### Tuples vs lists vs keyword lists vs maps — selection table

| Need | Use | Why |
|---|---|---|
| Fixed-size result shape, esp. ok/error | `{:ok, v}` / `{:error, r}` | Constant-time match, destructure positionally |
| Ordered sequence, unknown length | List | Prepend O(1), pattern-match `[h \| t]` |
| Function options | Keyword list | Self-documenting call sites, defaults via `Keyword.get/3` |
| Lookup by arbitrary key | Map | O(log n) / effective O(1) access, partial pattern matching |
| Named domain entity | Struct | Compile-time keys, protocol dispatch, docs |
| Uniqueness / membership tests | MapSet | `MapSet.member?/2` O(log n) |
| Grouped values by key | Map with list values (`%{k => [v]}`) | `Enum.group_by/3` convention |

⚠️ Tuple vs list access: `elem/2` is O(1); `Enum.at/2` on a list is O(n). Never index into a list in a loop — reduce/map instead.

### Sigils

| Sigil | Produces | Example |
|---|---|---|
| `~s` / `~S` | String / raw string (no `#{}` interpolation, no `\` escapes in `~S`) | `~s(a "quoted" #{x})`, `~S(\n literal)`, |
| `~c` / `~C` | Charlist / raw charlist | `~c(erlang_opt)` |
| `~r` / `~R` | Regex / raw regex (⚠️ `~R` deprecated — verify on your toolchain before using) | `~r/\d+/i` |
| `~w` / `~W` | Word list / raw word list; modifiers `a` (atoms), `s` (strings), `c` (charlists) | `~w(read write)a` → `[:read, :write]` |
| `~D` | Date | `~D[2026-09-02]` |
| `~T` | Time | `~T[08:30:00.001]` |
| `~N` | NaiveDateTime | `~N[2026-09-02 08:30:00]` |
| `~U` | DateTime (UTC, `Z` required) | `~U[2026-09-02 08:30:00Z]` |

- Delimiters: `()`, `[]`, `{}`, `<>`, `||`, `""`, `''`, `//`. Pick one that avoids escaping in the content.
- Custom sigils via `defsigil` when a DSL warrants it; don't invent one-liner sigils for what is a plain function call.

## Pattern matching — deep

```elixir
defmodule Router do
  # Function-head dispatch: clauses tried top to bottom, first match wins.
  def route("GET", ["users", id], _conn) when is_binary(id), do: {:user, id}
  def route("GET", ["users"], _conn), do: :user_index
  def route(_method, _path, _conn), do: {:error, :not_found}  # catch-all LAST
end
```

- `=` is a match, not assignment: `x = 1; 2 = x` raises `MatchError`. Rebinding (`x = 2`) is always allowed.
- Pin `^` asserts the variable already holds that value: `{^user_id, name} = {user_id, "k"}`. Required in `Ecto` queries, `GenServer` reply patterns, map updates.
- Guards narrow clauses: `when is_binary(id) and byte_size(id) > 0`. Only a fixed whitelist of functions is allowed in guards (`is_*`, `elem/2`, `map_size/1`, `byte_size/1`, comparison ops, `not/and/or`, user `defguard`s). Guard failure = clause skipped, not error.
- Underscores: `_` matches and discards; `_reason` still binds (useful when debugging) but suppresses unused warnings.
- Partial map match: `%{status: s} = any_map` succeeds for any map *containing* that key — extra keys ignored. ✅ Use for tolerant parsing. ❌ Same trick does not exist for lists/tuples; list patterns are exact-structure (`[h | t]` matches any list, but `[a, b]` requires exactly 2 elements).
- Same variable twice in one pattern = equality constraint: `fn {k, k} -> :same; {_, _} -> :diff end`.
- Match failure in a function head raises `FunctionClauseError` (with all tried clauses in the message). Match failure in an expression raises `MatchError` with the term.

### Binary pattern matching

```elixir
<<len::unsigned-integer-size(16), payload::binary-size(len), rest::binary>> = frame
<<flag::1, _reserved::7, body::bits>> = header_byte
<<"BEG", r::binary>> = doc          # literal prefix
<<ch::utf8, rest::binary>> = text   # one grapheme-agnostic codepoint
```

- Units: default 8 bits per segment; declare `::size(N)` (bits), `::unit(8)`, or typed forms `::16`, `::float`, `::binary`, `::utf8/utf16/utf32`. Endianness: `big` (default), `little`, `native`.
- A variable bound earlier *in the same pattern* can size a later segment (`payload::binary-size(len)`) — the workhorse of protocol parsing.
- `rest::binary` must come last and match "everything remaining"; without it the pattern pins exact byte length.
- ⚠️ `String.slice/3` is grapheme-based; `:binary.part/3` is byte-offset-based and raises on invalid offsets. Never mix them on user text.
- Comprehensions iterate binaries: `for <<b::8 <- data>>` yields ints; `for <<c::utf8 <- text>>` yields codepoints.

## Control flow policy

| Construct | When | Smell |
|---|---|---|
| Multi-clause `def` | Branching on *shape* tied to domain logic; dispatch others can extend | Deeply nested guards trying to encode data validation |
| `case` | Match one value's shape locally; inline branches | More than ~3 branches or nested cases → extract function |
| `cond` | Boolean conditions on *different* variables (a truth ladder) | Any condition is actually a pattern match → use `case` |
| `if`/`unless` | Single binary decision | `if` chains; ⚠️ `unless` is soft-deprecated — prefer `if not` (as of 2026-09; verify on your toolchain) |
| `with` | Happy-path pipeline where each step can fail | `with x <- f(x) do` — a pattern that always matches, which degrades `with` to `let` |
| Comprehension `for` | Multiple generators/filters, `into:` collection building | Complex body logic → extract function anyway |

- ✅ Return early via clauses. ❌ Nested `case` in `case` — flatten with `with` or multi-clause functions.
- `cond` must match something; no `else` — last-resort clause is `true -> ...`. If nothing matches it raises `CondClauseError` (Elixir 1.13+; earlier: `CaseClauseError` — verify).
- `if` has no implicit value leak: bindings created inside a block are NOT visible after it. Compute the value, don't assign inside:

```elixir
# ❌ label is undefined outside
if ok?, do: label = "yes"
# ✅
label = if ok?, do: "yes", else: "no"
```

### `with` — fall-through gotcha

```elixir
with {:ok, user} <- fetch_user(id),        # non-matching value IS the with-result
     {:ok, profile} <- fetch_profile(user) do
  {:ok, profile}
else
  {:error, %Ecto.NotFoundError{}} = e -> {:error, :unknown_user}  # pattern-match the failure
  other -> other                    # ALWAYS keep a catch-all else, or…
end
```

- ⚠️ If a `<-` pattern does not match and there is **no `else`**, the raw unmatched value is returned as-is — e.g. `fetch_user` returns `:timeout` and it silently flows out of a function whose contract says it returns `{:ok, _} | {:error, _}`.
- ⚠️ With an `else`, a failure value matching none of the else clauses raises `CaseClauseError`. A catch-all `other ->` clause is cheap insurance.
- `<-` also works on bare values: `x <- compute()` always matches; do not use as a plain `=` (readers expect failure handling).

## Modules and functions

```elixir
defmodule Metrics do
  @moduledoc "Aggregation helpers."

  @type t :: %__MODULE__{}
  defstruct [:series]

  @doc "Percentile across `series`."
  @spec percentile(t, number()) :: float()
  def percentile(%__MODULE__{series: s}, p), do: do_percentile(Enum.sort(s), p)

  # private helpers below
  defp do_percentile(sorted, p), do: ...
end
```

- `def`/`defp`, `defmacro`/`defmacrop`, `defguard`/`defguardp` (compile-time-guard helper, usable in `when`), `defdelegate` (thin forwarding, keeps `@doc` flow).
- Calling conventions: `Mod.f(a, b)`; Erlang: `:erlang.term_to_binary(t)`; dynamic: `apply(Mod, :f, [a, b])` (e.g. dispatching on config).
- Anonymous closures capture the *value* a variable had at definition; later rebinding of the outer variable does not affect the closure:

```elixir
x = 1
f = fn -> x end
x = 2
f.()  #=> 1
```

- Same name twice in one `fn` head is an equality match: `fn same, same -> :equal end`.

### Capture syntax

| Form | Meaning |
|---|---|
| `&Mod.f/1` | Fully applied capture of named function, arity fixed |
| `&f/2` | Capture of local `f/2` in current module |
| `&(&1 + 1)` | Anonymous function; `&1`, `&2` positional args |
| `&Mod.f(&1, :opt)` | Partial application (rest of args fixed) |
| `function = & &1.name` | Formatter-normalized shorthand |

⚠️ `&f/1` requires exactly that arity to exist; `&f.()` is invalid — captures of module functions use `Mod.f/1` (no dot), anonymous use `fun.()` (dot required).

### Default arguments vs multiple clauses — conflict

```elixir
# ❌ warning: defaults apply per-clause, definitions with defaults + clauses conflict
def join(list, sep \\ ", "), do: ...
def join(list, _sep) when list == [], do: ""

# ✅ declare a head clause carrying the defaults, then plain clauses
def join(list, sep \\ ", ")
def join([], _sep), do: ""
def join(list, sep), do: Enum.join(list, sep)
```

### Named recursion with accumulators

```elixir
def sum_list(list, acc \\ 0)
def sum_list([], acc), do: acc
def sum_list([h | t], acc), do: sum_list(t, acc + h)   # tail call: constant stack
```

- Tail-recursive with an accumulator is the default for hand-written recursion over flat data.
- Body recursion (non-tail) is correct for trees/nested data — the stack depth equals tree height, which is fine.
- Prefer `Enum.reduce/3` / `Stream` over hand recursion when an existing higher-order function expresses the intent — recursion is for when they don't fit.

## Structs vs maps

```elixir
defmodule Money do
  @enforce_keys [:amount, :currency]
  defstruct amount: nil, currency: :usd
  # @enforce_keys validates at struct-construction time (struct/2, %Money{}), not later updates.
end

%Money{amount: 100, currency: :eur}       # ✅
struct(Money, %{"amount" => 1, "extra" => :ignored})  # extra keys dropped silently ⚠️
%{Money{} | amount: 200}                  # update syntax preserves module identity
```

| | Map | Struct |
|---|---|---|
| Keys | Any, any count | Fixed set, known at compile time |
| Missing key access | `m[:k]` → nil; `m.k` raises KeyError | `.k` allowed if declared; unknown `.k` compile error |
| Pattern matching | Partial (subset) | Module-tagged: `%Money{}` matches only `Money` structs |
| Protocols/derive | No | `@derive Jason.Encoder`, `@derive Inspect`, etc. |
| Access behaviour | Yes | No by default (⚠️ `@derive Access` is discouraged — use explicit `.field`) |

- ✅ Structs for domain concepts, API payloads you own, state machines. ✅ Plain maps for decoded external data (JSON), ad-hoc aggregations.
- ⚠️ `for` into a struct, `Map` functions work on structs (`Map.put/3` loses nothing), but `Map.put(struct, :undefined_key, v)` raises — that's the guardrail, not a bug.

## Protocols vs behaviours

| | Protocol | Behaviour |
|---|---|---|
| Dispatch on | *Data* — the first argument's type at runtime | *Module* — the module passed in implements callbacks |
| Defined by | `defprotocol P` + `defimpl P, for: Type` | `@callback` declarations in a behaviour module |
| Selected by | The value you call with | Configuration, supervision tree, user code |
| Example | `Jason.Encoder`, `Enumerable`, `Inspect` | `GenServer`, `Plug`, your `Storage` adapter |
| Analogy | Multiple dispatch / type classes | Interface implemented by modules |

```elixir
defprotocol Renderable, do: def(render(t))
defimpl Renderable, for: User, do: def(render(u), do: u.name)
defimpl Renderable, for: Money, do: def(render(m), do: Money.to_string(m))

defmodule Storage do
  @callback put(bucket :: binary(), key :: binary(), data :: binary()) :: :ok | {:error, term()}
  @callback get(bucket :: binary(), key :: binary()) :: {:ok, binary()} | {:error, :not_found}
end
defmodule Storage.S3 do
  @behaviour Storage
  @impl Storage
  def put(_b, _k, _d), do: :ok   # @impl verifies the callback contract at compile time
end
```

- Decision: multiple *shapes of data* flow through one function → protocol. Multiple *implementations* of a service, chosen by config/env at runtime → behaviour (and inject the module, never the string name, where you can).
- ✅ `@impl` on every callback — catches typos and arity drift at compile time. ❌ Runtime `if is_struct(x, User)` chains — that's a protocol.
- Protocol consolidation (default in Mix releases) moves dispatch to be as fast as a `case` on data.

## Exceptions, throws, exits — trichotomy

| Mechanism | Raised by | Caught by | Intended meaning |
|---|---|---|---|
| Error | `raise "msg"`, `raise %ArgumentError{}` | `rescue` | Something went wrong; crash-worthy |
| Throw | `throw(:special)` | `catch` | Non-local value escape; library-internal only |
| Exit | `exit(:normal)`, `exit({:shutdown, reason})` | `catch :exit` (rarely) | Process lifecycle decision |

```elixir
try do
  risky()
rescue
  e in ArgumentError -> {:error, {:bad_arg, e.message}}
  e -> reraise e, __STACKTRACE__          # ✅ always re-raise what you don't handle
catch
  :exit, {:shutdown, _} = reason -> handle_shutdown(reason)
  value -> {:error, {:thrown, value}}
after
  cleanup()                              # runs on every path incl. raises
end
```

- ⚠️ `try` after a *function call body* (not `do` block) catches exits AND errors AND throws if you omit clauses — never write bare `try f()`; prefer scoped `try do ... end` with explicit `rescue`.
- ⚠️ `throw`/`catch` across library boundaries is a tracing nightmare; use only inside a library you own (e.g. `Enum.reduce_while/3` replaces most `throw` uses anyway).
- `exit({:shutdown, reason})` is the supervisor-blessed "clean stop" signal; plain `exit(:weird)` gets treated as abnormal (restarts, alarms).
- Errors ARE structs: `%ArgumentError{message: ...}`, `RuntimeError`, `MatchError`, and your own:

```elixir
defmodule MyApp.InvalidTransition do
  defexception [:message, :from, :to]
  def message(e), do: "invalid transition #{inspect(e.from)} -> #{inspect(e.to)}"
end
```

### Tagged tuples vs exceptions — the contract

| Situation | Return / raise |
|---|---|
| Expected, caller-actionable failure (not found, validation, downstream 4xx) | `{:error, reason}` — reason is an atom or an exception struct for rich context |
| Caller bug / invalid usage (bad arity type, nil where struct required) | `raise ArgumentError` / `FunctionClauseError` — fail fast |
| Broken invariant, impossible state reached | `raise MyApp.InconsistentState` — loud, never `{:error, :impossible}` |
| Public library function | Default to tagged tuples; document every `{:error, _}` shape |
| Internal helper with a pre-condition guaranteed by callers | clauses + let it crash (FunctionClauseError is the spec) |

- ✅ Consistent error shape per module. ❌ Mixing `{:error, "string messages"}` (unmatchable) — keep reasons atoms or exception structs.
- ✅ Wrap-and-annotate when crossing a boundary: `{:error, {:s3_put, %{key: k, cause: cause}}}` — never swallow with `rescue _ -> :ok`.

## Enum vs Stream semantics

| | `Enum` | `Stream` |
|---|---|---|
| Evaluation | Eager — each call walks the whole list, builds intermediate lists | Lazy — single pass, elements flow on demand |
| Composition cost | O(steps × n) with allocations per step | O(n) regardless of steps |
| Result | Concrete list | `%Stream{}` — must be drained by `Enum`, `Stream.run/1`, or IO |
| Reuse | Result is a normal list | ⚠️ One-shot: sources (files, sockets, processes) can't re-enumerate |

- ✅ Stream when: large or unbounded input, chain of ≥2 transformations, `File.stream!`/network input, want backpressure, or building reusable lazy pipelines.
- ✅ Enum when: small collections (streams add overhead/indirection), you need the intermediate values anyway, or a single operation.
- ⚠️ Forgetting to drain a stream is a silent no-op: `Stream.map(list, &f/1)` returns a lazy value and *does nothing yet*.
- ⚠️ Only *pure* transformations are safe to defer: a stream can delay side effects until drain time (and skip them entirely if never drained) — surprising in tests.
- Custom sources: `Stream.resource/3` (open/produce/close), `Stream.unfold/2` (state machine), `Stream.iterate/2`. End with `Stream.run/1` when the output is consumed by side effects only.
- Comprehension `for` competes with `Enum.map/filter`: prefer `for` when combining multiple generators, filters, `uniq:`, or `into:`; prefer `Enum.*` for one simple op.

## Numbers

- `div/2` truncates toward zero: `div(-7, 2) == -3`; `rem/2` takes the dividend's sign: `rem(-7, 2) == -1` — Erlang's `Integer.mod/2` takes the divisor's sign: `Integer.mod(-7, 2) == 1`. ⚠️ Porting from Ruby/Python (`%` is divisor-sign) — use `Integer.mod/2`, not `rem/2`.
- Float traps: `0.1 + 0.2 == 0.30000000000000004`. `==` vs `===`: `1 == 1.0` is true, `1 === 1.0` is false. Compare floats with a tolerance or `Float.round/2`.
- ✅ Money, rates, quantities from user input → `Decimal` (`Decimal.add/2`, `Decimal.compare/2` — never `Decimal` in `==`; use `Decimal.eq?/2`). ❌ Floats for money.
- Parsing: `Integer.parse("42abc")` → `{42, "abc"}` (lenient) vs `String.to_integer("42abc")` raises (strict). Same pairing: `Float.parse/1` vs `String.to_float/1` (⚠️ the latter only accepts forms like `"1.0"` — no `"1"`).
- Division by zero: `div(1, 0)` and `1/0` both raise `ArithmeticError` — there is no infinity literal in Elixir floats.
- Ranges: `1..10//2` with step; `a..b` where `a > b` is empty unless negative step (`a..b//-1`). ⚠️ Descending `Enum.to_list(5..1)` is `[]` — you need `5..1//-1` (Elixir 1.12+).

## Binaries, strings, iodata

- UTF-8 everywhere by default. Three "lengths": `byte_size/1` (bytes), `String.length/1` (graphemes — slow, allocates), `String.codepoints/1` (codepoints). ⚠️ `"é"` is 2 bytes / 1 grapheme (composed) or 2 graphemes if decomposed (`"e" <> <<0x0301::utf8>>`) — use `String.equivalent?/2` for semantic comparison, never `==` on user-normalized text.
- Normalization for comparisons: `String.normalize(s, :nfc)`; case-folding: `String.upcase/1` + `String.equivalent?/2`; locale-aware upcase (`:turkic`) exists — don't hand-roll ASCII folding.
- Concatenation `<>` works on binaries only — `"a" <> 1` raises. Interpolation calls `Kernel.to_string/1` (which handles numbers, atoms, structs via `Inspect`/`String.Chars` protocol).
- Slicing: `String.slice/3` (grapheme indices) vs `:binary.part/3` (byte indices, raises on out-of-range). On hot paths over ASCII, byte APIs are faster.
- Trimming/normalizing URLs/IDs: prefer explicit `String.trim/2` with a char set over bare `String.trim/1` when whitespace-only strings are meaningful.

### iodata / iolists — efficient output building

```elixir
# ✅ Build nested data; convert once
body = ["Hello, ", name, "!", ["\nScore: ", to_string(score), "\n"]]
IO.iodata_length(body)          # cheap byte count, no flattening
IO.iodata_to_binary(body)       # single copy at the edge (Plug/Phoenix do this for you)

# ❌ O(n²) — each <> copies the accumulator
body = Enum.reduce(lines, "", fn l, acc -> acc <> l <> "\n" end)
```

- iodata = nested lists whose leaves are binaries or byte integers (`?\n == 10` is valid). Most IO APIs (`IO.puts`, `:file.write`, Plug responses, `Logger`) accept iodata directly — pass it through instead of flattening.
- ✅ Accumulate as `[head | tail]` list, reverse/flatten once at the end. ❌ `acc <> chunk` in loops, ❌ `List.flatten` + `Enum.join` "just in case".
- `IO.iodata_to_binary/1` vs `:erlang.iolist_to_binary/1` — same job; use the `IO` wrapper in Elixir code.

## Module attributes as compile-time constants

```elixir
defmodule Config do
  @max_retries 5
  @table :cache
  def max_retries, do: @max_retries   # inlined as a literal at compile time
end
```

- ⚠️ Attributes are **per-module** and **per-compile**: `@max_retries` in module A is invisible in module B; each module using it bakes its own copy. Changing an attribute recompiles that module (and dependents), not "updates a value".
- Attributes defined *below* their use site are not yet set — declare at the top. Redefining overwrites (except accumulating ones).
- Accumulating attributes: `Module.register_attribute(__MODULE__, :events, accumulate: true)` then repeated `@events :foo` prepend; read with `@events` at the end. This is how `use GenServer` collects nothing but how Plug routers record routes.
- `@doc`, `@moduledoc`, `@spec`, `@type`, `@behaviour`, `@impl`, `@derive`, `@enforce_keys` are all attributes with compiler meaning. `@doc false` hides a public function from docs (still callable).
- Runtime config: `Application.get_env/3` (read per call, env-change friendly, test-friendly) vs `Application.compile_env/3` (frozen at compile ⚠️ — release artifacts ignore later config for it). Prefer `get_env` for anything that may differ between environments; `compile_env` only for genuinely build-time constants. Verify which your repo standardizes on.
- Persisted attributes (`persist: true` via `Module.put_attribute`) can be read from the compiled `.beam` with `:beam_lib` — rarely needed; don't use attributes as a database.

## Variable rebinding and scoping

- Values are immutable; *variables* rebind. `x = 1; x = x + 1` is fine and does not mutate anything — `x` now names `2`.
- Rebinding is how loops work without mutation; but inside a closure, the captured binding is fixed (see closures above).
- Block-local: `if`/`case`/`fn` bodies do not export new bindings to the enclosing scope. ✅ Bind the result of the expression; ❌ assign inside a branch and read it outside.
- `^` pins in patterns; `var!` (macro land) bypasses hygiene; `__MODULE__`/`__DIR__`/`__ENV__` are compile-time special forms.
- Shadowing an outer name in a new scope is allowed but hurts review — rename instead (`acc`, `rest`, `remaining`).

## Operator gotchas

| Trap | Detail |
|---|---|
| `and`/`or` vs `&&`/`||` | `and`/`or` require actual booleans (raise otherwise); `&&`/`||` treat only `nil`/`false` as falsy. ✅ `&&`/`||` for "value or default" (`name \|\| "anon"`); ✅ `and`/`or` in guards and boolean logic. |
| `not` vs `!` | `not/1` requires boolean; `!/1` coerces truthiness. Prefer `not` for booleans. |
| `==` vs `===` | `1 == 1.0` → true. `===` distinguishes int/float. |
| `++` / `--` | Lists only (right operand of `++` may be improper/charlist ⚠️); `<>` binaries only. |
| `in` | `x in list` expands to `Enum.member?/2` (works on ranges, MapSets); in guards it expands to `orelse` chain over literal lists only. |
| `+` unary on tuples of clauses | `a and b or c` parses as `(a and b) or c`; `&&` binds tighter than `\|\|`. When mixing pairs in one expression, parenthesize — reviewers shouldn't need the precedence table. |
| Pipe start value | Prefer a plain value or call as the first pipe segment. Odd literal/unary starts (`-1 |> f()`, `1..10 |> f()`) are formatter-normalized — run `mix format` instead of hand-tuning. |
| Piping into a non-function-shaped expression | `x |> f() and g()` reads as `x |> (f() and g())`? — it doesn't; `and/or` bind *looser* than `\|>`, so this parses as `(x \|> f()) and g()`. Still: parenthesize multi-op pipe segments; intent beats precedence trivia. |
| String interpolation | Calls `to_string/1`; charlists and PIDs inspect oddly (see atoms/charlists section). |
| Keyword-list ambiguity | `[a: 1, b: 2]` is sugar for `[{:a, 1}, {:b, 2}]`; trailing keyword lists may drop brackets in calls — `f(x, a: 1)` — which is idiomatic, not a bug. |
| `..` step ranges | `Enum.to_list(5..1)` is `[]`; use `5..1//-1`. |

## Functional design patterns

### Function composition and pipelines

- Design functions **subject-first** so they pipe: `user |> activate() |> notify(:welcome) |> Repo.insert()`.
- Keep pipe segments ≤ ~5; extract a named function when a stage needs a comment — the name replaces the comment.
- `then/2` injects non-pipe-shaped steps: `value |> normalize() |> then(&persist(conn, &1))`; `tap/2` inspects without disturbing flow: `|> tap(&Logger.debug("persisting #{inspect(&1))}"))`. (See idioms-cookbook for more pipe recipes.)
- Avoid "piping through side-effectful functions that return something unrelated" — the pipe reads as data flow; side effects belong at the edges or in `tap`.

### Data-transformation pipelines

Shape every nontrivial operation as: **raw input → parse → validate → transform → emit**.

```elixir
def process(raw) do
  with {:ok, doc} <- parse(raw),
       :ok <- validate(doc),
       {:ok, out} <- transform(doc) do
    {:ok, out}
  end
end
```

- Each stage is pure and individually testable; errors flow as values, no exceptions across stages.
- ✅ Validate *at the boundary*, then trust the parsed shape internally (pattern-match instead of re-checking).

### Pure core / imperative shell

- Business logic = pure functions on plain data (structs, maps). Effects (DB, HTTP, clock, randomness, FS) live in a thin shell that fetches inputs, calls the core, commits outputs.
- Injectable effect modules (behaviour + default impl) beat mocking libraries — tests supply a fake module, no process-level stubbing. (See testing reference.)
- ⚠️ `DateTime.utc_now/0` and `:rand` inside core logic make it impure — accept `now`/`seed` as arguments in the core, generate them in the shell.

### Recursion schemes

| Scheme | Use | Template |
|---|---|---|
| Tail + accumulator | Flat data, build/reverse result | `def go([], acc), do: acc` / `def go([h\|t], acc), do: go(t, step(h, acc))` |
| Body recursion | Trees/nested — stack = height | match children, recurse, combine |
| `reduce` as universal fold | When a stdlib fold fits | `Enum.reduce(enumerable, init, reducer)` |
| Mutual recursion | Parser/lexer state machines | two named functions alternating |
| `Stream.resource` | External source as lazy enumerable | open → next → close |

- Accumulator + `:lists.reverse/1` at the end beats `acc ++ [item]` (O(n) append per step).

### Error-as-value conventions

- `{:ok, value} | {:error, reason}` end to end; `with` composes the happy path; `else` localizes failure mapping. Rich errors are structs: `{:error, %MyApp.ValidationError{field: :email, cause: cause}}`.
- One error *kind* per atom — callers pattern-match, so never interpolate into reason atoms (`:"error_#{code}"` ❌).
- Crash-only for programmer errors; the supervisor is your retry policy for those. (See otp-behaviours reference for `{:shutdown, _}` semantics.)

### Polymorphism via protocols/behaviours — not classes

- No inheritance: share code by *composition* (functions on structs) and *delegation* (`defdelegate`), specialization by *protocol* (data variants) or *behaviour* (service variants).
- ❌ `cond` on `is_map`/`is_struct` ladders → ✅ protocol impls. ❌ `Application.get_env(:app, :adapter) |> String.to_atom() |> apply(...)` scattered — one factory function returns the behaviour module, callers just invoke it.
- Type-shaped dispatch: make the *type* carry the variant (e.g. `%Payment.Card{}` / `%Payment.Sepa{}` + protocol) so adding a variant adds code without touching existing clauses (open/closed).

### Avoiding shared mutable state

- There is none — state lives in (a) function arguments, (b) a process's loop data, (c) ETS/`:persistent_term` for shared read-mostly data, (d) the database.
- ✅ Pass state explicitly through pipelines. ✅ GenServer/Agent when state needs serialization. ✅ ETS for read-heavy caches (see ets-and-persistent-term reference). ❌ Global "config" maps threaded by convention — make it a struct.
- ⚠️ Reach for a process only when you need serialization, ownership, or failure isolation — a plain function + ETS read may beat a bottleneck GenServer (see concurrency-and-scalability reference).

### Type-shaped design with structs

- Make invalid states unrepresentable: `%Checkout{}` with `cart: nil, paid_at: nil` invites nil-checks forever; a `%Checkout.Ready{cart: cart}` vs `%Checkout.Paid{receipt: r}` pair deletes the checks.
- ⚠️ Tradeoff: multi-struct state machines cost boilerplate (protocol/function dispatch per state); for small domain objects one struct + atom `:state` + clause heads on state is fine.
- `@type t :: %__MODULE__{...}` plus `@spec` on public functions — dialyzer-ready without leaving Elixir syntax.
- Enforce keys on every struct with required fields; defaults only for genuinely optional fields — never `defstruct` a field you then `Map.fetch!` everywhere.

## Quick policy recap

| Question | Default answer |
|---|---|
| List or tuple for a result? | Tuple (fixed shape), list (sequence) |
| Map or struct? | Struct for anything with a name/domain meaning |
| Keyword or map for options? | Keyword for call-site options; map for data |
| Exception or `{:error, _}`? | Expected failure → tuple; caller bug → exception |
| Enum or Stream? | Enum unless large/lazy/IO-bound → Stream |
| `case`, `cond`, `with`? | Shape → `case`; booleans → `cond`; failing happy-path → `with` |
| Recursion or Enum? | Enum/Stream first; named tail recursion when they don't fit |
| Protocol or behaviour? | Data variants → protocol; module/service variants → behaviour |
| New atom at runtime? | Never from untrusted input — `String.to_existing_atom/1` |
