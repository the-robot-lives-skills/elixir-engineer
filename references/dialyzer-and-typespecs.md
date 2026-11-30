# Dialyzer & Typespecs

> Static analysis for BEAM code: success typing plus optional typespecs — find real bugs, keep false positives low, and read every warning like an error message.

> Read when: wiring `mix dialyzer` into a project or CI, writing or fixing `@spec`/`@type`, decoding a dialyzer warning, deciding suppress-vs-fix, or answering "do we still need Dialyzer now that Elixir ships gradual types?"

## Success typing in three sentences

1. Dialyzer rewrites each function's code into a **success typing**: the set of argument values for which the function can complete without crashing, paired with the range of values it may return — a deliberately optimistic *may-succeed* approximation.
2. It then compares call sites against callees, and implementations against `@spec`s — any call or clause that **cannot** succeed is reported as a genuine bug, not a style opinion.
3. Consequences: analysis is whole-program, needs no annotations, errs toward missing bugs rather than inventing them, and is blinded most by dynamic constructs (atom-to-module dispatch, `apply`, opaque leaks, untyped `:ets` payloads).

Prefer running Dialyzer after compiler and Credo are clean — because its warnings cover type/flow territory the other tools cannot see, and triaging it under a pile of obvious lints wastes signal.

## Typespec syntax — the full surface

### @spec basics

```elixir
@spec to_string?(term) :: boolean()
@spec connect(host :: String.t(), port :: :inet.port_number(), opts: keyword()) :: {:ok, pid()} | {:error, :timeout}
```

- `args :: return` — the `::` separates domain from range; multiple args comma-separated inside parens.
- Unions with `|`: `{:ok, t()} | {:error, reason}`. Spec every return shape you can actually produce — a spec narrower than reality is a lie Dialyzer will catch elsewhere.
- Named args (`port ::` above) are documentation only; unnamed is idiomatic for short specs.
- Default values: a head with `\\ 1` needs its own spec (`@spec f(x) :: t() when x: integer()`) or `...`: `@spec f(...) :: t()`.

### Type variables, `when`, parameterized & remote types

```elixir
@type result(t, e) :: {:ok, t} | {:error, e}            # parameterized @type
@spec wrap(elem) :: result(elem, :too_big) when elem: integer()

@spec normalize(list) :: list when list: [String.t()]    # "same shape in and out"
```

- Unbound lowercase idents in a spec are **type variables** — positions sharing a variable must hold the same type; constrain with `when var: type` after the `::`.
- Multi-head specs are allowed (`@spec f(pos_integer()) :: t()` plus `@spec f(binary()) :: u()`); heads that overlap inconsistently earn `overlapping_contract` — merge into one union spec when in doubt.
- Remote types work anywhere: `:inet.port_number()`, `String.t()`, `Enum.t()`, `GenServer.option()`.

### Lists, ranges, bitstrings

| Type | Meaning |
| --- | --- |
| `list(t)` / `[t]` | Identical. `[t]` preferred in specs for readability. |
| `[]` / `[t, ...]` / `nonempty_list(t)` | Empty / non-empty / non-empty (named form). |
| `maybe_improper_list(t, tail)` | tail is `[]`, a term, or a nested improper list. Charlists etc. need this if tails vary. |
| `keyword()` / `keyword(t)` | `[{atom, t}]` sugar; accepts mixed-keyword lists per Erlang semantics. |
| `1..10` | Integer range literal — a real type. |
| `pos_integer()` / `non_neg_integer()` / `neg_integer()` | Signedness builtins. |
| `binary()` | Any binary, any bit alignment. |
| `<<_::_*8>>` | Byte-aligned binary (a real binary, not a bitstring). |
| `<<_::16>>` | Exactly 16 bits. |
| `<<_::_*4>>` | Bitstring whose size is a multiple of 4. |
| `<<prefix::size(3), _::_*8>>` | 3-bit prefix then whole bytes. |

Prefer `String.t()` over `binary()` in specs — because it documents intent (UTF-8) even though both are the same underlying type.

### Maps

```elixir
@spec opts() :: %{required(:retries) => non_neg_integer(), optional(atom()) => term()}
@spec loose() :: map()                        # any map
@spec shorthand() :: %{retries: pos_integer()} # all-required sugar
```

