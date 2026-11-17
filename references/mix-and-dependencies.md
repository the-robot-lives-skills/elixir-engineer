# Mix & Dependency Management

> How Mix projects are created, how mix.exs and deps resolve, and how the config system layers — the operating manual for build/disconnect issues in an unfamiliar Elixir repo.
> Read when: creating/scoping a new app, editing mix.exs, resolving version conflicts, working with hex packages or mix.lock, wiring config.exs/runtime.exs, or a "dependency is not available" / ":undef" / resolution-failure error.

## Creating Projects

```console
mix new my_app                      # library-style app (no supervision tree)
mix new my_app --sup                # runnable app: supervision tree + start_permanent
mix new my_lib --module MyLib       # explicit module name (dashes -> underscores by default)
mix new my_app --umbrella           # umbrella root with apps/my_app child
```

Defaults (as of 2026-09): Elixir 1.17+ scaffolds `config/` (config.exs, runtime.exs) only when needed; `mix new` writes `test/`, `.gitignore`, `README.md`, `mix.exs`, and `lib/my_app.ex`. Prefer `--sup` over hand-adding a supervisor later — because the scaffold wires `mod:`, `start_permanent`, and `application.ex` correctly in one step.

### Umbrella projects — tradeoffs in one paragraph

An umbrella (`mix new my_app --umbrella`) is a single Mix project with child apps in `apps/`; it gives you one `mix test` / `mix compile` over all children, one root `mix.lock`, automatic compile ordering from `{:child, in_umbrella: true}` deps, and `mix cmd --app child_a ...` for scoped commands. The costs: shared `deps/` and build artifacts mean one child's bad compile state poisons all; a single lockfile couples children that may want different dep versions; coupling creeps in because nothing forces children to stay independent; and release assembly pulls every child unless you build per-child releases. **Prefer a single app with clean internal modules until you have a concrete multi-app boundary (separate deployables, separate teams/versions) — because umbrellas monetize their coordination costs only at real boundaries.** For the full single-vs-umbrella decision (including alternatives like plain git path deps or a polyrepo), see the skill's `ecosystem-alternatives` reference — it names the candidates and their tradeoffs.

### Mix workspaces (monorepo support)

Elixir ≥1.16 supports **Mix workspaces**: non-umbrella monorepos where a root `mix.exs` declares `workspace: [workspace_path: "."]` and nested Mix projects share a deps/build root. This exists alongside umbrellas (an umbrella is implicitly a workspace). Exact subcommands and keys are newer surface — **(as of 2026-09) verify current commands** against `mix help workspace` / Mix docs before scripting CI around them. Prefer umbrellas for anything with released children; reach for workspaces when children are libraries sharing one repo without a single release.

## mix.exs Anatomy

```elixir
defmodule MyApp.MixProject do
  use Mix.Project

  @version "0.1.0"          # read by docs/telemetry; single source for vsn

  def project do
    [
      app: :my_app,                     # OTP application name (atom); used in .app, releases, logging
      version: @version,
      elixir: "~> 1.17",                # HARD GATE: mix refuses to compile on older Elixir
      start_permanent: Mix.env() == :prod,
      compilers: [:phoenix] ++ Mix.compilers(),   # extra compilers go BEFORE Mix.compilers()
      aliases: aliases(),
      deps: deps(),
      releases: releases(),             # mix release profiles (see releases-packaging ref)
      escript: [main_module: MyApp.CLI] # only if building a CLI escript
    ]
  end

  def application do
    [
      extra_applications: [:logger, :runtime_tools],
      mod: {MyApp.Application, []}      # omitted => library: never started at runtime
    ]
  end

  defp deps do
    [
      {:ecto_sql, "~> 3.11"},
      {:credo, "~> 1.7", only: [:dev, :test], runtime: false}
    ]
  end

  defp aliases do
    ["setup": ["deps.get", "ecto.setup"], "ci": ["format --check-formatted", "credo", "test"]]
  end
end
```

Key options:

| Option | Semantics |
|---|---|
| `elixir:` | Version requirement; mismatch aborts compile with an upgrade hint. Treat as a contract, not decoration — a dep you use may need a newer Elixir than you declared. |
| `start_permanent: Mix.env() == :prod` | In prod, if the app's top-level supervisor exits, the whole VM exits (fail-fast, pairs with restart policies). Without it (dev/test), a stopped app leaves the node running half-alive. ✅ keep the default scaffold line. |
| `compilers:` | Prepend framework compilers (`:phoenix`, `:surface`, `:gettext`, `:esbuild`, `:tailwind`). ⚠️ Never drop `Mix.compilers()`/`:elixir`/`:app` — the scaffold list is load-bearing. |
| `aliases:` | Compose tasks (`mix setup`). Alias values are strings or `&fn/1` for args. Prefer project aliases over README curl-paste instructions — because agents and humans both run `mix setup` reliably. |
| `escript:` | `mix escript.build` produces a single self-contained executable (Erlang archive + beams). `main_module` must export `main/1`. Good for CLI tools; not for apps needing priv/ assets beyond what escript embeds. |
| `preferred_cli_env:` | Map tasks to envs, e.g. `credo: :test` — avoids `MIX_ENV=test mix credo` boilerplate. |

`defp` helpers (`defp deps`, `defp aliases`) are conventional, not required — but ⚠️ keep module-level side effects (file reads, System.get_env at build time) out of mix.exs: it is evaluated on every Mix command, including inside releases.

## applications vs extra_applications vs deps

The `application/0` callback generates the `.app` manifest consumed by the runtime (see releases-packaging ref for the full file):

| Key | Role | Started at runtime? | Source |
|---|---|---|---|
| `deps:` (mix.exs) | Build-time dependencies to fetch/compile | Only if included per rules below | `deps/0` |
| `applications:` | OTP apps that must start **before** this app | ✅ yes | Mix infers this from your deps; explicit entries merge in |
| `extra_applications:` | OTP/Elixir apps needed but not Mix deps (`:logger`, `:runtime_tools`, `:crypto`, `:ssl`, `:os_mon`) | ✅ yes | You list them |
| `mod:` | Your `Application` callback module | starts your tree | You set it; omit for libraries |

Start semantics, precisely (as of 2026-09): Mix automatically adds your project deps to `:applications` **if** the dep is itself a startable application (its own `.app` has `mod:`); library-only deps (no `mod:`, e.g. `jason`) are compiled but never started — correctly so. Two opt-outs exist:

- `{:dep, "~> x", application: false}` — force the dep out of `:applications` (never started).
- `{:dep, "~> x", runtime: false}` — compile-time-only (test/dev tooling); not started, and excluded from prod resolution when combined with `only:`.

⚠️ **A dep that spawns processes or owns ETS tables but was excluded (or is a bare library expecting you to start it) will compile fine and fail at runtime** with `:undef`, `:noproc`, "table not found", or silently-dead features. When a feature is mysteriously inert in a release but works in `iex -S mix`, check what actually started:

```elixir
Application.which_applications()   # running apps + versions (deprecated in OTP 28? verify)
# or in IEx:
Application.started_applications()
```

Rule of thumb: **prefer `runtime: false` over `application: false` — because it states "tooling only" without touching start ordering for libraries you actually use at runtime.**

## Dependency Formats

```elixir
defp deps do
  [
    # Hex (preferred — checksummed, retired-package tracking)
    {:ecto_sql, "~> 3.11"},
    {:oban, "~> 2.17"},

    # Git — pin something, never float
    {:plug, git: "https://github.com/elixir-lang/plug.git", tag: "v1.16.1"},
    {:my_fork, github: "me/lib", ref: "abc1234"},          # ref: is immutable-ish ✅
    {:wip, git: "https://github.com/me/lib.git", branch: "main"},  # ⚠️ floats on update
    {:monorepo_pkg, git: "https://github.com/org/repo.git", sparse: "packages/x"},

    # Path
    {:my_lib, path: "libs/my_lib"},
    {:sibling, in_umbrella: true},

    # Qualifiers
    {:ex_doc, "~> 0.34", only: :dev, runtime: false},
    {:bypass, "~> 2.1", only: :test},
    {:telemetry, "~> 1.2", override: true}   # ⚠️ last resort — see below
  ]
end
```

