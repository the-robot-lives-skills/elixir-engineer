# Version Compatibility & Changes: OTP / Erlang / Elixir

> Which Elixir + OTP versions pair, what each release changed, and how to migrate code across version floors without breaking production.

> Read when: bumping `elixir:` / OTP requirements in mix.exs, triaging deprecation warnings after an upgrade, porting Logger backends / legacy guards / regexes / struct-update syntax across versions, or deciding which stdlib API is safe to call on a given version floor.

## Compatibility Matrix

| Elixir | Supports OTP | Released | One-line identity |
|---|---|---|---|
| 1.20.x | 27–29 | 2026-06 | Officially gradually typed: compiler infers + checks ALL constructs, no annotations needed |
| 1.19.x | 26–28 — OTP 28 requires **28.1+** | 2025-10 | Type-checked protocol dispatch, lazy compile-time code loading, 2–4x compile speedups |
| 1.18.x | 25–27 (1.18.4: preliminary OTP 28) | 2024-12 | First set-theoretic type checking of patterns; built-in `JSON`; OTP 27 |
| 1.17.x | 25–27 | 2024-06 | `Duration` struct, `Date.shift/2`; dropped OTP 24 |

⚠️ **OTP 28.0 is incompatible with Elixir 1.19** (regex internal representation changed); Elixir 1.19 requires **OTP 28.1+**. And 1.18.4's OTP 28 support is *preliminary* — do not pin 1.18 + OTP 28 in production.

### Support policy (Elixir core, verified 2026-09)

- Bug fixes: **latest minor only** (only the current `1.20.x` line gets bug fixes).
- Security fixes: **last 5 minors**.
- Breaking removals happen **only in a v2.0 major**; the team states there are **"no plans for a major v2 release"** — but deprecations *do* still turn into compile errors across a minor boundary (1.19 deprecations → 1.20 errors).
- OTP moves faster: legacy guards warn in OTP 29 and are **removed in OTP 30** — do not assume Elixir's gentle cadence applies to the VM.

### Choosing a target (2026-09)

- **New app**: Elixir 1.20 + OTP 29 — full compiler type checking and locked-down/post-quantum defaults from day one.
- **New library**: floors **Elixir `~> 1.17` / OTP 25** unless you need newer features — widest honest support, proven by a CI matrix.
- **Existing codebase**: move one compat-matrix row at a time; never bump Elixir + OTP + deps in a single merge.

## Checking Your Toolchain

```bash
elixir --version   # prints OTP + Elixir, e.g. "Erlang/OTP 29 [erts-17] | Elixir 1.20.4"
mise current       # resolved erlang/elixir pins for this repo
```

⚠️ Diagnose first, upgrade second: an unfamiliar codebase's warnings usually identify its historical floor. Fix what the *installed* version warns about before bumping anything.

## Version Headlines

| Release | Date | Headlines |
|---|---|---|
| Elixir 1.20.4+ | 2026-06-03 | Gradual set-theoretic types on **all** constructs without annotations; finds verified bugs + dead code; `dynamic()` with narrowing; typed guards/clauses/conditionals; faster multi-core compile; `:module_definition` compiler option (`:interpreted` mode) |
| Elixir 1.19 | 2025-10-16 | Protocol dispatch type checking; anonymous-fn type inference; **lazy code loading during compile** (2x+); `MIX_OS_DEPS_COMPILE_PARTITION_COUNT` parallel dep compiles (up to 4x); OTP 28 support; OpenChain SBoMs (CycloneDX/SPDX) |
| Elixir 1.18 | 2024-12-19 | Set-theoretic type checking of **patterns**; built-in `JSON` module; OTP 27 support; built-in `:dbg` |
| Elixir 1.17 | 2024-06 | `Duration` struct; `Date.shift/2`; dropped OTP 24 |
| OTP 29.0 | 2026-05 | `-unsafe` attribute (default warnings); JIT for little-endian binary segments; post-quantum TLS/SSH defaults; SSH daemon + SFTP lockdown; legacy-guard / old-catch warnings (removal in 30) |
| OTP 28.0 | 2025-05 | Priority messages; PCRE2; map-based `:sets` (ordering changes); atom 255-byte limit lifted; smarter errors/shell |
| OTP 27 | 2024-05 | Native `:json` module; docs bundled with OTP (EEP-59); triple-quoted strings |
| OTP 26 | 2023-05 | Duplicate dynamic map keys raise; new terminal shell (verify) |