- `%{required(k) => v, optional(k2) => v2}` — required/optional key patterns; mixing literal keys with `optional(atom()) => term()` is the standard "options map" shape.
- Map specs are **open**: unspecified keys are always allowed. There is no closed-map type — a struct type is the closest thing.
- Pattern style `%{retries: t}` is sugar for `%{required(:retries) => t}`.

### Structs

```elixir
@type t :: %__MODULE__{id: pos_integer(), name: String.t()}
@spec coerce(%{optional(atom()) => term()}) :: %__MODULE__{}
@spec handle(%_{id: pos_integer()}) :: :ok   # %_{} matches ANY struct
```

- `%__MODULE__{...}` lives inside the defining module; remote structs by full name (`%MyApp.User{}`) work in specs too.
- Unlisted fields are implicitly `term()` — a spec claiming `%__MODULE__{}` as a return type promises nothing about any field.
- `%_{}` / `%_{field: t}` = wildcard struct types; rare, useful for "any struct with this field".

### Functions, the builtins you actually use

```elixir
@spec reduce([elem], acc, (elem, acc -> acc)) :: acc
@spec mapper() :: (String.t() -> integer())
```

- Zero-arity funs need the parens: `(() -> :ok)`.
- `fun()` = any function; `( ... -> any)` equivalent.