| Qualifier | Meaning | Pitfall |
|---|---|---|
| `tag:` / `ref:` / `commit` | Pinned git source | ✅ Prefer `ref:`/`tag:` — because branches drift and `mix deps.update` silently moves you. |
| `branch:` | Floating branch | ⚠️ Lockfile records the branch tip; builds after an upstream force-push may fetch different code for the same lock entry. |
| `sparse:` | Sparse git checkout (monorepo subpath) | Faster fetches; combine with `tag:`/`ref:`. |
| `submodules: true` | Fetch git submodules of the dep | Rarely needed; keeps CI from silently missing code. |
| `path:` | Local directory | ⚠️ Must live inside the project tree for releases; outside-the-tree paths break on build servers (see failure table). |
| `in_umbrella: true` | Umbrella sibling | Compile ordering handled automatically. |
| `only: :env / [:envs]` | Dep fetched/compiled only in those envs | ⚠️ Using an `only: :dev` dep's module in prod code compiles in dev, `UndefinedFunctionError` at runtime in prod. |
| `runtime: false` | Compile but never start; usable in macros/code | ✅ For credo/dialyzer-style tools. |
| `override: true` | Your constraint beats transitive constraints | ⚠️ Can compile a combination upstream never tested; prefer bumping the real dep, use override only to unblock while you upgrade, with a TODO. |
| `app: false` | Dep has no .app of its own (raw source) | Advanced; skips OTP app registration. |
| `organization: "org"` | Private Hex package | Requires auth (see Hex section). |
| `hex: "name", ref?` | Hex package with different repo name | `{:foo, "~> 1.0", hex: "foo_upstream"}` when module/app name ≠ package name. |
| `manager: :rebar3` | Force build tool for Erlang deps | Use when auto-detection picks wrong tool. |

Prefer Hex over git/path deps for anything shared across projects — because Hex pins checksums, supports retirement/audit, and needs no SSH keys in CI.

## Version Constraint Operators — Worked Examples

Operators: `==`, `!=`, `>`, `>=`, `<`, `<=`, `~>` (pessimistic; `≈` is a synonym), combinators `and`/`or`, and prerelease suffixes (`1.2.0-beta.1`).

`~>` reads as "at least this version, and no breaking bump". **The rule: it drops everything after the second-to-last component and bumps that one.**

| Constraint | Allows | Rejects | Notes |
|---|---|---|---|
| `~> 1.2` | `1.2.0` … `1.9.9` | `1.1.9`, `2.0.0` | Two components → minor-level flexibility (< 2.0.0). |
| `~> 1.2.3` | `1.2.3` … `1.2.99` | `1.2.2`, `1.3.0` | Three components → patch-level only (< 1.3.0). |
| `~> 1.2.0` | `1.2.0` … `1.2.99` | `1.3.0` | Same shape as `~> 1.2.3`; the trailing `.0` changes the meaning vs `~> 1.2`! |
| `~> 2.0` | `2.0.0` … `2.9.9` | `1.9.9`, `3.0.0` | |
| `~> 2.0.0` | `2.0.0` … `2.0.99` | `2.1.0` | ⚠️ The `~> 2.0` vs `~> 2.0.0` distinction is the classic reviewer catch. |
| `~> 3.11 and < 3.11.5` | `3.11.0` … `3.11.4` | `3.11.5` | Range pinning for a known-bad patch. |
| `>= 1.2.0` | everything ≥ | — | ⚠️ Unbounded — effectively "always latest"; avoid in shipped code. |
| `== 1.4.2` | exactly `1.4.2` | | Use for scripts (Mix.install) and last-resort pins. |

Gotchas:

- `~> 1.2.0` ≠ `~> 1.2`. Count components before copying constraints from READMEs.
- Prereleases only match constraints that mention a prerelease explicitly: `{:x, "~> 1.2.0-beta.1"}` matches `1.2.0-beta.2` but plain `~> 1.2.0` never matches any `-beta`. `mix deps.update --pre` opts into prereleases.
- `elixir: "~> 1.17"` follows the same rule: two components → `1.x` line only.