Deep-dive docs: gradual set-theoretic types — `hexdocs.pm/elixir/gradual-set-theoretic-types.html`; formal background — arXiv 2306.06391.

## Elixir Migrations: 1.17 → 1.20

### Elixir 1.17 (2024-06)

| Change | What breaks | What to do |
|---|---|---|
| `Duration` struct + calendar-aware shifting | — | Prefer `Date.shift/2` over hand-rolled month math; `Date.add/2` remains days-only |
| Dropped OTP 24 | Builds on OTP 24 fail | Move to OTP ≥ 25 before bumping Elixir |

```elixir
Date.add(~D[2026-01-31], 1)          # days only → ~D[2026-02-01]
Date.shift(~D[2026-01-31], month: 1) # calendar-aware → ~D[2026-02-28] (clamped)
Date.shift(datetime, hour: 25)       # DST-safe across zones
```

### Elixir 1.18 (2024-12)

| Change | What breaks | What to do |
|---|---|---|
| Set-theoretic type checking of **patterns** | Impossible clauses, mismatched map/key patterns now warn at compile time | Fix the flagged patterns — they are real bugs far more often than false positives |
| Built-in `JSON` module | — | On a 1.18+ floor, swap Jason → `JSON` where you don't need custom encoder machinery; Jason stays fine otherwise |
| OTP 27 support; built-in `:dbg` | — | Use `:dbg` for tracing instead of pulling a tracing dep |
| 1.18.4: preliminary OTP 28 | Regex repr mismatch on 28.0 | Treat as bridging only — 1.19 + OTP 28.1 is the real pairing |

### Elixir 1.19 (2025-10)

| Change | What breaks | What to do |
|---|---|---|
| **Lazy code loading** during compilation (2x+ faster builds) | Macros/plugins that spawn or reference sibling modules *at compile time* now hit undefined-module errors | `Code.ensure_compiled!/1` before compile-time spawning; `@compile {:autoload, true}` on `@on_load` modules; `Kernel.ParallelCompiler.pmap/2` for parallel compile-time work |
| Parallel dep compiles | — | CI: `MIX_OS_DEPS_COMPILE_PARTITION_COUNT=$(nproc) mix deps.compile` for up to 4x |
| Anonymous-fn + protocol-dispatch type checking | Wrong-arity closures and protocol/impl mismatches surface as warnings | Fix, don't suppress |
| OTP 28 support: struct `__escape__/1` (verify); **regexes invalid as `defstruct` defaults** | `%User{pattern: ~r/foo/}` fails to compile | Default fields to literals / `init`-built values; construct regexes at runtime |
| OpenChain-certified signed SBoMs (CycloneDX/SPDX) | — | Generate in release CI for supply-chain compliance |

**Hard deprecations (⚠️ all become compile errors in 1.20):**

| Deprecated | Replacement |
|---|---|
| Line-break chars other than `\r` / `\r\n` inside strings/sigils | Remove / normalize the control char |
| `on_undefined_variable: :warn` compiler option | Fix undefined variables or `String.to_atom`-style indirection explicitly |
| `File.cp/3` + `File.cp_r/3` third-arg callback | Drop the callback; handle errors explicitly (no direct replacement — verify) |
| `%User{u | name: "x"}` struct update without prior pattern match | Bind first: `%User{name: _} = u` then `%{u \| name: "x"}` |
| `ParallelCompiler` calls without `return_diagnostics: true` | Pass the option |
| `config :logger, :backends, [...]` | Configure `:logger` handlers (`config :logger, :default_handler`) |
| `:default_task` / `:preferred_cli_env` / `:preferred_cli_target` | `def cli do [...] end` in mix.exs |
| `mix do a, b` | `mix do a + b` |

**Soft deprecations** (warn; port opportunistically): `Node.start/2-3` positional args → keyword form; `--no-protocol-consolidation` → `--no-consolidate-protocols`; `mix compile.protocols` is now a no-op (consolidation runs by default).

Grep checklist before moving past 1.19 — drive every hit to zero:

