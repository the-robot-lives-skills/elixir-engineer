# Fallback Style Guide

> House style for this skill — applied when no repo- or user-level style guide exists or overrides it. The resolution chain (user → repo → this guide) is defined in house-style-protocol.

> Read when: writing new modules/functions where no repo guide governs; reviewing code against conventions; deciding naming, file layout, formatting, import/doc/comment/test conventions; before committing, to run through the non-negotiables.

## Naming

| Item | Rule | Example |
|---|---|---|
| Modules | CamelCase; nesting mirrors directory structure | `lib/my_app/web/controllers/user_controller.ex` → `MyApp.Web.Controllers.UserController` |
| Files | snake_case matching the module path, one module per file (except tiny nested helpers) | `orderfulfillment` ❌ → `order_fulfillment.ex` ✅ |
| Functions/variables | snake_case; no abbreviations that save <4 chars | `usr_cnt` ❌ → `user_count` ✅ |
| Predicates | end in `?` and return boolean | `valid?`, `exists?` — not `is_valid` (unless a guard, which must be `is_*`) |
| Unsafe/raising variants | same name + `!` | `File.read` → `{:error, _}` vs `File.read!` raises; `Repo.get` → nil vs `Repo.get!` raises |
| Converters | `to_*` (may raise) vs `to_existing_*` for atoms; `from_*` for building Elixir structs from foreign data | `to_string`, `String.to_existing_atom` |
| Acronyms | PascalCase throughout the module name — the formatter rewrites `HTTPClient` → `HttpClient` | `MyApp.HttpClient` |
| Aliases | shortest unambiguous form; no `_`-leading aliases | `alias MyApp.Orders.Order` → `Order` |
| Atoms (states, events) | lowercase, `snake_case`, namespaced when public vocabulary | `:pending`, `:order_shipped` |
| Processes | registered names are `MyApp.Cache`, `MyApp.RateLimiter` — via `{:via, Registry, ...}` or `name: __MODULE__`; never bare atoms in umbrella apps | `name: __MODULE__` |
| Supervisors | `MyApp.Supervisor`, subtree supervisors named after their subsystem | `MyApp.Web.Supervisor` |
| Test files | subject + `_test.exs` mirroring source path | `test/my_app/orders/order_test.exs` |

- ⚠️ Guards you define with `defguard` must be named `is_*` by convention; plain boolean-returning functions end in `?`. Don't mix the two conventions in one module.
- Bang convention semantics: `f/1` returns `{:ok, _} | {:error, _}`; `f!/1` returns the value or raises. Never ship a `!` function whose error is a tagged tuple.

## File and module layout

Order inside a module — fixed, mechanical, reviewable:

```elixir
defmodule MyApp.Orders do
  @moduledoc """
  Order lifecycle: creation, payment, fulfilment.
  """

  # 1. behaviour/use/import/require/alias — in that order
  use GenServer
  import Ecto.Query, only: [where: 2]
  require Logger
  alias MyApp.Repo

  # 2. module attributes (constants first, then accumulating registries)
  @max_items 100
  @states [:pending, :paid, :shipped]

  # 3. typespecs
  @type state :: :pending | :paid | :shipped
  @type t :: %__MODULE__{id: Ecto.UUID.t(), state: state()}

  # 4. struct definition (with struct/1 inside if present)
  defstruct [:id, :state]

  # 5. public API — grouped by feature, @doc + @spec each
  @doc "Places `order` into the queue."
  @spec place(t()) :: {:ok, t()} | {:error, term()}
  def place(order), do: ...

  # 6. callbacks / behaviour impls
  @impl GenServer
  def handle_call(...), do: ...

  # 7. private helpers, in call order matching their callers
  defp validate(...), do: ...
end
```

- One top-level module per file; the file path **must** mirror the module name — broken mirroring breaks alias resolution and code navigation.
- ⚠️ `import` shadows: any name imported into a module overrides implicit calls — keep imports at the top so reviewers see the full name surface.

## Formatting — the formatter is law

- `mix format` decides. Never hand-format, never argue spacing in review; if the formatter's output hurts, fix the *code shape* (extract a function), not the format.
- CI runs `mix format --check-formatted`; locally run it on every file you touch.
- 2-space indent everywhere (Elixir standard; no tabs).
- Soft limit **98 columns** (formatter default). The formatter wraps what it can; lines it can't wrap are a signal to extract.
- `.formatter.exs`: set `import_deps` (e.g. `[:ecto, :phoenix]`), `inputs`, and `locals_without_parens` for DSLs — copy the defaults from the frameworks' docs rather than inventing.
- Do not commit code with `# format: skip`-style suppressions — there is no such escape hatch in the standard formatter; restructure instead.

