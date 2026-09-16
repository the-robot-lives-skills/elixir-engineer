# Documentation: ExDoc & Conventions

> How Elixir projects document themselves: `@doc`/`@moduledoc` placement and metadata, reference syntax, doctests, ExDoc config, hexdocs publishing, and the hygiene that keeps docs from drifting.

> Read when: documenting a module or function, wiring doctests, configuring `mix docs`/ExDoc in `mix.exs`, fixing docs warnings or undefined references, publishing to hexdocs, or auditing docs for drift.

## Placement & the metadata surface

```elixir
defmodule MyApp.Token do
  @moduledoc """
  Signs and verifies tokens.

  #{deprecation or intro text — module docs are the module's front page}
  """
  @moduledoc since: "1.2.0"

  @doc """
  Signs claims into a compact token.

  ## Examples

      iex> MyApp.Token.sign(%{"sub" => "u1"}) |> String.length() > 0
      true
  """
  @doc since: "1.4.0"
  @spec sign(claims :: map()) :: String.t()
  def sign(claims), do: ...
end
```

| Attribute | Scope | Effect |
| --- | --- | --- |
| `@moduledoc` | Module | First thing inside `defmodule`. Rendered as the module's description; `false` hides from docs but module stays public. |
| `@doc` | Function/macro | Must sit **directly above** the `def` (nothing between, or it binds to the wrong target). |
| `@typedoc` | Type | Above `@type`/`@opaque`; rendered with the type definition. |
| `@doc since: "1.4.0"` / `@moduledoc since:` | Any | Version annotation, rendered by ExDoc; the standard way to version-gate new API claims. |
| `@doc deprecated: "Use sign/2 instead"` | Function | Renders deprecated in docs **and** makes `mix compile` warn consumers who call it — the mechanism for soft removals. |
| `@doc false` | Function/macro | Hides from docs. ⚠️ **The function remains fully public** — callable from anywhere, still a contract. Use it for behaviour-required plumbing you genuinely can't `defp`; if code is internal, prefer `defp` over hiding a `def`. |

Deprecation lifecycle (soft removal done right):

```elixir
# 1.5.0 — announce: renders deprecated, callers get compile warnings
@doc deprecated: "Use MyApp.Token.sign/2 instead"
def sign(claims), do: ...

# 1.6.0 — changelog gains Deprecated (this cycle) then Removed (next);
#          delete the def only after consumers had a warned cycle.
```

Never jump straight to deletion — the deprecation warning is the migration signal consumers automate against.

Prefer `defp` over `@doc false` on a `def` — because `@doc false` still ships a public function that tests and callers will eventually adopt, while `defp` makes the boundary real.

## Reference syntax in docs

| Write | Links to |
| --- | --- |
| `MyApp.Token.sign/2` | Remote function — always include arity |
| `sign/2` | Function in the current module |
| `t:status/0` | Type defined by `@type status :: ...` |
| `c:init/1` | Behaviour callback |
| `m:MyApp.Token` | Module reference (ExDoc 0.30+; verify) |
| `g:usage` | Guide/extra page by slug (ExDoc `g:` prefix for extras; verify on your ExDoc version) |

- Bare module names (`MyApp.Token`) auto-link when unambiguous; ambiguous or split names need the explicit `m:` form.

```markdown
✅ See `t:MyApp.Token.claims/0` and `MyApp.Token.sign/2`.        → links
❌ See the claims type and the sign function.                     → dead text
❌ [sign/2](MyApp.Token.html#sign/2)                              → hand-built href, rots
```
- ✅ Reference with `t:` for types and `c:` for callbacks — plain `status/0` is not a link.
- ❌ Markdown-style links `[sign/2](MyApp.Token.html#sign/2)` — hand-built hrefs rot; use the reference syntax and let ExDoc resolve.

## Doctests

```elixir
@doc """
Divides two numbers.

## Examples

    iex> MyMath.divide(6, 3)
    2
    iex> MyMath.divide(6, 4)
    1.5
    iex> MyMath.divide(1, 3)
    0.3333333333333333

    iex> MyMath.divide(1, 0)
    ** (ArithmeticError) bad argument in arithmetic expression
"""
```

```elixir
# test/my_math_test.exs
defmodule MyMathTest do
  use ExUnit.Case, async: true
  doctest MyMath                              # every example becomes a test
  # doctest MyMath, import: true             # also import fns, so examples can be bare calls
  # doctest MyMath, only: [:divide], except: [:internal]
end
```

Rules and gotchas:

- Expected output must match `inspect/1` of the result **exactly** — the doctest evaluates the `iex>` line and compares.
- ⚠️ **Float inspect gotcha**: floats print normalized — `1.50` fails (inspect prints `1.5`), `1.0e10` prints as `10000000000.0`, small floats switch to exponent form (`1.0e-10`). Never type expected float output from memory; copy it from a live `iex` session.
- ⚠️ Similarly, empty list vs. keyword list, charlists (`'abc'`), and tuple shapes must be copied verbatim — inspect notation is the contract:

  | Written in expected output | `inspect` actually prints | Verdict |
  | --- | --- | --- |
  | `1.50` | `1.5` | ❌ fails |
  | `1.0e-10` | `1.0e-10` | ✅ (copied) |
  | `{:ok, %User{...}}` | `{:ok, %User{id: 1, name: "k"}}` | ❌ — no `...` shorthand; fields exact |
  | `["a", "b"]` | `["a", "b"]` | ✅ |
- Continuation lines use `...>`; blank line inside a block ends the example.
- Raising examples: `** (ErrorModule) message` — message must match the raise's message prefix.
- `only:`/`except:` take function-name atoms (all arities), not `name/arity`.
- Prefer doctests for **contract examples** (inputs → observable output) — keep stateful or slow scenarios in regular tests; a doctest that mocks or sleeps is the wrong tool.

## ExDoc configuration (mix.exs)

```elixir
def project do
  [
    app: :my_app,
    name: "MyApp",
    version: "1.4.0",
    source_url: "https://github.com/org/my_app",
    homepage_url: "https://myapp.example.com",
    docs: &docs/0,                      # fun so version interpolates lazily
    ...
  ]
end

defp docs do
  [
    main: "readme",                     # landing page key from extras
    extras: [
      "README.md": [title: "Overview"],
      "CHANGELOG.md": [title: "Changelog"],
      "guides/getting-started.md": [filename: "getting-started"],
      "guides/recipes.md"
    ],
    groups_for_extras: [
      Introduction: ~r/README|CHANGELOG|getting-started/,
      Recipes: ~r/guides\/recipes/
    ],
    groups_for_docs: [                  # verify option shape/version on your ex_doc
      "Data types": &(&1[:type] != nil),
      Deprecated: &(&1[:deprecated] != nil)
    ],
    filter_modules: fn module, meta ->
      meta[:config][:doc?] != false     # hide internal/undocumented modules
    end,
    skip_undefined_reference_warnings_on: ["CHANGELOG.md"],
    warnings_as_errors: true,           # verify availability on your ex_doc version
    logo: "assets/logo.svg",
    source_url_pattern: "https://github.com/org/my_app/blob/v#{@version}/%{path}#L%{line}"
  ]
end
```

Notes on the options that bite:

- `main:` must match an extra's key (`"readme"` because `README.md` slugifies to `readme`) or a module name — a wrong value makes hexdocs land on a 404.
- `api-reference` is generated automatically from modules; extras are keyed by their slug (`"CHANGELOG.md"` → `changelog`).
- `groups_for_docs` groups function docs by predicate over doc metadata (`&1[:since]`, `&1[:deprecated]`, `&1[:group]` set via `@doc group: "..."`). Option exists in recent ExDoc; verify exact shape on your version.
- `filter_modules:` controls which modules render at all; umbrella projects use it to keep umbrella-root docs from swallowing sub-apps (or vice versa).
- ⚠️ `skip_undefined_reference_warnings_on:` is a hammer. Every entry silences *all* broken-reference warnings from that file, including the real ones. Keep it to files where prose legitimately isn't code (`CHANGELOG.md` is the classic).
- ✅ Prefer `warnings_as_errors: true` (or CI failing on `mix docs` output) so undefined references **fail the build** — drift gets caught in the PR, not by a reader hitting a dead link. Verify your ex_doc version supports it; if not, grep `mix docs` output for `warning:` in CI.

## Docs warnings policy

- Run `mix docs` in CI on every docs-touching PR; treat `warning:` lines (undefined references, missing docs for public functions when configured) as failures.
- Undefined references usually mean: typo in a reference, renamed function without doc update, or a reference to an unexported/private thing.
- ⚠️ Do not ratchet docs warnings with a suppression list the way you might dialyzer — the list of files with broken refs should stay **empty**; fix each as it appears (docs warnings are cheap to fix).

```yaml
# CI extract: docs build gate
docs:
  runs-on: ubuntu-24.04
  steps:
    - uses: actions/checkout@v4
    - uses: erlef/setup-beam@v1
      with: { elixir-version: "1.19", otp-version: "28" }
    - run: mix deps.get
    - run: mix docs
    - name: Fail on docs warnings
      run: "! mix docs 2>&1 | grep -q 'warning:'"   # remove if ex_doc warnings_as_errors is available
```

## Publishing to hexdocs

```console
mix hex.publish            # builds docs + uploads package AND docs to hexdocs.pm
mix hex.publish docs       # re-publish docs only (after a docs fix, same version)
mix docs                   # local preview — serve the generated doc/ directory
```

- Docs publish automatically with the package unless `docs: false` is set in `package:` — set that only for private/never-documented packages.
- `mix hex.publish docs` only works for a version already published; docs fixes are post-hoc patches, not a substitute for a clean `mix docs` before release.
- Prefer running `mix docs --warnings-as-errors` (or equivalent CI gate) as a release checklist item — because hexdocs errors are public the moment you publish.
- Private apps (not on hex) that still want docs hosting: `mix docs` output (`doc/`) is static — serve it from the same static hosting as the site.