```bash
grep -rn "ParallelCompiler" lib/       # async/1 usage + return_diagnostics option
grep -rn ":backends" config/           # Logger backend config
grep -rnE "%[A-Z][A-Za-z0-9_.]*\{[a-z_][A-Za-z0-9_]* \|" lib/   # unpinned struct update
grep -rn "on_undefined_variable" .     # compiler options
grep -rn "File.cp" lib/                # third-arg callbacks
grep -rn "preferred_cli_env\|default_task\|preferred_cli_target" mix.exs
```

### Elixir 1.20 (2026-06)

| Change | What breaks | What to do |
|---|---|---|
| **Officially gradually typed** — inference + checking of ALL constructs, zero annotations required; reports verified bugs and dead code | Long-silent bugs and dead branches surface as compile diagnostics | Read compiler output as your new type-check pass; let guards/pattern matches narrow `dynamic()`; write type-directed clauses instead of scattering casts |
| Faster multi-core compile; `:module_definition` option (`:interpreted` mode) | — | Nothing required; option is a tooling hook (verify use) |
| `File.stream!` **argument order swapped** | Old-order calls misbehave | Update call sites to the new order (verify exact positions) |
| Dynamic bitstring size needs pin | `<<x::size(var)>>` errors | `<<x::size(^var)>>` |
| `Kernel.ParallelCompiler.async/1` removed | — | Use `pmap/2` |
| **All `Logger.*_backend` functions removed** | `Logger.add_backend/1`, `remove_backend/1`, `configure_backend/2` raise | Migrate to `:logger` handlers; escape hatch: hex `:logger_backends` package wraps legacy backends |
| `Logger.enable/1` / `Logger.disable/1` removed | Per-process level toggling breaks | `Logger.put_process_level/2` / `Logger.delete_process_level/1` |
| `xref: [exclude: ...]` | Silently ignored | `elixirc_options: [no_warn_undefined: ...]` |
| Raw `\r` (CR) disallowed in strings / comments / after `?` | Parser errors on CRLF-only files | Strip bare CR (`dos2unix` / `mix format`) |
| `require M` no longer expands macros at the requiring module's compile time | Code assuming eager expansion at require time | Invoke macros explicitly where you need their expansion (verify precise semantics) |
| 1.19 line-break-in-string deprecation | Now an **error** | Normalize control chars in strings/sigils |

Grep checklist when landing on 1.20:

```bash
grep -rn "_backend" config/ lib/               # Logger backend fns + config
grep -rn "ParallelCompiler.async" lib/         # → pmap/2
grep -rn "xref:" config/ mix.exs               # → elixirc_options
grep -rn "File.stream!" lib/                   # swapped arg order
grep -rnE "size\([a-z_][A-Za-z0-9_]*\)" lib/   # unpinned bitstring sizes — review hits
```

### Elixir 1.16 (2023-12) — context (verify fine points)

| Change | What breaks | What to do |
|---|---|---|
| **Diagnostics spans**: compiler errors/warnings highlight the full syntax span, not a single token | — | Nothing; error output becomes far more readable |
| Warning-precision improvements | New warnings on previously-accepted code | Fix flagged code — usually real |

### Elixir 1.15 (2023-06) — context (verify fine points)

| Change | What breaks | What to do |
|---|---|---|
| Compile-speed rework (smarter recompilation tracking) | — | Faster cycles; `mix clean` if stale-artifact oddities appear after very old→new jumps |
| `Code.with_diagnostics/2` | — | Programmatic capture of compile diagnostics (build tooling) |
| `mix format --migrate` | — | Mechanical migration to current syntax idioms; run on a dedicated commit and review the diff |
| OTP 26 support | — | Oldest realistic pairing for modern stacks is Elixir 1.15 + OTP 24–26 (verify) |

## OTP Changes: 26 → 29

### OTP 29.0 (2026-05)