```elixir
# .formatter.exs — a working baseline
[
  import_deps: [:ecto, :ecto_sql, :phoenix],
  inputs: ["{mix,.formatter}.exs", "{config,lib,test}/**/*.{ex,exs}"],
  subdirectories: ["priv/*/migrations"],
  line_length: 98
]
```

- ⚠️ Migrations get `subdirectories` treatment on purpose — generated migration files ship unformatted by frameworks; excluding them avoids format-vs-generate churn.

### Pipeline formatting

```elixir
# ✅ multi-step: each |> on its own line
result
|> validate()
|> normalize()
|> persist()

# ✅ two short steps may stay inline
params |> parse() |> validate()

# ❌ mixed arity soup / wrapping to dodge extraction
foo(bar, baz) |> qux(x, y) |> long_call(arg1, arg2, arg3, arg4)
```

- First pipe segment starts on the line after the subject when the pipeline has 2+ steps.
- Don't mix the pipe with non-flow operators on one line; extract.

## Import discipline

- **Prefer `alias` over `import`** — aliased calls stay greppable (`Order.place(...)` vs bare `place(...)`).
- `import` only small, well-known DSLs, and always with `only:`: `import Ecto.Query, only: [from: 2, where: 2]`. ❌ Unqualified `import Ecto.Query` in a large module.
- Function-scope imports are fine for one-off DSL usage: `import Integer, only: [is_even: 1]` inside a single function.
- Never `import` two modules exporting the same names into one scope.
- `use` only for framework-mandated injection (`use GenServer`, `use MyApp, :controller`) — understand what it injects before adding a new one; `use` is the least transparent tool in the box.

## Multi-clause functions

- Order clauses **specific → general**; the catch-all (`_`, wildcard guards) goes last.
- ⚠️ A catch-all clause placed before any other clause makes the later clauses unreachable — the compiler warns; never silence that warning without deleting the dead clause.
- Prefer multi-clause heads over `if is_map(x)` ladders inside one body — clauses are the dispatch mechanism and show up in stack traces as named failures.
- Keep clause bodies one-liners with `do:` when they fit; otherwise block form. Don't mix `do:` and block forms within one function definition.
- Guards on every clause that narrows types (`when is_binary(s)`) — documents the contract and gives clean `FunctionClauseError`s instead of deep `MatchError`s.

## `with` over nested case

- ✅ `with` flattens happy paths; `else` maps failures once, in one place.
- ❌ `case` inside `case` inside `with` — extract a clause or invert into the `else`.
- Always handle the unmatched-value fall-through (add a catch-all `other ->` or return-shaped `{:error, _} = e -> e`) — see language-core for the gotcha.

## Tagged-tuple conventions

| Return | Meaning | Rules |
|---|---|---|
| `{:ok, value}` | Success with payload | Always exactly 2 elements |
| `{:ok}` / `:ok` | Success, no payload | `:ok` preferred |
| `{:error, atom}` | Known failure kind | Atoms are a closed vocabulary — document them |
| `{:error, %Struct{}}` | Failure with context | When callers need `message`/`cause` |
| `{:error, {:context, reason}}` | Nested failure crossing a stage | One wrapping level max per boundary |

- ❌ `:error` bare (no reason), ❌ 3-tuples, ❌ `{:error, "binary message"}` (unmatchable), ❌ `{:ok, nil}` (means "success or nothing?" — return `{:ok, :none}` or `nil` per contract).
- Success payloads never carry error information (`{:ok, {:error, r}}` ❌).

## Documentation

- **Public API: `@doc` + `@spec`, no exceptions.** `@doc false` deliberately marks non-API publics (e.g. callback shims).
- `@moduledoc` on every non-trivial module: one-line summary, then paragraphs. Blank `@moduledoc false` on internal plumbing modules is acceptable and explicit.
- Docstrings show usage: an `## Examples` block with `iex>` samples that can become doctests (`doctest MyApp.Orders`).
- Specs on callbacks match the behaviour; specs on private functions are optional (prefer clauses that self-document).
- ⚠️ Docs rot — if a change alters behavior, the diff includes the doc change in the same commit.

## Comments

- Comments explain **why** (constraints, history, links to tickets) — never **what** (the code already says what).
- ❌ `# increment counter` above `count = count + 1`. ✅ `# retried separately because the API rate-limits per-minute (see #482)`.
- TODO/FIXME format: `# TODO(keith, 2026-09-02): text` — owner and date, or it won't get fixed.
- No commented-out code in commits — git history is the archive.

## Module attributes

- Compile-time constants at the top: `@max_retries 5`, `@table :cache` — not magic numbers inline. (Semantics and traps: language-core.)
- Namespaced accumulating registries (`Module.register_attribute(..., accumulate: true)`) only when the module genuinely collects declarations (routers, event registries).
- Do not use module attributes as cross-module "shared config" — each module bakes its own copy at compile time; that belongs in application env.
- `@doc false` + `@spec` still on intentional-but-private publics (callback shims) so dialyzer sees them.