**Prefer `~>` with 3 components (patch-level) on infrastructure-critical deps (DB adapters, oban, broadway) — because you want to choose when a "minor" that adds a scheduler option lands; prefer 2 components on low-risk leaf libs.**

## Reading Resolver Conflict Errors

Hex failures are chains of named constraints. Read them as a graph, not prose:

```text
Because phoenix_live_view 1.0.1 depends on plug ~> 1.16
  and your app depends on plug ~> 1.14,
  phoenix_live_view 1.0.1 is forbidden.
So, because your app depends on phoenix_live_view ~> 1.0, version solving failed.
```

Procedure:

1. Identify the **two named dependents** disagreeing (here: `phoenix_live_view` vs your app).
2. See who requires what: `mix deps.tree | grep -B2 -A4 plug` or `mix hex.info plug` for the latest versions.
3. Fix by **bumping the stale party** (usually the leaf pinning an old major). `mix deps.update phoenix_live_view` may itself lift the child constraint.
4. Only if you must ship today: `override: true` on your plug entry, with a TODO and an upstream issue. ⚠️ Overrides are debt — they compile an untested matrix and the next conflict will be worse.

Related failure shapes:

- `the dependency X is not available; run mix deps.get` → lock entry missing/stale (see failure table).
- `Dependencies have diverged: ... In your mix.exs you declared X ... but they don't match` → two umbrella/path children pin different things, or mix.exs was edited without unlocking. `mix deps.unlock X && mix deps.get`.
- Umbrella resolution: one root lockfile governs all children; a child can't pin a version another child forbids — that's the umbrella coupling tax.

## Dependency Commands

| Command | Does |
|---|---|
| `mix deps` | List deps with status: `ok` / `compile required` / `unavailable` / `locked` etc. First stop when something's off. |
| `mix deps.get` | Fetch per mix.exs + lock. Lock entries exist → exact locked versions; new deps → resolve and lock. |
| `mix deps.update foo bar` | Update named deps (and their transitive closure) to newest matching constraint, rewrite lock. |
| `mix deps.update --all` | Update everything. ⚠️ Do in a dedicated PR; NIF deps (crypto/db drivers) can change behavior at patch level. |
| `mix deps.unlock foo` | Remove lock entry without fetching; next `deps.get` re-resolves. Use after editing constraints. |
| `mix deps.compile` | Compile fetched deps (automatic after get, needed after Erlang/OTP switch). |
| `mix deps.clean foo` / `--all` | Delete built artifacts for deps. Cure for "changed OTP version, now :undef everywhere". |
| `mix deps.tree` | Dependency graph with versions; `--only test` filters env; pipe to grep for conflict hunts. |
| `mix deps.outdated`? | (verify) Prefer `mix hex.outdated` — `deps.outdated` is not a core Mix task (as of 2026-09). |

CI-relevant: `mix deps.get` is idempotent given a committed lockfile; **never `mix deps.update` in CI — because your build stops being reproducible.**

## mix.lock Policy

- **Commit `mix.lock`. Always.** It records exact versions + a checksum per package; without it CI and teammates resolve independently and builds drift.
- **Review lock diffs in every PR that touches deps — this is your supply-chain gate.** A changed checksum for the same version = repository compromise or retagging; a new version you didn't intend = transitive float. Both deserve a pause and a `mix hex.audit`.
- Never hand-edit: checksums are cryptographic; stale manual entries produce "the dependency is not available" / verification failures. Correct flow: `mix deps.unlock <pkg> && mix deps.get`.
- Umbrella: one root lockfile for all children (single point of review — good and bad).
- `git diff mix.lock` in CI as a safety net when `mix.lock` should not have changed (e.g., test-only PRs): fail if non-empty.

## Hex Workflows

```console
mix hex.info oban                # package: versions, deps, links, downloads
mix hex.info                     # your project's own hex metadata (publish pre-check)
mix hex.audit                    # any LOCKED package is retired? -> exit code nonzero ✅ CI gate
mix hex.outdated                 # table: locked vs latest matching vs latest all
mix hex.outdated --all?          # (verify flag) full transitive view, not just direct deps
```