| Change | Impact | Action |
|---|---|---|
| `-unsafe` attribute: default warnings for known-unsafe operations | New warnings everywhere unsafe ops live | Fix or explicitly annotate intent |
| JIT for little-endian binary segments | Faster binary construction/appending on x86-64/ARM64 | Free perf; re-benchmark hot binary code |
| **cwd moved LAST in the code path** | Releases/scripts relying on cwd-relative beam loading break | Use explicit absolute paths; audit `code:get_path` assumptions |
| 32-bit Windows removed | — | Irrelevant to server targets |
| **SSH daemon shell/exec + SFTP disabled by default** | Erlang SSH daemons no longer grant remote shell or file transfer out of the box | Re-enable subsystems explicitly if truly needed (security-positive default) |
| Post-quantum defaults: TLS `x25519mlkem768`, SSH `mlkem768x25519-sha256` | Legacy peers may fail key exchange | Pin groups/kex for old peers |
| Old `catch` warns; `and`/`or` warn obsolete; **legacy guards (`list/1`, `tuple/1`, …) warn — removed in OTP 30** | Warnings now, hard errors next major | Port `list/1` → `is_list/1` etc.; old catch → `try ... catch`; silence only via `nowarn_deprecated_catch` as a stopgap |
| Match-alias + var-export patterns warn | — | Modernize pattern syntax (verify forms) |
| Native records experimental | — | Do not depend on yet |

OTP 29 adoption checklist: rebuild clean and triage the new `-unsafe`/legacy warnings; audit the SSH/TLS peer matrix before rollout (post-quantum kex + daemon lockdown); confirm no release tooling assumes cwd in the code path; port legacy guards and old `catch` now — OTP 30 removes them.

### OTP 28.0 (2025-05)

| Change | Impact | Action |
|---|---|---|
| **`:re` PCRE → PCRE2** | Subtle behavior diffs; some patterns/flags act differently or fail | Audit every `:re` / `Regex` pattern + option set; run the regex suite on 28; ⚠️ 28.0 broke Elixir 1.19 — use **28.1+** |
| `:sets` default is map-based | Set iteration / `to_list` **ordering changes** | Never rely on set element order; sort before asserting or diffing output |
| Atom **255-byte limit lifted** | Long atoms now legal | Still NEVER `String.to_atom/1` on user input — the atom table remains unbounded and append-only |
| `public_key` ASN.1 internals replaced | Code touching ASN.1 internal records/structures breaks | Use the public API only |
| Priority messages; comprehension improvements; smarter errors/shell | — | Adopt opportunistically (verify exact APIs) |

OTP 28 adoption checklist: run the full regex suite (PCRE2); grep for order-reliant `MapSet`/`:sets` assertions and sort before comparing; confirm the Elixir pairing (1.19 needs **28.1+**, not 28.0); check no code reads `public_key` ASN.1 internals; re-verify atom-generation code paths even though the byte limit is gone.

### OTP 27 (2024-05)

| Change | Impact | Action |
|---|---|---|
| Native `:json` module | JSON encode/decode with no dep | Use on OTP 27+; keep Jason for OTP ≤ 26 floors |
| Docs bundled with OTP (EEP-59) | `erl -man` and doc lookups change | Update tooling/docs scripts |
| Triple-quoted strings (`'''...'''`) | — | Handy for raw literals in Erlang; Elixir heredocs unchanged |
| Adjacent string-literal concatenation deprecated (verify) | Warnings | Concatenate explicitly with `++` |

OTP 27 adoption checklist: try `:json` on the OTP-27-only path (keep Jason behind feature detection for older floors); update docs tooling for EEP-59 bundled docs; fix adjacent-string warnings.

### OTP 26 (2023-05) — mostly (verify)

| Change | Impact | Action |
|---|---|---|
| Duplicate **dynamic** map keys now raise `BadMapError` (literal duplicates were already compile errors in Elixir) | `%{k => v1, k => v2}` with computed `k` used to silently keep the last value — now raises | Audit dynamic map construction (verify) |
| New interactive shell (line editing, autocomplete) | Old-shell automation / expect-style scripts | Update interactive tooling (verify) |
| `maps:iterator/2` ordered iteration | — | Use for deterministic map traversal (verify) |

OTP 26 adoption checklist: audit dynamic map construction for duplicate keys; update any expect-style automation that drove the old Erlang shell.

## Sources

- Elixir changelogs/announcements per version — hexdocs.pm/elixir
- OTP release notes + per-major compatibility docs — erlang.org/doc
- Gradual set-theoretic types: hexdocs.pm/elixir/gradual-set-theoretic-types.html; theory: arXiv 2306.06391

## Common Upgrade Failure Signatures

