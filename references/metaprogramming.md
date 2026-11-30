# Metaprogramming: AST, Macros, Attributes & Compile Hooks

> Elixir metaprogramming reference: quoted expressions, hygiene, macros, module attributes, and compile-time hooks (`@before_compile`, `@after_compile`, `@on_definition`, Mix recompile hooks).

> Read when: writing/reading a `defmacro`, `__using__`, `@before_compile`, `@on_definition`, DSL module, attribute-accumulation pattern, `Macro.escape`, `var!`, AST transform, custom Mix compiler, or debugging "why did my macro/attribute evaluate wrong".

## 0. Decide first: do you even need metaprogramming?

Prefer plain functions over macros — because functions compose with `|>`, test directly, debug normally, and have no hygiene/expansion gotchas. Reach for metaprogramming only when a function cannot do the job.

| Need | Tool | Notes |
|---|---|---|
| Runtime polymorphism | behaviour + multiple impls, or protocol | Not macros |
| Code reuse / shared logic | Plain functions, `defdelegate` for re-export | Not macros |
| Extra guards | `defguard` / `defguardp` | Guard-safe macro, usable as function too |
| Control flow a function can't express | `defmacro` | `unless`, `cond`, `with` are macros for this reason |
| DSL syntax / pipeline builders | `defmacro` + attributes + `@before_compile` | Plug.Builder/ExUnit pattern |
| Codegen from a table/spec | Attributes + `@before_compile`, or module-body `for` loops | Prefer the `for` loop when possible |
| Compile-time validation of structure | `@before_compile` with `raise` | Fail fast, see §5 |
| Re-export an existing function | `defdelegate` | Not a macro authoring tool |
| Config baked at compile time | `Application.compile_env` + attribute | ⚠️ see §4.6 |

✅ Module-body codegen when values are known at module-body time: `for {k, v} <- @table, do: def get(unquote(k)), do: unquote(v)`.
❌ `__before_compile__` for the same job when the module body already has the data — hooks add indirection; use hooks only when you need to run *after all* user definitions (finalization, validation, appending).

## 1. Quoted expressions (AST)

### 1.1 Node forms

Everything Elixir code is made of is data. `quote` turns code into that data.

| Literal in source | AST node |
|---|---|
| Integer, float | Itself (`1`, `1.5`) |
| Atom (incl. `nil`, `true`, `false`) | Itself (`:ok`) |
| String / sigil (`"hi"`, `~s(...)`) | Itself (sigils expand to strings) |
| List | Itself — a list of AST nodes (`[1, 2]`) |
| 2-tuple whose elements are both literals | Itself (`{:ok, 1}`) |
| 2-tuple containing non-literal | 3-tuple call form |
| Anything else (vars, calls, tuples >2, maps, structs, blocks) | `{form, metadata, args}` 3-tuple |

The 3-tuple form:

```elixir
{form, metadata, args}
# form   :: atom (var/call name) | 3-tuple (remote call) | {:__aliases__, ...} etc.
# meta   :: keyword list — typically [line: n, column: n], plus [context: ..., imports: ..., alias: ..., counter: ..., generated: true] set by the compiler
# args   :: list of AST nodes | atom (for a variable, the "context")
```

Variable: `{:x, [line: 1], nil}` in top-level `quote` — the third element is the *context* (an atom), not args. Inside a module, variables get the module name as context (hygiene, §2).

| Source | AST (shape) |
|---|---|
| `x` | `{:x, [line: _], nil}` |
| `foo(1, 2)` | `{:foo, [line: _], [1, 2]}` |
| `Mod.foo(1)` | `{{:., [line: _], [{:__aliases__, [line: _], [:Mod]}, :foo]}, [line: _], [1]}` |
| `Alias.Sub` | `{:__aliases__, [line: _], [:Alias, :Sub]}` |
| `;`/newline block | `{:__block__, [], [stmt1, stmt2]}` |
| `a + b` | `{:+, [line: _], [{:a, _, nil}, {:b, _, nil}]}` |
| `@attr` (in module body) | `{:@, [line: _], [{:attr, [line: _], nil}]}` |
| `[do: block]` kw arg to macro | `[do: {:__block__, [], [...]}` or single expr] |

Inspect ASTs with `IO.inspect(ast, label: "ast")` or pretty-print with `Macro.to_string/1`.

### 1.2 quote / unquote

```elixir
ast = quote do
  Enum.map(list, &(&1 * factor))
end

defmacro double(expr) do
  quote do: unquote(expr) * 2   # inject the caller's AST into the generated code
end
```