- `hex.audit` catches packages **retired** on hex.pm (owner-pulled for malware, takeover, or abandonment). Run it as a CI step right after `deps.get` — it's cheap and it's the check that matters after a lock change.
- `hex.outdated` is informational; ⚠️ don't bulk-update patch-level on NIF-carrying deps (bcrypt, exqlite, ssl-adjacent) without reading their release notes.
- Publishing flow:
  1. `mix hex.user register` (once); `mix hex.user whoami` to confirm.
  2. Pre-check: `@moduledoc` present, `description:`, `licenses:`, `links:`, `source_url:`/`homepage_url:` in project; `package: [files: [...]]` **allowlist** so you don't publish `.env`/`priv/staging/secrets`. ✅
  3. `mix hex.build --unpack` to inspect the exact tarball contents before publishing. ⚠️ Publishing is forever (unpublish is restricted; retire instead).
  4. `mix hex.publish` — builds docs as part of the flow; **docs generation must succeed** (broken `@doc` markdown or missing mix task docs can abort the publish). `mix hex.docs` publishes docs separately if needed.
  5. `mix hex.owner add <pkg> <email>` / org packages are owned by the org instead.
- Private packages/orgs: dep declared with `organization: "my_org"`; CI needs `HEX_API_KEY` (org-scoped key from hex.pm dashboard) in env. Local dev: `mix hex.organization auth my_org` (verify exact task name on current hex — auth flow has changed across hex versions).
- Keep API keys in env/secret stores, never in mix.exs or `~/.hex` committed anywhere.

## Mix.install for Scripts

```elixir
# script.exs
Mix.install(
  [
    {:jason, "~> 1.4"},
    {:req, "~> 0.5"}
  ],
  # pin harder for anything you keep: (verify :lock option support on your Elixir)
  # Mix.install supports :lock / :force / :config_path options in recent Elixir
  config_path: __DIR__ |> Path.join(".iex.exs") |> then(& &1)
)
```

- ✅ **Pin versions in every Mix.install** — because unpinned scripts re-resolve on each run and drift out from under you (API breaks, new transitive conflicts). Use tight `~>` at minimum; for long-lived scripts pin `==` or generate a lock.
- Mix.install is for one-offs, Livebook, and `mix run`-style automation — **never** inside application code (it mutates the code path at runtime).
- Scripts run from the same machine share the install cache; changing constraints triggers re-resolution.
- Elixir ≥1.15ish narrowed `Mix.install` config/deps behavior (verify exact option names on your version before relying on `:lock`).

## Env-Gated Dependencies

```elixir
{:credo, "~> 1.7", only: [:dev, :test], runtime: false},
{:ex_doc, "~> 0.34", only: :dev},
{:mimic, "~> 1.9", only: :test}
```