| Symptom | Cause | Fix |
|---|---|---|
| Undefined-module / `is not loaded and could not be compiled` errors during compile of a macro-heavy project | Elixir 1.19 lazy code loading | `Code.ensure_compiled!/1` before compile-time use; `@compile {:autoload, true}` on `@on_load` modules |
| Regex crashes / wrong matches right after an OTP 28 bump | PCRE2 migration — or Elixir 1.19 on OTP **28.0** | Re-test patterns; pair Elixir 1.19 with OTP **28.1+** |
| Set-equality / ordering assertions failing after OTP 28 | `:sets` map-based default changed ordering | Sort sets before comparing; never assert raw order |
| `Logger.add_backend/1 is undefined` (or any `*_backend` fn) | Elixir 1.20 removal | `:logger` handlers, or the `:logger_backends` hex escape hatch |
| `%User{u \| ...}` rejected: "expected to be invoked with a variable previously pattern matched" | 1.19 struct-update deprecation | Bind the struct via pattern match before updating |
| `<<x::size(n)>>` compile error | Elixir 1.20 pin requirement | `<<x::size(^n)>>` |
| Parse error at a bare `\r` in a string/comment/`?` char | Elixir 1.20 CR rules | Normalize CRLF/bare-CR files (`dos2unix`, `mix format`) |
| `BadMapError` from a map build after an OTP 26 bump | Duplicate *dynamic* keys now raise | De-duplicate keys before construction (verify) |
| SSH daemon connects but no shell / no SFTP after OTP 29 | Shell/exec + SFTP disabled by default | Enable the subsystems explicitly, deliberately |
| TLS/SSH handshake failures with legacy peers after OTP 29 | Post-quantum kex defaults | Pin allowed groups/kex for old peers |
| Beam/app not found at runtime after OTP 29 | cwd moved last in code path | Load via explicit absolute paths |
| Warnings for `list/1`, `tuple/1`, old `catch`, `and`/`or` | OTP 29 deprecating legacy forms | Port to `is_*` guards + `try/catch` — OTP 30 removes them |
| `unknown module JSON` on an older Elixir | Built-in `JSON` needs 1.18+ | Feature-detect; Jason for older floors |

## Tuning Advice Per Target Version Floor

| Concern | Floor | Guidance |
|---|---|---|
| JSON | Elixir 1.18 / OTP 27 | Built-in `JSON` / `:json`; Jason only for older floors or heavy custom-encoder ecosystems |
| Logger configuration | all | `config :logger, :default_handler` (handlers) works on modern stacks; 1.19 deprecates `:backends`; 1.20 removes **all** `Logger.*_backend` fns. ⚠️ Backend→handler is *the* big Elixir-side migration; full backend removal is slated for the v2.0 era — the hex `:logger_backends` package is the sanctioned escape hatch |
| Type checking | Elixir 1.20 | The compiler is your type checker — treat its diagnostics as the gate; 1.19 checks protocol dispatch + anonymous fns; ≤ 1.18 keeps Dialyzer-everywhere. Keep dialyxir on 1.20 only for success-typing of dynamic/NIF edges (verify marginal value) |
| Lazy code loading | Elixir 1.19+ | Compile-time sibling-module spawning needs `Code.ensure_compiled!/1`, `pmap/2`, or `@compile {:autoload, true}` for `@on_load` |
| Compile speed | 1.19+ | `MIX_OS_DEPS_COMPILE_PARTITION_COUNT` for deps (up to 4x); 1.20 multi-core compile faster again; 1.15 base rework below |
| Atoms | OTP 28+ | 255-byte limit lifted; untrusted-input → atom remains forbidden |
| Legacy guards | OTP 29 → 30 | `list/1`, `tuple/1`, … warn on 29, removed on 30 — port to `is_*` now |
| Old `catch` | OTP 29 | Warns — rewrite as `try/catch`; `nowarn_deprecated_catch` only as stopgap |
| Regexes | OTP 28 | PCRE2: re-test all patterns; ⚠️ Elixir 1.19 needs 28.1+, not 28.0 |
| `:sets` ordering | OTP 28 | Ordering differs from the old implementation — sort before comparing/asserting |
| SSH daemons | OTP 29 | Shell/exec + SFTP off by default — re-enable deliberately or expect "it stopped working" tickets |
| TLS/SSH peers | OTP 29 | Post-quantum defaults may exclude legacy peers — pin if you must interop |
| cwd in code path | OTP 29 | cwd is now last — stop relying on it for loading |
| Struct update syntax | Elixir 1.19+ | `%User{u \| ...}` requires `u` bound by an explicit pattern match first |
| `defstruct` defaults | Elixir 1.19+ | Regexes are invalid defaults |
| Bitstring dynamic size | Elixir 1.20 | Pin required: `<<x::size(^var)>>` |
| `File.stream!/2-3` | Elixir 1.20 | Argument order swapped — update calls |
| CLI project config | Elixir 1.19 | `:default_task` / `:preferred_cli_env` / `:preferred_cli_target` → `def cli` in mix.exs |