`quote` options (all keyword after `do`): `unquote: false` (see fragments below), `bind_quoted: [...]`, `location: :keep` (keep the macro definition's file/line in errors — ✅ default on generated code you debug), `context: SomeModule` (force var context), `line: n`, `generated: true` (suppress warnings for generated code ⚠️ hides real errors — use sparingly).

`quote bind_quoted: [expr: expr]` binds values now and disables plain `unquote` in that block (⚠️ compile error if you mix them) — prefer it when injecting the same value more than once or when the injected value is computed, because it captures the *value* rather than re-evaluating:

```elixir
defmacro twice(expr) do
  quote bind_quoted: [expr: expr] do
    [unquote(expr), unquote(expr)]   # expr injected once, reused — no double side effects
  end
end
```

**Unquote fragments.** Inside `quote unquote: false, do: ...`, `unquote(...)` calls stay in the AST as "fragments" and expand only when that generated code is itself quoted/expanded. Required when a hook or macro generates code that *itself* contains another `quote`/`unquote` pair (e.g. `__before_compile__` generating a `__using__` macro, or generating functions whose bodies will be re-quoted). If generated code fails with `unquote` "called outside quote" or binds to the wrong scope, you almost certainly needed `unquote: false` + fragments. (Verify exact semantics against the `Kernel.SpecialForms.quote` docs for your Elixir version, as of 2026-09.)

### 1.3 Expansion and rendering

| Function | Does |
|---|---|
| `Macro.to_string(ast)` | AST → readable Elixir source string (accepts `(ast, fn)` for comments) |
| `Macro.expand_once(ast, env)` | Expands top node once if it's a macro call, else returns ast. Needs a `Macro.Env` (`__ENV__`, `__CALLER__`) |
| `Macro.expand(ast, env)` | Expands repeatedly until stable |
| `Macro.expand_literals(ast, env)` | Also expands sigil/struct/map literals to literal forms — added in Elixir 1.18; use before generating `match?`-style patterns (as of 2026-09) |
| `Code.eval_quoted(ast, binding, opts)` | Evaluate AST at runtime (§7) |
| `Macro.escape(term)` | Data → AST literal (§1.4) |

`Macro.expand*` resolves `__using__`-free macros, `defguard`s, and imported macros using the given env; it does **not** see macros that would require `require` the caller lacks (⚠️ expansion in a synthetic `__ENV__` may miss caller imports/aliases — for debugging real failures, expand inside the actual caller with `__CALLER__` from your macro).

### 1.4 Macro.escape semantics

`quote` quotes *code*. To inject *runtime data* into quoted code you must escape it.

| Mode | Behavior |
|---|---|
| `Macro.escape(term)` / `mode: :normal` (default) | Returns AST literal; **raises** on data that has no AST literal form (improper lists, funs, tuples with non-literal contents beyond AST rules) |
| `Macro.escape(term, unquote: false)` | Same but never emits unquote fragments; raises on unpure data |
| `Macro.escape(term, mode: :any)` | Always succeeds; produces nodes valid only where "any" terms are allowed (may leak references — ⚠️ result can alias mutable process-owned data) |
| `Macro.escape(term, mode: :unquote)` | Unpure parts become unquote fragments — only valid *inside* an enclosing quote being expanded later |

```elixir
defmacro lookup(key) do
  table = MyApp.Table.build()                  # runtime data (map/list)
  quote do
    Map.fetch(unquote(Macro.escape(table)), unquote(key))
  end
end
```

⚠️ Forgetting `Macro.escape` on non-AST data is the #1 macro crash: you get a `TokenMissingError`/badarg deep in expansion or silently wrong AST (lists of AST nodes are interpreted as blocks!). A plain list of AST nodes injected via `unquote` becomes a *block*, not a list — escape when you mean data, splice (`unquote_splicing`) when you mean "many expressions".

## 2. Hygiene

Macros are hygienic: variables (and aliases/imports/`require`s) inside `quote` belong to the macro's context, not the caller's.

| Mechanism | Effect |
|---|---|
| `var!(name)` | Read/assign the **caller's** variable `name` (escape hatch from hygiene) |
| `var!(name, Context)` | Pin to a specific context atom/module — for layered macros talking to each other |
| `Macro.var(:name, context)` | Build a var node `{:name, [], context}` programmatically; `context: nil` = unhygienic/user-context var |
| `quote context: Mod` | All vars in the quote get context `Mod` |
| imports/aliases inside `quote` | Don't leak out to the caller; caller's imports are visible while the macro expands (resolution uses `__CALLER__`) |

```elixir
defmacro reset do
  quote do
    count = 0          # macro-local; caller's `count` untouched
    var!(count) = 0    # assigns the CALLER's `count`
  end
end
```

⚠️ `var!(x)` fails with "undefined variable x" if the caller never defined `x` — document required variables in `@doc`, or accept them as macro args instead. Prefer passing values as arguments over `var!` — because `var!`-based DSLs are invisible in static analysis, editors, and formatter.

`unquote_splicing`:

```elixir
defmacro my_if(cond, do: then_block) do
  quote do
    case unquote(cond) do
      x when x in [true, false] -> if x, do: unquote(then_block)
    end
  end
end

# splicing into argument lists and keyword lists:
quote do: target(unquote_splicing(args))
quote do: opts = [overridden: :always] ++ unquote_splicing(user_opts)
```

## 3. Macros and friends

### 3.1 defmacro / defmacrop

- Macro arguments are **ASTs**, not values. `defmacro f(x)` receives the quoted call site.
- Return value must be an AST; returning data corrupts codegen (§1.4).
- `defmacrop` = private macro (must be defined before use in the same module).
- Macros must be `require`d before use (`import` implies `require`).
- `[do: block]` keyword argument is the idiom for bodies: `defmacro unless(cond, do: block)`.
- ⚠️ Evaluate each argument AST at most once — callers pass expressions with side effects; inject via `bind_quoted` or a single `unquote` per arg (see §1.2 example).
- ⚠️ Macros run at *expansion* time — anything you compute in the macro body happens on every compile of every call site. Keep macro bodies cheap and side-effect free (reads of attributes/`Application.compile_env` OK; I/O no).

### 3.2 defguard / defguardp

```elixir
defmodule MyGuards do
  defguard is_adult(age) when is_integer(age) and age >= 18
  defguardp helper(x) when x != nil   # private
end

def drive(person) when is_adult(person.age), do: :vroom
```

- Generates a macro valid in guards **and** ordinary expressions (it expands to guard-safe code).
- Body must use only guard-safe constructs (no function calls except other guards).
- ✅ Prefer `defguard` over hand-writing `{:+, ..., [...]} ` AST — because it compiles like a function, shows in docs, and errors clearly when non-guard-safe.
- ❌ Don't put side effects or `case` in defguard bodies.

### 3.3 defdelegate

```elixir
defmodule Repo do
  defdelegate all(query), to: Base
  defdelegate get(schema, id), to: Base, as: nil   # ❌ no :as option exists — wrap manually if renaming needed
  defdelegate first(q), to: Base, append_first: true  # moves first arg after the rest
end
```

Real options: `:to` (required) and `:append_first: true`. Delegates are real functions (pipe-friendly, show in docs). For renaming or default args, write a tiny wrapper function — ✅ wrapper over macro trickery.

### 3.4 defoverridable + "inheritance"

```elixir
defmodule Base do
  defmacro __using__(_) do
    quote do
      def hello, do: "base"
      defoverridable hello: 0          # after defining defaults
      def hello_loud, do: String.upcase(hello())
    end
  end
end

defmodule Child do
  use Base
  def hello, do: "child"               # overrides; super/1 available:
  # def hello, do: super() <> "!"      # call the overridden implementation
end
```

- Define the default first, then `defoverridable [name: arity, ...]` (keyword list form).
- Overriding creates a `super/name` for exactly the overridden defs.
- ✅ `use + defoverridable` for your own framework hierarchies; ✅ behaviours when you want *external* impls instead of subclassing.

### 3.5 `use` / `__using__` contract

`use Mod, opts` calls `Mod.__using__(opts)` and injects the returned AST. `use` implies `require Mod`.

```elixir
defmacro __using__(opts) do
  quote location: :keep do
    @behaviour MyApp.Plug           # inject behaviour requirement
    import MyApp.DSL, only: [plug: 1, plug: 2]
    Module.register_attribute(__MODULE__, :plugs, accumulate: true)
    @before_compile MyApp.Plug

    def init(opts), do: opts        # default impls users may override
    defoverridable init: 1
  end
end
```

Checklist for a good `__using__`:

| Item | Why |
|---|---|
| `location: :keep` on generated code | Stack traces point at generated line, not macro def |
| `import ..., only: [...]` | Don't pollute caller namespace |
| Register attributes + `@before_compile` here | Centralized hook wiring |
| `@behaviour` injection + document callbacks | Compile-time feedback for users |
| Document `__using__` options in `@doc` | `use` options are part of your public API |
| Escape option values with `Macro.escape` | Options are data (§1.4) |
| ⚠️ Never assume the caller's module name/scope beyond `__CALLER__.module` | `use` can appear in any module |

Error to recognize: `you must require X before invoking the macro X.__using__/1` (or "cannot use X because it does not define __using__/1") — means `use` pointed at a plain function module or missing module.

## 4. Module attributes (deep)

### 4.1 Mechanics

`@foo value` = compile-time constant stored per **module** (never per function). Read with `@foo`. Custom attributes persist only during compilation unless registered:

```elixir
Module.register_attribute(__MODULE__, :tags, accumulate: true)  # @tags appends (head-first)
Module.register_attribute(__MODULE__, :vsn_meta, persist: true) # stored into .beam (read via :beam_lib chunks [:attributes])
Module.register_attribute(__MODULE__, :tags, accumulate: true, persist: true)
```

Builtin attributes that always exist: `@moduledoc`, `@doc`, `@typedoc`, `@spec`, `@type`, `@opaque`, `@typep`, `@callback`, `@macrocallback`, `@optional_callbacks`, `@behaviour`, `@impl`, `@derive`, `@on_load`, `@compile`, `@external_resource`, `@before_compile`, `@after_compile`, `@on_definition`, `@deprecated`, `@dialyzer`, `@vsn`, `@enforce_keys` (defstruct).

### 4.2 Accumulation + read-then-reset

`accumulate: true` **prepends** each new value — declaration order is `Enum.reverse/1` of what you read. Standard registry pattern (read at `__before_compile__`, then optional reset):

```elixir
defmacro __using__(_) do
  quote do
    import MyApp.DSL, only: [event: 2]
    Module.register_attribute(__MODULE__, :events, accumulate: true)
    @before_compile MyApp.DSL
  end
end

defmacro event(name, do: body) do
  quote do
    @events unquote(name)                 # registers AND...
    def unquote(name)(payload), do: unquote(body)
  end
end

defmacro __before_compile__(env) do
  events = env.module |> Module.get_attribute(:events) |> Enum.reverse()  # declaration order
  # ... emit dispatch code from `events` (see §5.4)
end
```

Read-then-reset (when the same attr feeds multiple phases): read with `Module.get_attribute/2`, then `Module.put_attribute(mod, :events, [])` (or `Module.delete_attribute/2`) — plain `@events` reads don't reset; only `accumulate: false` attrs are overwritten on write.

### 4.3 ⚠️ Per-module, not per-function — evaluation timing

Module attributes are evaluated **once, when the line is compiled in the module body's top-down order**.

```elixir
defmodule M do
  @ts System.system_time()     # frozen at compile time of this line
  def ts, do: @ts              # same value for the life of the .beam

  def a, do: @limit            # ❌ CompileError if @limit not yet set ABOVE this line
  @limit 10
end
```

- ⚠️ An attribute set *after* a `def` is invisible to that `def` (top-down). Put shared attrs at the top of the module.
- ⚠️ An attribute *referenced inside a function body* bakes the value at compile time — it is not a runtime lookup. Changing `config` or the source that produced it requires recompiling the module.
- ⚠️ Reading an attribute that was never set raises `CompileError: undefined module attribute @x` (or, for attrs set later in the body, "cannot access ... because it was set after").

### 4.4 Attribute reference table

| Attribute | Purpose / notes |
|---|---|
| `@behaviour Mod` | Declare compliance; multiple allowed; checked at compile end — missing callbacks → warning |
| `@impl true` / `@impl Mod` / `@impl false` | Precedes each callback def; `true` = callback of the last `@behaviour`; `false` = "not a callback" (documents intent, silences heuristic warnings) |
| `@optional_callbacks [handle_info: 2]` | In the *behaviour* module; silences missing-callback warnings for listed callbacks |
| `@derive {Inspect, only: [:id]}` / `{Inspect, except: [:secret]}` | Derive Inspect with filtering |
| `@derive Access` | Bracket access on the struct |
| `@derive {Jason.Encoder, only: [...]}` | JSON encoding without hand-writing impls (Jason lib) |
| `@derive {Protocol, opts}` | Works for any `defprotocol` protocol (derivation is generic) |
| `@external_resource "path/to/file"` | Module recompiles when the file's mtime/size changes (e.g. templates, .sql) |
| `@on_load :init_fun` | Run `init_fun/0` (public, must return `:ok`) when the module is loaded; failure aborts load |
| `@compile {:autoload, false}` | Don't autoload module (pairs with `__mix_recompile__?/0`, §5.5) |
| `@compile {:inline, [f: 1]}` / `{:inline, f: 1}` | Compiler inlining hint |
| `@compile :debug_info` etc. / `@compile {:no_warn_undefined, Mod}` | Compile options / silence undefined-module warnings |
| `@deprecated "Use other/1"` | Emits deprecation warnings to callers (1.7+); `@doc deprecated: "..."` equivalent |
| `@doc since: "1.3.0"` | Doc metadata; also `@moduledoc` metadata |
| `@vsn "1.2.3"` | Explicit module version |
| `@enforce_keys [:id]` + `defstruct` | Struct key enforcement at construction |
| `@dialyzer {:nowarn_function, f: 1}` | Per-function dialyzer suppression |

### 4.5 `@behaviour` / `@impl` quick recipe

```elixir
defmodule MyApp.Storage do
  @callback put(key :: binary, val :: term) :: :ok
  @callback get(key :: binary) :: {:ok, term} | :error
  @optional_callbacks [health_check: 0]
end

defmodule MyApp.Storage.S3 do
  @behaviour MyApp.Storage
  @impl true
  def put(k, v), do: ...
  @impl true   # ⚠️ repeat before EVERY callback def
  def get(k), do: ...
end
```

⚠️ `@impl` applies only to the *next* definition. Missing/mismatched `@impl` produces warnings, not errors — combine with dialyzer or a `@before_compile` check (§5.4) when compliance must be enforced.

### 4.6 Application.compile_env — compile-time capture ⚠️

```elixir
@max_retries Application.compile_env(:my_app, :max_retries, 3)   # baked into the .beam at compile time
def max_retries, do: @max_retries

def max_retries_rt, do: Application.get_env(:my_app, :max_retries, 3)   # runtime lookup
```

| | `Application.compile_env/3` | `Application.get_env/3` |
|---|---|---|
| Evaluated | Compile time | Runtime (per call) |
| Config change applies | Only after recompilation (Mix tracks `compile_env` deps of project modules — verify scope for deps/umbrellas) | Immediately |
| ⚠️ In a library | Bakes the *build machine's* config into hex artifacts — usually wrong | Usually correct choice |
| ✅ Use when | Values are structural constants of the code (validation ranges, feature bake-in) | Deployment-time knobs |

⚠️ Old idiom `Application.get_env` called at module-body level has the same bake-in trap with no tracking — migrate to `compile_env` (which also validates it's used at compile time) or a runtime function. Never read `System.get_env` at compile time expecting deploy env vars — the build container's env is not the runtime's (use `runtime.exs`).

## 5. Compile hooks (deep)

### 5.1 @before_compile

Runs after all user code in the module body, before final compilation. The callback must be a **macro in a different module** (usually the one behind `__using__`):

```elixir
defmodule MyApp.DSL do
  defmacro __using__(_) do
    quote do
      Module.register_attribute(__MODULE__, :events, accumulate: true)
      @before_compile MyApp.DSL
    end
  end

  defmacro __before_compile__(env) do
    events = env.module |> Module.get_attribute(:events) |> Enum.reverse()

    defs =
      for name <- events do
        quote do
          def known_event(unquote(name)), do: true
        end
      end

    quote do
      unquote({:__block__, [], defs})           # splice many defs as one block
      def known_event(_), do: false             # fallback AFTER generated clauses
    end
  end
end
```

Rules and traps:

- Signature is `__before_compile__(env)` where `env` is the target module's `Macro.Env` (`env.module` is the key field).
- The hook's returned AST is injected at the **end** of the module body — fallback clauses must come *after* generated ones (as above).
- Injecting plain data → `Macro.escape` (§1.4); injecting code bodies → keep as AST, don't escape.
- ⚠️ If generated code must itself contain `quote`+`unquote` (e.g. you're generating a `__using__`), you need unquote fragments (§1.2).
- ⚠️ Accumulated attributes read here are complete — this is *the* place to consume registries.
- Multiple `@before_compile` hooks: verify ordering semantics in the `Module` docs for your version before relying on it (as of 2026-09) — don't build logic that depends on hook order.

### 5.2 Case study: Plug.Builder-style pipeline (accumulation + compile-time validation + generated function)

```elixir
defmodule Pipeline do
  defmacro __using__(_opts) do
    quote do
      import Pipeline, only: [plug: 1, plug: 2]
      Module.register_attribute(__MODULE__, :plugs, accumulate: true)
      @before_compile Pipeline
    end
  end

  defmacro plug(mod, opts \\ []) do
    quote do
      @plugs {unquote(mod), unquote(opts)}   # register (data escaped implicitly — tuple of literals is AST)
    end
  end

  defmacro __before_compile__(env) do
    plugs = env.module |> Module.get_attribute(:plugs) |> Enum.reverse()  # declaration order

    # FAIL FAST at compile time — validate every plug exists/compiles
    for {mod, _opts} <- plugs do
      case Code.ensure_compiled(mod) do
        {:module, _} -> :ok
        {:error, reason} ->
          raise ArgumentError, "plug #{inspect(mod)} in #{inspect(env.module)} is not available: #{inspect(reason)}"
      end
    end

    # Build nested calls: first plug outermost. Fold over reversed order so the
    # FIRST declared plug wraps last (outermost).
    body =
      plugs
      |> Enum.reverse()
      |> Enum.reduce(quote(do: conn), fn {mod, opts}, acc ->
        quote do
          unquote(mod).call(unquote(acc), unquote(mod).init(unquote(opts)))
        end
      end)

    quote do
      def call(conn, _opts), do: unquote(body)
    end
  end
end

defmodule MyApp.Flow do
  use Pipeline
  plug MyApp.Plugs.Auth
  plug MyApp.Plugs.Log, level: :debug
end
# MyApp.Flow.call/2 == Auth.call(Log.call(conn, Log.init(level: :debug)), Auth.init([]))
```

Why this shape is the gold standard: registry via accumulate attr → single place (hook) turns declarations into one optimized function → invalid declarations raise at *compile* time, never in production → runtime is a plain function call chain (thin).

### 5.3 @after_compile and @on_definition

```elixir
defmodule Auditors do
  defmacro __using__(_) do
    quote do
      @after_compile Auditors
      @on_definition {Auditors, :on_def}
    end
  end

  # Runs with the compiled bytecode (binary). Module is CLOSED — cannot def more functions here.
  defmacro __after_compile__(env, _bytecode) do
    unless Module.defines?(env.module, {:init, 1}) do
      IO.warn("#{inspect(env.module)} uses Auditors but does not define init/1", Macro.Env.stacktrace(env))
    end
    quote do: :ok    # returned AST injected (usually nothing meaningful)
  end

  # Runs for EVERY function definition in the module (before compile of that function).
  # body is nil for head-only declarations (e.g. @callback-style `def foo(args)`).
  def on_def(env, kind, name, args, _guards, body) do
    Module.put_attribute(env.module, :audited_fns, {kind, name, length(args)})
    body   # MUST return the body AST unchanged, or alter it to transform code
  end
end
```

- `__after_compile__(env, bytecode)`: bytecode is the `.beam` binary — feed to `:beam_lib.chunks(bytecode, [:debug_info, :attributes])` for deep checks. Must be a macro (so it can be invoked) but returns `quote do: :ok`.
- `@on_definition {Mod, fun_or_name}`: `fun(env, kind, name, args, guards, body)`; `kind` is `:def`/`:defp`; each arg and `guards` is AST (`[]` if none); **must return the body** (identity unless intentionally rewriting) ⚠️ returning anything else silently replaces the function body.
- Classic uses: register defined functions into an accumulate attr (self-documenting registries), enforce naming conventions, require `@spec`/`@doc` presence.

### 5.4 Introspection inside hooks

| Call | Returns |
|---|---|
| `Module.defines?(mod, {:name, 2})` / `Module.defines?(mod, {:name, 2}, :defp)` | Whether function/macro already defined |
| `Module.definitions_in(mod)` / `Module.definitions_in(mod, :def)` | All definitions as `{name, arity}` list |
| `Module.get_attribute(mod, :attr)` / `Module.put_attribute/3` / `Module.delete_attribute/2` | Attribute access by API (usable from hooks and from `__using__` quoted code) |
| `Module.attributes_in(mod)` | All attribute names in module |
| `env.module`, `env.file`, `env.line` | Target location |

### 5.5 Mix: `__mix_recompile__?/0` and custom compilers

Module-level dynamic recompile (e.g. regenerate from an external schema file):

```elixir
defmodule MyApp.Gen do
  @external_resource "priv/schema.json"
  @compile {:autoload, false}                  # REQUIRED pairing — verify in `mix compile.elixir` docs for your version
  def __mix_recompile__? do
    Mix.Utils.last_modified("priv/schema.json") > @compiled_at   # return true to force recompile
  end
end
```

- Modules defining `__mix_recompile__?/0` are recompiled whenever the function returns true; ⚠️ returning `true` unconditionally recompiles every build — gate it on mtimes/hashes.
- Custom compiler task: define `Mix.Tasks.Compile.MyThing` (`use Mix.Task`), add to `compilers: [:my_thing | Mix.compilers()]` in `project/0`; track inputs/outputs and persist a manifest (Mix manifest helpers — verify exact API names against current Mix docs, as of 2026-09). Return `:ok`/`:noop`.
- ✅ Prefer `@external_resource` alone when a file change should trigger standard Elixir recompilation — because it needs zero extra machinery.

## 6. Module API (runtime + compile time)

| Function | Purpose |
|---|---|
| `Module.concat(["A", "B"])` / `Module.concat(A, B)` | Build atom module names (`"Elixir.A.B"`) from strings/atoms/aliases |
| `Module.safe_concat/1-2` | Same but raises on non-existing-safe names (won't create atoms from user input) ⚠️ `Module.concat` on untrusted input leaks atoms (never GC'd) |
| `Module.split(Mod)` | `MyApp.Sub.Mod` → `["MyApp", "Sub", "Mod"]` |
| `Module.create(name, ast, Macro.Env.location(__ENV__))` | Compile+load a module **at runtime** from module-body AST (dynamic plugins) ⚠️ requires embedded-mode-compatible loading; verify in releases |
| `Module.defines?/2-3`, `Module.defines_macro?/2-3` | Introspection |
| `Module.definitions_in/1-2` | List `{name, arity}` |
| `Module.put_attribute/3`, `get_attribute/2`, `delete_attribute/2`, `attributes_in/1` | Attribute API (hooks, `__using__`) |
| `Module.open?/1` | Is the module currently being defined (compile time)? |
| `Module.register_attribute/3` | §4.1 |
| `Module.eval_quoted(mod, ast, binding, opts)` | Evaluate AST in the context of an open module |

## 7. Runtime evaluation: Code.eval_quoted, __ENV__, __CALLER__

```elixir
Code.eval_quoted(ast, [x: 1], file: __ENV__.file, line: __ENV__.line)
Code.eval_quoted(ast, binding, __ENV__)   # merge a Macro.Env for correct aliases/imports
Code.eval_string("1 + var", x: 1)
```

- ⚠️ `Code.eval_*` is slow, untracked by the compiler, and forbidden-by-default in releases hardened for prod (no compiler loaded concerns aside, eval strings are an injection surface) — dev/tooling only.
- `__ENV__` (anywhere) and `__CALLER__` (only inside macros) are `Macro.Env` structs: `.module`, `.file`, `.line`, `.aliases`, `.functions` (imported functions), `.macros`, `.context_modules`, `.vars`, `.context`.
- Helpers: `Macro.Env.vars/1`, `Macro.Env.in_match?/1` (are we inside a pattern?), `Macro.Env.stacktrace/1`, `Macro.Env.prepend_imports`-style mutators (tooling).
- ✅ Pass `__CALLER__` into your generated code via `bind_quoted` when generated code needs caller context (e.g. `__CALLER__.module` for registry keys).

## 8. Compile-time vs runtime dependency traps

| Trap | Mechanism | Mitigation |
|---|---|---|
| ⚠️ Struct deps are compile deps | `%Other.Struct{}` pattern/expansion bakes the field list; editing the struct module invalidates consumers | Normal `mix compile` handles it in-project; across deps expect recompiles; avoid pattern-matching foreign structs in hot paths of libraries |
| `Application.compile_env` capture | §4.6 — values frozen at build | runtime env for deploy knobs; `runtime.exs` |
| Protocol consolidation | Consolidated protocols in releases won't see impls defined at runtime | Rebuild/consolidate in the release; set `consolidate_protocols: false` only in dev tools |
| Attribute-in-function bake-in | §4.3 | Re-read at runtime via function/ETS/`:persistent_term` when freshness matters |
| `@external_resource` missing file | Warning + no invalidation | `File.touch!` in build scripts for generated resources |
| Macro reads another module at expansion | Forces compile-order deps (hook calls `Code.ensure_compiled`) | Fine for DSL validation; ⚠️ creates cyclic-compile risk between mutually-referencing modules |

## 9. AST transforms: prewalk / postwalk / traverse

```elixir
Macro.prewalk(ast, fun)                 # fun: (node -> node), top-down
Macro.prewalk(ast, acc, fun)            # fun: (node, acc -> {node, acc}); returns {ast, acc}
Macro.postwalk(ast, acc, fun)           # bottom-up — children transformed BEFORE parents
Macro.traverse(ast, acc, pre, post)     # both directions in one pass
```

```elixir
# Rename every call to old_mod.func -> new_mod.func (postwalk: rewrite result nodes)
{ast, _} =
  Macro.postwalk(ast, 0, fn
    {{:., _, [{:__aliases__, _, [:OldMod]}, :func]} = node, meta, args}, acc ->
      {{:., meta, [{:__aliases__, meta, [:NewMod]}, :func]}, meta, args}
    node, acc -> {node, acc}
  end)
```

- ✅ `postwalk` for rewrites that depend on rewritten children (default choice for code-to-code transforms).
- ⚠️ Never return `nil` or non-AST from the fun — every node must stay an AST node.
- ⚠️ Transforms see raw 3-tuples; use pattern matching per §1.1 and keep `meta` (esp. `line:`) — dropping meta ruins error reporting.
- ✅ For "find something" tasks, `Macro.prewalk` + accumulator beats hand-rolled recursion.
- ⚠️ Transforms run on *unexpanded* AST — macro calls inside are opaque nodes; `Macro.expand` first if you must see through them.

## 10. Attribute-driven code & test generation

Two patterns cover 90% of needs:

**Pattern A — module-body loop (no hook needed):**

```elixir
defmodule ParserTest do
  use ExUnit.Case, async: true

  cases = [
    {"1",      {:ok, 1}},
    {"-42",    {:ok, -42}},
    {"garbage", :error}
  ]

  for {input, expected} <- cases do
    test "parse(#{inspect(input)})", do: assert(Parser.parse(unquote(input)) == unquote(expected))
  end
end
```

⚠️ `expected` is data → must be `unquote`d from the loop variable (it IS an AST-safe literal here, but for maps/structs/tuples>2 wrap in `Macro.escape`). Test names interpolate at compile time — unique them.

**Pattern B — accumulate-attr registry + `__before_compile__` finalization** (§4.2/§5.2): use when users sprinkle declarations across the module body and you need one consolidated artifact (route tables, event handlers, plug pipelines). Fail fast in the hook (§5.2), emit one function per concern, keep runtime lookup table-free.

## 11. DSL design checklist

1. ✅ Fail fast at compile — validate in `__before_compile__` (existence, duplicates, arity) and `raise` with `inspect`ed context.
2. ✅ Keep runtime thin — DSL compiles to plain functions and data; zero macro machinery survives to runtime.
3. ✅ One macro per user-facing declaration (`plug/1,2`, `event/2`), everything else plain functions.
4. ✅ `location: :keep` and preserve `meta` — errors must point at user code.
5. ✅ Register attributes inside `__using__`; document every option and injected attribute in the module docs.
6. ✅ Provide an escape hatch: accept plain functions/callbacks alongside DSL declarations.
7. ✅ Formatter support: add user-facing macros to `locals_without_parens` in `.formatter.exs`; ship a formatter plugin (`mix format` `:plugins`) only if your DSL needs custom surface syntax (verify plugin API for your Elixir version, as of 2026-09).
8. ⚠️ Avoid `var!` in public DSL APIs — invisible to tooling (§2).
9. ⚠️ Avoid reading runtime config in macro bodies — bake-in trap (§4.6).
10. ⚠️ Assume the DSL module gets `use`d from tests, umbrellas, and scripts — no `Application.get_env` assumptions at expansion.

## 12. Debugging macros

```elixir
# 1. See what a call expands to (run where the env is real):
ast = quote(do: MyMod.my_macro(x, do: :ok))
ast |> Macro.expand_once(__ENV__) |> Macro.to_string() |> IO.puts()

# 2. See your own quote's output:
MyMod.my_macro(x, do: :ok)                    # inside a module, with the macro imported
|> IO.inspect()                               # raw AST
|> Macro.to_string() |> IO.puts()             # pretty source

# 3. Trace hygiene surprises: inspect meta (context/counter fields) on var nodes
{:x, meta, ctx} = ... ; IO.inspect({meta, ctx})

# 4. Decompile a compiled module's abstract code (Erlang-level):
{:ok, {_, [{:abstract_code, {:raw_abstract_v1, forms}}]}} =
  :beam_lib.chunks(:code.which(MyMod), [:abstract_code])
forms |> :erl_pp.form_list() |> IO.puts()
# Elixir-source decompilers exist as community hex packages — verify exact tooling
# for your Elixir/OTP version before relying on one (as of 2026-09).
```

| Symptom | Likely cause |
|---|---|
| `unquote` "called outside quote" / wrong binding | Fragment needed (§1.2) or `bind_quoted` disabling plain `unquote` |
| Deep `TokenMissingError`/badarg at expansion | Injected unescaped data (§1.4) |
| Caller's variable "undefined" | Hygiene — `var!` or pass as arg (§2) |
| Macro silently does nothing | Forgot `require`/`import`, or returned data not AST |
| Duplicate def / clause ordering errors from hook | Generated fallback emitted before generated clauses (§5.1) |
| Values stale after config change | Compile-time bake-in (§4.3/§4.6) |
| Stack traces point into macro module | Missing `location: :keep` |

## Meta-review

```meta-review
(like)    Mechanistic accuracy: AST node table, accumulate-prepend, per-module attr timing stated as rules, not folklore
(like)    Plug.Builder case study ties accumulation + validation + codegen together end-to-end
(dislike) Hook-ordering (multiple @before_compile) and __mix_recompile__?/autoload pairing flagged "verify" instead of pinned — check Elixir sources and pin
(dislike) No worked example of unquote fragments generating a __using__ — add if this file grows
```