| Builtin | Meaning / use |
| --- | --- |
| `term()` | Any value. Prefer precise types; reserve for genuinely opaque payloads. |
| `no_return()` | Function never returns (always raises/exits/loops). Return position only. |
| `none()` | Empty type. Argument position = "never called with anything" (e.g. a raise-only function's inputs). |
| `arity()` | `0..255`. |
| `module()` | `atom() | tuple()` — atoms in practice. |
| `mfa()` | `{module(), atom(), arity()}`. |
| `as_boolean(t)` | Argument accepts `t`; callers may rely on truthiness only, so the spec'd return coerces to boolean. |
| `iodata()` / `iolist()` | Concatenable binary/list trees; `iodata` allows a top-level binary, `iolist` does not. |
| `charlist()` | `list(char())`. |
| `identifier()` | `pid() | port() | reference()`. |
| `timeout()` | `:infinity | non_neg_integer()`. |
| `struct()` | Any struct map. |

### Higher-order specs — gotchas

- The `(args -> ret)` form has *no bound* on extra info: Dialyzer checks the fun's spec against actual funs passed only via the enclosing contract.
- ⚠️ `fun()` (untyped) as an argument type disables most checking on that argument — prefer full `(a -> b)` arrows.
- Specing funs *returned* from your function lets Dialyzer verify call sites through your factory: `@spec adder(integer()) :: (integer() -> integer())`.

## @type, @typep, @opaque

```elixir
@type status :: :ok | :error                      # public, linkable as t:status/0
@typep raw :: {non_neg_integer(), binary()}       # module-private
@opaque token :: %{jwt: binary(), exp: integer()} # public name, hidden structure
```

- **@type** — exported, documented, usable remotely (`MyMod.status()`). Default for shared vocabulary.
- **@typep** — private alias for spec readability; not exported. ⚠️ Referencing a `@typep` from an exported `@spec` of a *remote* module's surface (e.g. a callback spec) is a leak — Dialyzer/the compiler will flag undefined type from outside.
- **@opaque** — design intent: clients may hold and pass the value, and call your API on it, but must not pattern-match, guard, `Map.put`, or inspect its internals. The representation becomes swappable.

⚠️ **Opaque pain in practice** — Dialyzer reports `call_without_opaque` / `opaque_match` / `opaque_guard` when:
- your own code or tests match on internals (`%MyMod.Token{jwt: j} = tok`);
- opaque values cross boundaries that widen them (`:ets.insert(:t, tok)` then read back as `term()`);
- the defining app isn't in the PLT, so the type degrades to `term()` and every consumer warning misfires.

✅ Keep opaque types genuinely encapsulated; expose constructors, predicates, and accessors instead.
❌ `@opaque` a struct and then pattern-match it in tests "just this once" — that's the exact violation the type exists to prevent.

## Callbacks

```elixir
defmodule MyApp.Store do
  @callback init(opts :: keyword()) :: {:ok, state :: term()} | :ignore
  @callback fetch(state :: term(), key :: String.t()) :: {:ok, term()} | {:error, :not_found}
  @macrocallback slot(arg :: Macro.t()) :: Macro.t()
  @optional_callbacks fetch: 2   # arity list, not spec list
end
```

- `@optional_callbacks [name: arity, ...]` declares callbacks implementations may skip — silences Dialyzer's `undefined_behaviour_func`-style complaints and ExDoc's missing-callback noise. The behaviour module should still make runtime calls defensive (`Kernel.function_exported?/3` or default path).
- `@impl true` (implementation side) is compile-time only: it verifies the function name+arity is a callback of the adopted behaviour. It checks **nothing about types** — pair `@impl` with a spec matching the `@callback`.
- Prefer adopting behaviours with `@behaviour` + `@impl` over duck typing — because both Dialyzer and the compiler then check the contract's shape before runtime.

## Doc-visible type references

In `@doc`/`@moduledoc`/`@typedoc`, these render as links: `t:status/0`, `c:init/1` (callbacks), `MyApp.Store.fetch/2`, `m:MyApp.Store` (module reference). Guides/extra pages: `g:usage` (ExDoc extra reference; verify the `g:` prefix is available in your ExDoc version). Undefined references become `mix docs` warnings — see the documentation reference for policy.

## dialyxir usage

```elixir
# mix.exs deps
{:dialyxir, "~> 1.4", only: [:dev, :test], runtime: false}
```

```console
mix dialyzer                       # build PLT on first run (slow: minutes), then check
mix dialyzer --format short        # one line per warning — feed to editors/agents
mix dialyzer --format github       # CI annotation format
mix dialyzer --format raw          # raw Erlang strings, for scripts
mix dialyzer --list-unused-filters # shows stale ignore-file entries
```

Project config (inside `def project`):

```elixir
dialyzer: [
  plt_add_apps: [:mix, :ex_unit],          # apps your tests/code need beyond deps
  plt_file: {:no_warn, "priv/plts/project.plt"},  # keep PLT out of `_build` warnings
  flags: [:unmatched_returns],             # opt-in extra warnings
  ignore_warnings: ".dialyzer_ignore.exs"  # filter file (verify exact option name/format on your dialyxir version)
]
```

- **PLT** (Persistent Lookup Table) = cached analysis of OTP + deps' success typings. Rebuild cost is per *ecosystem version*, not per commit.
- `plt_add_apps:` for apps not in your dep tree but referenced (`:mix`, `:ex_unit`, host apps in umbrellas). Missing apps surface as `unknown_function`/`unknown_type` noise.
- CI: cache `priv/plts` keyed on `runner-os + elixir-version + otp-version + hashFiles('mix.lock')`; PLT invalidates only when those change.
- Umbrella: `mix dialyzer` at the root analyzes **all apps together** against one PLT — the right default, since cross-app calls are exactly what per-app runs miss. ⚠️ Per-app PLT builds in CI but warnings surfacing only at the root means cross-app contracts were unchecked; pick one shape and keep it.
- ⚠️ Upgrading Elixir/OTP or changing `mix.lock` mid-branch invalidates the cache — make the key hash what the PLT actually depends on, not the commit SHA (a SHA key re-opens the PLT for every commit you cache separately and can bloat storage).

### Common flags

| Flag | Effect | Default advice |
| --- | --- | --- |
| `:unmatched_returns` | Warn when a return value is silently ignored | On for apps (off for scripts — too noisy) |
| `:error_handling` | Warn on clauses that can't match due to OTP error returns | Off unless chasing a specific class of bug — noisy |
| `:underspecs` / `:overspecs` | Spec narrower/wider than inferred typing | Off — massive noise, use ad hoc |
| `:no_...` family (`:no_return`, `:no_match`, `:no_unknown`, …) | Suppress a warning *class* globally | Off — too blunt; suppress at function level with a reason |

## Decoding common warnings

| Warning (dialyxir name) | What it means | Typical fix |
| --- | --- | --- |
| `pattern_match` | "The pattern can never match the type" — a clause's args are impossible given upstream success typing | Fix arg order/shape; or widen the upstream `@spec`; or delete the dead clause |
| `pattern_match_cov` | Clause fully shadowed by earlier clauses | Delete it (or reorder if intent was priority) |
| `no_return` | Function has no successful path — always raises/exits or loops | Trace the raise; only if intentional, spec it `:: no_return()` |
| `no_match` | A literal/pattern can never match (e.g. matching `:error` against an `integer()`-typed arg) | Fix the pattern or the spec that made it impossible |
| `call_to_missing` | Called function doesn't exist in target module (typo, wrong arity, atom-built module name) | Fix the name; for dynamic modules accept you've exited Dialyzer's reach |
| `call` | "breaks the contract" — args can't satisfy callee `@spec` | Fix call site; if callee spec is wrong, fix that |
| `invalid_contract` | The `@spec` itself is malformed (unknown type, bad arity, invalid range) | Fix the spec |
| `contract_not_equal` / `contract_subtype` / `contract_supertype` | Implementation's success typing diverges from spec | Align: usually the impl is wrong; if the spec is aspirational, implement up to it |
| `extra_range` / `missing_range` | Spec allows returns the impl can't produce / impl produces returns the spec omits | Trim the spec union / add the missing return shape |
| `guard_fail` | Guard can never succeed given inferred arg types | Fix guard or upstream types |
| `unknown_function` / `unknown_type` | Symbol absent from PLT — missing `plt_add_apps`, macro-generated code, typo | Add app to PLT / include generated sources; don't blanket-ignore |
| `call_without_opaque` / `opaque_match` / `opaque_guard` | Opaque type's internals touched | Encapsulate behind the owning module's API |
| `overlapping_contract` | Multiple `@spec`s for one function overlap inconsistently | Merge into one spec with unions |
| `callback_spec_type_mismatch` / `callback_type_mismatch` | Implementation's callback spec/body diverges from behaviour's `@callback` | Make impl spec match the behaviour |

⚠️ Dialyzer warnings are **certain about impossibility, not about cause** — the flagged line is where contradiction surfaces, often several calls from where the wrong type was born. Follow the quoted types, not just the line number.

### A warning, decoded

```console
lib/my_app/queue.ex:42:call
The function call will not succeed.

MyApp.Queue.push(%{size: 1}, :high)

breaks the contract (MyApp.Queue) push(t(), priority()) ::
  :ok when t: %MyApp.Queue.Item{size: pos_integer()}, priority: :low | :normal
```

Parse it left to right: `file:line:warning-name`, the offending literal call, then the quoted contract with types expanded. Here `%{size: 1}` is a plain map while the spec demands `%MyApp.Queue.Item{}` — the bug is the caller's raw map, and line 42 is only where the contradiction surfaced.

## False-positive playbook & suppression

When a warning is wrong, work through:

1. **Spec drifted from reality** — the #1 "false positive" is a true positive about the spec. A spec narrower than any reachable reality poisons every caller's analysis. Fix the spec.
2. **Opaque leakage** — restructure to the owning module's API; if the leak is legitimately required, the type should not be opaque.
3. **Dynamic dispatch** — `String.to_atom(mod) |> apply(f, args)` is invisible; Dialyzer knows nothing of the target. Either type it as a boundary (`term()` in/out) or keep an explicit dispatch table it can see.
4. **Structs via `%{__struct__: M}` / maps** — success typing knows structs from `defstruct` in the PLT; hand-rolled struct-shaped maps and `Map`-module round-trips (`Map.put(struct, ...)`) can degrade types. Use struct literals or add explicit types at the boundary.
5. **Behaviours/protocols** — callback bodies dispatched dynamically, or protocol impls, may show `unknown`/missing warnings when one side isn't in the PLT. Ensure both apps are analyzed; protocols in particular need the impl apps present.
6. **Macros/generated code** — include generated sources in the analysis (`mix compile` before `mix dialyzer`; some projects analyze `lib` + generated `priv` paths) so symbols exist rather than suppressing `unknown`.

### Suppression that matches reality

```elixir
# Precise: function-level, with the reason written down
@dialyzer {:nowarn_function, boot: 1}
# Module-level (attribute at module top): applies to the whole module
@dialyzer {:nowarn_function, handle_info: 2}
```

- `@dialyzer {:nowarn_function, name: arity}` above the function → that function; at module top → whole module. Long form `{:nowarn_function, {:name, 1}}` identical.
- ✅ Suppress the *narrowest* scope with a one-line comment stating why the warning is false — the comment is the audit trail.
- ❌ Don't suppress a whole module because one function needs it.
- ❌ Don't drop a broad flag (`:no_return`) into `flags:` to silence one function — class-level suppression hides future real bugs of that class.
- Keep the ignore file honest: `ignore_warnings` entries should each carry why (as a comment if format allows — verify format for your dialyxir version), and CI should run with unused-filter listing enabled so stale entries die instead of accreting.
- Rule: **fix the spec > narrow suppression > ignore file > global flag.** Escalate only when the lower rung would be a lie.

## Specs don't run at compile time

- `@spec`/`@type`/`@opaque` are metadata. The Elixir compiler checks only that they're syntactically valid and that referenced types exist; it does **not** compare them to your implementation.
- Verification is entirely Dialyzer's job — a spec'd function with a failing contract passes `mix compile` and `mix test` happily until Dialyzer runs.
- What the compiler *does* check for free: `@impl true` (name+arity is a real callback of the adopted behaviour), `@behaviour` adoption, undefined remote types in specs.
- Therefore: a PR that adds specs but never runs `mix dialyzer` locally or in CI has added documentation, not verification.

## The set-theoretic types direction (as of 2026-09)

Elixir is shipping gradual set-theoretic typing incrementally in the compiler:

- **1.17–1.18** — type checking of **patterns and guards**: the compiler infers types from patterns, guards, and `defstruct`, and warns when a clause cannot match, a struct field is unknown, or a call is impossible. (1.18 is the milestone usually cited for "pattern type-checking".)
- **1.19** — data-flow-based inference: types flow across clauses and through calls to functions with specs; call sites are checked against the callee's typespec, and inferred types warn without any annotations.
- **1.20 (roadmap; verify release state as of 2026-09)** — the "officially gradually typed" milestone: all language constructs inferred and checked without annotations; inference covers the whole surface and cross-module flows.
- Interplay with Dialyzer — who checks what:

  | Check | Compiler (1.18+) | Dialyzer |
  | --- | --- | --- |
  | Impossible pattern/clause within a module | ✅ | ✅ |
  | Call site vs callee `@spec`, cross-module | growing (1.19+) | ✅ |
  | `no_return` propagation, opaque leaks, dead flows across apps | ❌ (verify per release) | ✅ |
  | Zero setup, runs at compile | ✅ | needs PLT + CI |

- Compiler inference and success typing are **not the same** — the compiler warns on *impossible* patterns/calls it can prove; Dialyzer's whole-program success typing additionally chases dead code paths, `no_return` flows, and opaque violations across apps.
  - **Specs remain the contract surface you author.** Inference checks consistency; specs declare intent — public API shapes, `no_return` guarantees, opaque boundaries. Docs and consumers still read specs.
  - Expect growing overlap: some Dialyzer warnings will become redundant; plan to *ratchet* ( retire warnings the compiler now covers) rather than drop Dialyzer on day one.

## CI wiring

```yaml
# .github/workflows/ci.yml (extract)
dialyzer:
  runs-on: ubuntu-24.04
  steps:
    - uses: actions/checkout@v4
    - uses: erlef/setup-beam@v1
      with:
        elixir-version: "1.19"   # pin same versions as local dev
        otp-version: "28"
    - uses: actions/cache@v4
      with:
        path: priv/plts
        key: plts-${{ runner.os }}-${{ matrix.otp }}-${{ matrix.elixir }}-${{ hashFiles('mix.lock') }}
    - run: mix deps.get
    - run: mix compile --warnings-as-errors
    - run: mix dialyzer --format github
```

Policy decisions, in order of maturity:

| Repo state | Gate merges on dialyzer? |
| --- | --- |
| Zero warnings today | Yes — red CI on any new warning |
| Existing warning backlog | Gate via baseline ignore file + ratchet: new warnings fail, backlog shrinks each sprint |
| Legacy, no budget | Run as non-blocking report; revisit once compiler type warnings (1.18+) shrink the surface |

- Never introduce Dialyzer as blocking on a repo that currently fails — you will teach the team to suppress instead of fix.
- Prefer `--format github` in CI — because warnings render inline on the PR where review happens.
- Run `mix compile` before `mix dialyzer` in the same job — PLT building needs compiled beams of deps and your app.