### Compiler types vs Dialyzer (1.19 / 1.20)

| | Elixir compiler (1.19 / 1.20) | Dialyzer (dialyxir) |
|---|---|---|
| Setup | None — runs on every compile | PLT build, separate tool, slow |
| Catches | Pattern/clause impossibilities (1.18+), protocol-dispatch mismatches + anon-fn inference (1.19), all-construct inference incl. verified bugs and dead code (1.20) | Success typing across app + deps; spec-vs-implementation drift (verify) |
| Type model | Gradual: `dynamic()` where flow can't prove; guards and pattern matches narrow | Sound-ish success typings; silent where it can't prove |
| Verdict | **Primary gate on 1.20** | Supplement for dynamic/NIF edges; primary checker on ≤ 1.18 |

## Upgrade Playbook

1. **Read release notes** for both the target Elixir *and* OTP — the tables above are the digest; the OTP breaking sections are the ones people skip.
2. **Pin toolchains** — mise is the 2026 de facto version manager (asdf is legacy):

```toml
# .mise.toml
[tools]
erlang = "29.0"
elixir = "1.20.4"
```

3. **Upgrade OTP first, then Elixir** (or both together on a branch) — pick intermediate Elixir versions whose compat row covers the whole OTP hop (e.g. 1.19 spans OTP 26–28 for a 26 → 28 migration).
4. **Refresh deps on the new floor**:

```bash
mix deps.update --all
MIX_OS_DEPS_COMPILE_PARTITION_COUNT=$(nproc) mix deps.compile
mix compile --warnings-as-errors
```

Resolve packages whose own `elixir:` floor lags; ⚠️ C/NIF deps and anything near `:crypto` / `:re` / `public_key` may need version bumps for OTP 28/29 internals.
5. **Compile clean, oldest deprecation first**: `mix compile --warnings-as-errors` — fix 1.17/1.18-era items before 1.19/1.20 ones so each error maps to exactly one migration table above.
6. **Mechanical passes**: `mix format`; Logger backends → handlers; legacy guards → `is_*`; regex audit (PCRE2); strip bare-CR files.
7. **Static checks**: dialyxir + Credo; on 1.20 the compiler's own type diagnostics are the primary gate.
8. **CI matrix**: oldest supported floor (e.g. Elixir 1.17 + OTP 25 for libraries) **and** newest target (1.20 + OTP 29); generate SBoMs in release builds (OpenChain-signed since 1.19).

```yaml
# .github/workflows/ci.yml (excerpt — verify exact pins/inputs)
strategy:
  matrix:
    include:
      - elixir-version: "1.17.3"
        otp-version: "25.3"    # oldest supported floor
      - elixir-version: "1.20.4"
        otp-version: "29.0"    # newest target
steps:
  - uses: erlef/setup-beam@v1
    with:
      elixir-version: ${{ matrix.elixir-version }}
      otp-version: ${{ matrix.otp-version }}
```

9. **Staged rollout** — watch for OTP *runtime* diffs, not compile diffs: `:sets` ordering, PCRE2 behavior, SSH/TLS peer negotiation, cwd-dependent loading.

## Writing Version-Portable Code

- **Declare honest floors** in `mix.exs`; libraries: support the widest range you actually test.

```elixir
def project do
  [
    app: :my_lib,
    elixir: "~> 1.17",  # oldest supported — matches your CI matrix floor
    start_permanent: Mix.env() == :prod
  ]
end
```

- **Feature-detect, don't version-detect:**

```elixir
defp json_decode(binary) do
  cond do
    Code.ensure_loaded?(JSON) and function_exported?(JSON, :decode, 1) -> JSON.decode(binary)
    Code.ensure_loaded?(Jason) and function_exported?(Jason, :decode, 1) -> Jason.decode(binary)
    true -> {:error, :no_json_decoder}
  end
end
```