- `only:` excludes the dep from other envs' resolution *at fetch/compile time*; prod releases simply don't contain credo.
- In CI building only prod artifacts: `MIX_ENV=prod mix deps.get --only prod` fetches without dev deps (saves time; also proves prod doesn't need them).
- ⚠️ Lockfile is shared across envs — resolution happens over the union; you can't have different locked versions per env. If you "need" that, the real answer is version reconciliation, not lock gymnastics.
- ⚠️ `only: :test` modules in code that runs in dev too (a `Code.ensure_loaded?(Mimic)`-style hack) will explode in prod envs.

## Archive Installs (Generators & Global Tasks)

```console
mix archive.install hex phx_new           # ✅ preferred — checksummed, versioned
mix archive.install hex phx_new 1.7.14    # pin
mix archive.install github phoenixframework/phoenix?   # ⚠️ avoid: unvetted, needs git, no audit trail
mix archive                               # list installed
mix archive.uninstall phx_new-1.7.14
mix local.hex --force                     # refresh hex itself (common CI step)
mix local.rebar --force                   # only for legacy rebar-based Erlang deps
```

Prefer archives from Hex over GitHub URLs — because Hex archives carry checksums and version pinning. Archives are global per-user (`~/.mix/archives/`); ⚠️ a stale global `phx_new` explains "generated code doesn't match the project's Phoenix version" — check `mix archive` before blaming the project.

## Offline / CI Mirror & Proxy Env Vars

⚠️ Names below are the documented Hex/Mix set but have shifted across hex versions — **verify each against `mix help hex.config` / current hex docs before scripting**:

| Var | Purpose |
|---|---|
| `HEX_API_KEY` | Auth for publish/org fetch (CI). |
| `HEX_MIRROR_URL` (older docs: `HEX_MIRROR`) | Point package fetches at a self-hosted/mirrored registry. |
| `HEX_HTTP_PROXY`, `HEX_HTTPS_PROXY` | Corporate proxies for registry traffic. |
| `HEX_HTTP_TIMEOUT` | Slow registries/proxies. |
| `HEX_HOME` | Cache/config root (default `~/.hex`) — cache this dir in CI keyed on mix.lock. |
| `MIX_HOME` | Mix's own home (archives, etc.). |
| `MIX_ENV` | Not a mirror var, but the one you *will* forget: `MIX_ENV=prod mix deps.get` in release CI. |

CI pattern: cache `deps/` + `HEX_HOME` keyed on `hashFiles('mix.lock')`; run `mix deps.get` (never update); `mix hex.audit` after. Fully airgapped builds: vendor `deps/` into the artifact or stand up `HEX_MIRROR_URL` — Mix has no supported fully-offline `deps.get` (verify; behavior has changed in recent releases).

## Config System Layering

Evaluation order — each layer overrides the last:

1. `config/config.exs` — **compile/build time**, always runs. Base config.
2. `import_config "#{config_env()}.exs"` inside it — dev.exs / test.exs / prod.exs overlays, **still build-time**.
3. `config/runtime.exs` — **evaluated at boot, every start** (mix run, tests, and releases). Last word; wins over everything above.

```elixir
# config/config.exs  (build time — safe for static values)
import Config
config :my_app, :feature_flags, beta: false
import_config "#{config_env()}.exs"

# config/runtime.exs  (boot time — secrets, hosts, ports)
import Config
if config_env() == :prod do
  config :my_app, MyApp.Repo,
    hostname: System.fetch_env!("DB_HOST"),
    password: System.fetch_env!("DB_PASSWORD"),
    pool_size: String.to_integer(System.get_env("DB_POOL", "10"))

  config :my_app, MyAppWeb.Endpoint,
    url: [host: System.fetch_env!("PHX_HOST"), port: 443],
    http: [port: String.to_integer(System.fetch_env!("PORT"))]
end
```

Rules:

- ⚠️ `Mix.env()` is unavailable in `runtime.exs` inside releases (Mix doesn't ship). ✅ Use `config_env()` (plus `config_target()`, `release_name()` helpers).
- `import_config` is build-time only — you cannot import user-supplied files at boot. For boot-time external files use config providers (releases-packaging ref).
- ✅ Prefer runtime.exs for anything environment-specific (secrets, hosts, ports, pool sizes) — because one build artifact then serves every environment; build-time config differences mean rebuilding per env and hiding which values are baked.
- Keep `prod.exs` minimal: things that are truly static in prod (`start_permanent`, framework defaults).

## compile_env vs get_env — the Compile-Bake Trap

```elixir
# Module BODY (evaluated at compile time):
@timeout Application.get_env(:my_app, :timeout)      # ❌ BAKED into .beam — runtime.exs can't change it
@timeout Application.compile_env(:my_app, :timeout)  # ✅ explicit: compile-time read, key existence checked now

# Inside a function (evaluated per call):
def timeout, do: Application.get_env(:my_app, :timeout, 5_000)   # ✅ reads live value
```

| API | When evaluated | Use for |
|---|---|---|
| `Application.compile_env/2,3` (macro) | Compile time; requires literal app/key; errors at compile if key missing | Module attributes holding genuinely static values |
| `Application.get_env/2,3` | Each call | Anything runtime.exs can set (secrets, ports, flags) |
| `Application.fetch_env!/2` | Each call; raises on missing | Required-at-boot values — fail loudly instead of silently defaulting |
| `Application.put_env/4`, `put_all_env/1` | Runtime | Tests, dynamic reconfig (config providers use this) |

⚠️ **The trap**: `Application.get_env` in a module body or inside a macro/expansion at compile time silently captures the value present during `mix compile` — from config.exs, not runtime.exs. Symptom: "works locally, prod uses wrong value" or "changing runtime.exs did nothing." Audit any suspicious config read with `grep -rn "get_env" lib/ | grep -v "def "`. For hot-tunable values prefer `:persistent_term` (see ets-and-persistent-term ref, by name) over app env on hot paths.

Elixir ≥1.14 deprecation context: calling `Application.get_env` in a module body emits a deprecation warning nudging you to `compile_env` — keep migrations honest by using `compile_env` for attributes and moving real runtime reads into functions (verify exact version behavior on your toolchain).

## Secrets in Config

✅ Correct — runtime.exs + env vars, injected by the platform (k8s Secret, systemd EnvironmentFile, a secrets manager/Vault):

```elixir
# config/runtime.exs
config :my_app, MyApp.Repo, password: System.fetch_env!("DB_PASSWORD")
config :my_app, MyAppWeb.Endpoint, secret_key_base: System.fetch_env!("SECRET_KEY_BASE")
```

❌ Wrong — anywhere evaluated at build time or committed:

```elixir
# config/prod.exs — build-time AND committed
config :my_app, MyApp.Repo, password: "real-password-here"
```

- Test fixtures (`config/test.exs`) may hold dummy values — that's their job.
- If a secret landed in committed config history: rotate it; deletion doesn't un-leak.
- `mix hex.build --unpack` before publishing any package: verify `files:` didn't include config.

## Common Failure Table

| Symptom | Root cause | Fix |
|---|---|---|
| Compiles; `** (UndefinedFunctionError) function Foo.bar/1 is undefined (module Foo is not available)` at runtime in prod only | Dep excluded from resolution/start — `only: :dev` on a module used in prod code, or `application: false` overreach | Fix the qualifier; if dep needs starting, drop `application: false`; check `Application.started_applications()` |
| Feature silent in release, works in `iex -S mix` | Dep is a library that expects manual start (no `mod:`), or supervisor missing from tree | Start it in your Application tree explicitly |
| `** (Mix) Can't continue due to errors on dependencies: ... lock file is out of sync` / "Dependencies have diverged" | mix.exs constraints edited without unlocking; umbrella children disagree | `mix deps.unlock <pkg>` (or `--all`), then `mix deps.get`; commit the new lock |
| `fatal: could not read Username for 'https://github.com'` fetching a git dep | Private repo over HTTPS without credentials; CI lacks keys | Use SSH form `git@github.com:org/repo.git` + deploy key, or HTTPS with token; ensure CI has the credential mounted |
| `the dependency is not available: <pkg>` after clone | mix.lock not committed, or stale entries vs mix.exs | Commit lock; `mix deps.unlock` + `deps.get` if constraints changed |
| `Because X depends on Y ~> 2.0 ... version solving failed` | Transitive constraint conflict | See "Reading Resolver Conflict Errors" — bump stale party; override only to unblock |
| Release ships without a dep that tests used | `only: :dev`/`:test` during `MIX_ENV=prod mix release` — by design | Move to unconditional `deps` if runtime-needed |
| `you're trying to run MyApp on Elixir (1,14,0) but it has declared >= 1.17.0` | `elixir:` gate | Upgrade toolchain (prefer); don't loosen the constraint just to compile |
| Path dep `path: "../shared"` breaks on CI/release build | Outside project tree; releases/CI servers can't see it | Vendor inside repo (`libs/`), umbrella `in_umbrella: true`, or publish to Hex/git |
| `mix.lock` changed in a PR labeled "docs only" | Someone ran `deps.update` incidentally; or repo retagged a version (checksum change) | Review diff; `mix hex.audit`; revert if unintentional — supply-chain check |
| `mix archive`-installed generator produces old framework code | Global stale archive (phx_new etc.) | `mix archive.uninstall` + reinstall pinned from hex |
| Config change in runtime.exs has no effect | Value baked at compile time via module attribute / body-level get_env | `Application.compile_env` for attributes; move reads into functions |