## Tests

- Names read as specifications: `test "returns :empty when the cart has no items"` — **returns/does X when Y**.
- `describe` blocks group by function or scenario: `describe "place/1"`.
- One behavior per test; setup/`ExUnit fixtures` over copy-pasted arrange blocks.
- `async: true` whenever the test touches no shared global state (default to true; opt out with a reason).
- Tag slow/external: `@tag :integration`, exclude by default in the fast suite (`test_exclude` config or CI flag).
- Assertions: `assert match?({:ok, _}, result)` for shapes, `assert {:ok, ^order} = ...` pin for identity; ❌ `assert result == {:ok, %{...whole map...}}` brittle mega-comparisons when a subset check communicates the contract.
- ⚠️ Tests that sleep (`Process.sleep(500)`) are flaky-in-waiting — wait on messages/polls instead.

```elixir
defmodule MyApp.OrdersTest do
  use MyApp.DataCase, async: true

  import MyApp.Factory

  describe "place/1" do
    test "returns the order with state :pending when the cart is valid" do
      cart = insert(:cart, items: [build(:item)])
      assert {:ok, order} = MyApp.Orders.place(cart)
      assert order.state == :pending
    end

    test "returns {:error, :empty_cart} when the cart has no items" do
      cart = insert(:cart, items: [])
      assert {:error, :empty_cart} = MyApp.Orders.place(cart)
    end
  end
end
```

- Test module mirrors source path (`lib/my_app/orders.ex` → `test/my_app/orders_test.exs`); one test module per source module unless scenarios warrant splitting.
- Factories over fixtures for data; setup blocks return context maps — keep them small and composable.

## Credo baseline

- `mix credo --strict` passes in CI (strict turns on consistency/readability checks).
- Typical accepted config deltas (via `.credo.exs`), each with a comment justifying: disabled pedantic checks that fight framework DSLs, custom `Credo.Check.Readability` module names if the org adds any.
- Treat warnings as merge-blocking unless a filed exception says otherwise (see below).
- Complement with `mix dialyzer` (or `dialyxir`) in CI where typespecs are maintained — specs that don't match dialyzer are worse than no specs.

## When to deviate — and how to record it

1. **Repo guide wins over this guide, always.** If the repo says something different, follow the repo; this file is the fallback, not a tiebreaker.
2. A deviation is legitimate when: a framework idiom conflicts (e.g. Phoenix generators' file layout), performance measurably requires it, or consistency with an existing subsystem outweighs the rule.
3. Record it *at the deviation site*: `# style deviation: <rule> — because <reason> (<ticket>)`. For repo-wide deviations, propose the change to the repo's own style doc instead of sprinkling exceptions.
4. One-off reviewer judgment calls ("this pipeline of 6 is fine") don't need ledger entries — only *rule* deviations do.

## Quick do / don't

| ✅ Do | ❌ Don't |
|---|---|
| `alias MyApp.Orders` then `Orders.place/1` | `import MyApp.Orders` flooding the namespace |
| Multi-clause `def` for shape dispatch | `cond do is_map(x) -> ... is_list(x) -> ... end` |
| `with` + single `else` for failing happy paths | `case` nested three deep |
| `{:error, :not_found}` documented atoms | `{:error, "Order not found for id #{id}"}` |
| `Logger.info("shipped", order_id: id)` | `Logger.info("shipped order #{id}")` when callers correlate on it |
| `File.stream!` over unknown-size input | `File.read!` then split on a 2GB log |
| `defguard is_status(s) when s in @states` | hand-rolled `def valid?(s)` used inside guards (won't compile) |
| `Keyword.validate!(opts, defaults)` | silently ignoring unknown option keys |
| `mix format` before every commit | PR review arguing about indentation |
| `@impl GenServer` on every callback | bare `def handle_call(...)` hoping arity matches |

## Non-negotiables — top 10

1. `mix format` is law; CI rejects unformatted code.
2. Public functions carry `@doc` + `@spec`.
3. Module names mirror file paths exactly.
4. Errors cross boundaries as `{:ok, _} | {:error, reason}` — exceptions for programmer errors only; never throw.
5. No atoms from untrusted input (`String.to_existing_atom/1` only).
6. No `IO.puts`/`IO.inspect` in library code — `Logger` with metadata.
7. Catch-all clauses last; never a clause after a catch-all.
8. `alias` over `import`; `import` only with `only:`.
9. Money and user-supplied numbers via `Decimal`/parsed types — never raw floats.
10. Secrets and PII never in logs, comments, or test fixtures.