⚠️ `function_exported?/3` alone lies for not-yet-loaded modules — always pair it with `Code.ensure_loaded?/1`.

- **Optional deps** — declare them optional and feature-detect at the call boundary so consumers with or without the dep build:

```elixir
# mix.exs
{:jason, "~> 1.4", optional: true}
```

```elixir
# lib/my_lib/codec.ex — compiles with or without jason
if Code.ensure_loaded?(Jason) do
  def encode(data), do: Jason.encode!(data)
else
  def encode(_data), do: raise("encode/1 requires {:jason, \"~> 1.4\", optional: true}")
end
```

- **`@doc since:` tags** — record which floor introduced each public API so consumers see what bumping their floor buys them:

```elixir
@doc since: "1.18.0"
@doc """
Decodes `binary` with the built-in decoder (Elixir 1.18+ / OTP 27+).
"""
def decode(binary), do: JSON.decode(binary)
```

- **Avoid brand-new APIs in libraries** for at least a minor or two after release; when you do adopt one, gate it behind feature detection so consumers on older floors still build.
- **`@doc since: "1.18.0"`** on public API additions — lets consumers see exactly what bumping their floor buys them.
- **Never depend on unspecified behavior**: `:sets`/map iteration order, atom internals, `public_key` ASN.1 structures (OTP 28 replaced them), `:erts` internals, code-path ordering (OTP 29 changed it).
- **Prefer long-lived APIs over deprecated-but-working ones**: Logger handlers over backends, `is_*` guards over legacy guards, `try/catch` over old catch, `Date.shift/2` over arithmetic, pinned bitstring sizes.
- **SBoM-friendly releases** (Elixir 1.19+): use the OpenChain-certified signed CycloneDX/SPDX output in release CI — do not hand-roll manifests.

## Pitfall Recap

| Pitfall | Why it bites | Rule |
|---|---|---|
| Reading "deprecated" as "removed" | Elixir removals wait for v2.0, but *minor* bumps can turn old deprecations into errors | Treat every warning as blocking debt on any bump |
| OTP 28.0 + Elixir 1.19 | Regex representation mismatch | OTP 28.1+ only |
| Relying on `:sets`/map iteration order | OTP 28 changed set ordering; map order was never specified | Sort before comparing |
| Atoms from user input | Atom table stays unbounded even after the OTP 28 byte-limit lift | `String.to_existing_atom/1` at most |
| Backend-era Logger thinking | 1.20 removed the backend functions | Handlers are the present; `:logger_backends` is a bridge |
| Dialyzer as the only type check | 1.19/1.20 compilers check most of it | Compiler gate first; dialyxir as supplement |
| Compile-time side effects (spawning, IO, randomness) | Lazy loading + parallel compiles make ordering nondeterministic | Keep module bodies pure; work belongs in functions or `@on_load` with `@compile {:autoload, true}` |
| One-blind-jump Elixir+OTP upgrade | Compat rows differ per version | Follow the playbook; use an intermediate pairing when the hop spans two rows |
| "Port legacy guards later" | They warn in 29 and are gone in 30 | Port now — it is mechanical (`list/1` → `is_list/1`) |
| Windows-authored files with bare CR | 1.20 forbids raw CR anywhere | Normalize line endings in the repo |

## Stdlib API Floors — Quick Lookup

| Feature | Needs Elixir | Needs OTP |
|---|---|---|
| Built-in `JSON` module | 1.18 | — |
| `:json` (Erlang side) | — | 27 |
| `Duration` / `Date.shift/2` | 1.17 | — |
| Pattern type checking | 1.18 | — |
| Protocol-dispatch + anon-fn type checking | 1.19 | — |
| Full gradual type checking, `dynamic()` narrowing, typed guards | 1.20 | — |
| Logger handler config | 1.15-era (verify) | 21+ |
| `Logger.put_process_level/2` (no backends fns) | 1.20 | — |
| `MIX_OS_DEPS_COMPILE_PARTITION_COUNT` | 1.19 | — |
| OpenChain-signed SBoMs | 1.19 | — |
| Priority messages | — | 28 |
| Atom byte-limit lifted | — | 28 |
| Post-quantum TLS/SSH defaults, `-unsafe` | — | 29 |