## Writing quality rules

- **Audience-first**: write for the caller deciding *whether and how to call this* — state what it does, what it returns, when it raises, what it costs. Not how it works internally.
- **Examples that compile and are copied verbatim**: every `iex>` block should run in a fresh session (or after the examples above it in the same doc). ✅
  ```elixir
  iex> URI.parse("https://example.com/path?q=1").host
  "example.com"
  ```
  ❌ Pseudocode with undefined variables (`iex> parse(url).host`), or examples depending on app state the reader doesn't have.
- **Document the contract, not the implementation**: "@spec + one example + failure modes" beats a paragraph narrating the algorithm. When the algorithm matters (complexity, batching), state it as a fact, not a tour.
- **Don't document private code**: `defp` needs no `@doc`. Docs on internals are drift magnets and lie about the public surface.
- **Version-gate claims**: new functions, new options, behaviour changes → `@doc since: "1.5.0"`. Re-read docs that mention versions when bumping the floor supported version.
- **Deprecate with a path**: `@doc deprecated: "Use MyApp.Token.sign/2 instead"` always names the replacement and, where relevant, the removal milestone.
- **One concept per example**; use `## Examples`, `## Options`, `## Examples of errors` headings so ExDoc renders scannable sections.
- ✅ Contract-first, compiles verbatim:

  ```elixir
  @doc """
  Parses an ISO 8601 duration string.

  ## Examples

      iex> MyApp.ISO8601.parse_duration("PT1H30M")
      {:ok, %Duration{hour: 1, minute: 30}}

      iex> MyApp.ISO8601.parse_duration("nonsense")
      {:error, :invalid_format}
  """
  ```

  ❌ Implementation-narrated, untestable:

  ```elixir
  @doc """
  This function scans the string with a regex and then builds a Duration
  struct by iterating over the matches, converting hours and minutes...
  """
  ```
- ❌ Filler openers ("This module contains helpers for...") — say what the module *does and for whom*.

## Livebook as executable docs (one paragraph)

`.livemd` notebooks are Markdown files that Livebook (elixir-nx/livebook) renders with runnable, stateful Elixir cells — `Mix.install` for deps means each notebook is self-contained. Prefer them over prose guides when the reader is meant to *experiment* (API tours, data pipelines, visualizations); commit them beside the code or in a `guides/` dir, and recent ExDoc versions can render `.livemd` files as extras (verify your version) so notebook-guides ship with hexdocs.

## Umbrella projects

- Document **per app**: each OTP app under `apps/` gets its own `docs/0` config and its own hexdocs page on publish — umbrella docs are the union of app docs, not one merged tree.
- Shared guides (architecture, conventions) live at the umbrella root as plain markdown or an `ex_doc`-only meta config with `filter_modules: fn _m, _meta -> false end`, if you want a single hosted index.
- ⚠️ A `@doc` reference from app A to a type in app B (`t:Other.token/0`) is fine at runtime but only resolves if the ExDoc run for A can see B's docs — cross-app references across *published* doc sets don't link; prefer module-qualified plain text for cross-app mentions.

## Changelog conventions

- Follow [Keep a Changelog](https://keepachangelog.com): sections `Added / Changed / Deprecated / Removed / Fixed / Security`, newest first, version headers matching the hex version.
- Wire it into docs (`extras: ["CHANGELOG.md"]`) and exempt it from undefined-reference warnings — changelogs quote code, they don't reference it.
- Every `@doc deprecated:` entry gets a matching `Deprecated` entry; every breaking removal gets `Removed` **and** appeared as `Deprecated` one minor version earlier.
- Prefer date + version in each header (`## [1.5.0] - 2026-09-02`) — because support questions arrive as "when did this change".

## Doc-drift hygiene (review checklist)

| Trigger | Check |
| --- | --- |
| Public function changed signature | `@spec` + `@doc` + examples updated; arity-sensitive references (`f/2`) grepped |
| Public function added | `@doc` with compiling example, `@doc since:` on it |
| Function made private/removed | `@doc deprecated:` first (one cycle), changelog `Deprecated` → `Removed`, consumers migrated |
| New module | `@moduledoc` exists, `@doc false` list reviewed (nothing public-but-hidden by accident) |
| New type/callback | `@typedoc`/`@callback` documented; `t:`/`c:` references resolve (`mix docs` clean) |
| Version bump | `since:` claims still true; changelog header added; `mix docs` runs clean |
| Behaviour changed | All `@callback`s documented; `@optional_callbacks` list accurate |

- `mix docs` with warnings-as-errors **in CI** is the enforcement point — manual review catches tone, CI catches rot.
- Prefer reviewing docs in the same PR as the code — because a "docs follow-up" ticket is where accuracy goes to die.
