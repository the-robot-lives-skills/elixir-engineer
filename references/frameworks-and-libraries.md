# Frameworks & Libraries: The Ecosystem Map

> Verified-current (2026-09) versions, roles, and one canonical pattern per major Elixir library, plus a decision checklist for picking new deps.

> Read when: choosing a library for an unfamiliar or new Elixir codebase, updating deps to current versions, checking whether a library is maintained / commercial / archived, or deciding between stdlib and a hex package.

## Verified-Version Snapshot (2026-09-02)

| Package | Version | Status notes |
|---|---|---|
| Phoenix | 1.8.13 | Current stable; 1.8 line since 2025-08 |
| Phoenix LiveView | 1.2.11 | Current stable |
| Bandit | 1.12.5 | Phoenix's default HTTP server since Phoenix 1.7.11 |
| Oban | 2.24.0 (OSS) | Pro + Web remain commercial at oban.pro |
| Credo | 1.7.19 | Static analysis |
| Styler | 1.12.2 | Autofix style plugin for `mix format` |
| Benchee | 1.5.1 | Benchmarking |
| StreamData | 1.4.0 | Property-based testing |
| Burrito | 1.6.0 | Self-extracting cross-platform BEAM binaries |
| ElixirLS | 0.31.0 | Maintained; safest LSP default today |

Everything not in this table is marked **(verify)** below — package versions drift; re-check hex.pm before pinning.

⚠️ **"LocalDocs" is not a real product** — the shipped Hex feature is `mix hex.docs` (fetch/offline). HexDocs MCP adds semantic search over hexdocs for agents.

## Known Status Landmines (2026-09)

| Item | Status | Action |
|---|---|---|
| Expert (LSP) | RC mid-2026; official amalgam of ElixirLS + Lexical + Next LS | Watch it; ElixirLS 0.31.0 is the safe default meanwhile |
| Next LS | Archived | Migrate off |
| Lexical | Absorbed into Expert | Migrate off |
| Oban Pro / Web | Commercial (oban.pro) | Budget for it or design against OSS Oban only |
| "LocalDocs" | Does not exist | `mix hex.docs` (fetch/offline); HexDocs MCP for semantic search |
| PromEx | Maintenance slowed (verify) | Works today; plan a telemetry-native fallback |
| Horde | Maintenance uncertain (verify) | Prefer `:pg` / `:global` or Oban-backed coordination |
| Wallaby | Health uncertain (verify) | For fresh E2E prefer a Playwright suite outside BEAM (verify) |

## Web Stack

| Package | Role | Floor |
|---|---|---|
| Phoenix 1.8.x | Full web framework: router, controllers, LiveView, generators | OTP 25+ (verified for 1.8) |
| Phoenix LiveView 1.2.x | Reactive server-rendered UI over WebSocket | ships with Phoenix 1.8 |
| Bandit 1.12.x | Pure-Elixir HTTP/1 + HTTP/2 + WebSocket server (on Mint) | default adapter |
| Plug | The web abstraction under Phoenix: `Plug.Conn`, routers, adapters, middleware | (verify) |
| Ecto | Data toolkit: queries, changesets, migrations, Repo | (verify — 3.13.x) |

### Phoenix 1.8 — what/when/canonical

Released 2025-08. First-class **scopes**, `phx.gen.auth` defaults to **magic-link**, daisyUI theming + dark mode, OTP 25+ floor. Generated apps ship an **AGENTS.md** for AI tooling.

Canonical: route scopes + verified routes.

```elixir
scope "/", MyAppWeb do
  pipe_through [:browser]
  live "/posts", PostLive.Index
end

scope "/", MyAppWeb do
  pipe_through [:browser, :require_authenticated_user]
  live "/settings", SettingsLive
end

# verified routes — compile-checked, usable anywhere:
~p"/posts/#{post}"
```

⚠️ Auth: generators now assume magic-link-first — do not hand-roll email/token flows before checking what `mix phx.gen.auth` emits.

### Phoenix LiveView 1.2 — canonical

```elixir
def mount(_params, _session, socket) do
  {:ok, stream(socket, :posts, Blog.list_posts())}  # streams for large collections
end

def handle_event("like", %{"id" => id}, socket) do
  {:noreply, stream_insert(socket, :posts, Blog.bump_likes!(id))}
end
```

Gotchas: `handle_params/3` for URL-driven state; `stream/4` + `stream_insert/3` replace giant `assign` lists; ⚠️ every connected socket keeps its assigns in BEAM memory — never assign unbounded collections.

### Bandit

Replaced Cowboy as Phoenix's default adapter in 1.7.11; pure Elixir on Mint, no NIFs. Only keep Cowboy for legacy pinning. Plain Bandit + Plug is a valid minimal HTTP service stack.

### Plug

Everything Phoenix builds on. Reach for raw Plug (Router + builder plugs + Bandit) for small API services where Phoenix's conventions are overhead.

### Ecto

Canonical: changesets as the validation boundary, even outside a DB schema.

```elixir
def changeset(post, attrs) do
  post
  |> cast(attrs, [:title, :body])
  |> validate_required([:title])
  |> unique_constraint(:title)
end
```

```elixir
# queries compose as data; execute at the edge
def published_posts(limit) do
  from(p in Post,
    where: p.published_at < ^DateTime.utc_now(),
    order_by: [desc: p.inserted_at],
    limit: ^limit
  )
  |> Repo.all()
  |> Repo.preload(:author)   # ⚠️ N+1: preload explicitly, never touch assocs lazily
end
```

### Phoenix 1.8 generators

`mix phx.new`, `mix phx.gen.live`, `mix phx.gen.auth` (magic-link default) emit scoped, verified-route, daisyUI-themed code — including an **AGENTS.md**. Prefer regenerating and diffing over hand-rolling auth/scaffolding; the generated code *is* the house style.

API-only services: scaffold with `mix phx.new MyApp --no-html --no-assets` (verify flag names), keep only the `:api` pipeline, and validate in Ecto changesets rather than controllers.

## Background Jobs & Pipelines

| Package | Use when | Notes |
|---|---|---|
| Oban 2.24.0 | Durable jobs, retries, cron | Postgres-backed; cron plugin included in OSS |
| Oban Pro / Web | Advanced queues / dashboards | ⚠️ **Commercial** (oban.pro) — do not assume availability |
| GenStage | Demand-driven producer/consumer stages | Building block, not end-user |
| Broadway | Ingestion pipelines (SQS/Kafka/…) with batching, rate limiting | Built on GenStage |
| Flow | Parallel batch collection processing (MapReduce-ish, in-node) | Data-crunching, not messaging |
| Quantum | Cron scheduling | Oban's cron plugin usually covers it — avoid two schedulers |

Canonical Oban worker:

```elixir
defmodule MyApp.Workers.Digest do
  use Oban.Worker, queue: :default, max_attempts: 5

  @impl Oban.Worker
  def perform(%Oban.Job{args: %{"user_id" => id}}), do: MyApp.Deliver.digest(id)
end

%{user_id: user.id} |> MyApp.Workers.Digest.new() |> Oban.insert()
```

Canonical Broadway pipeline:

```elixir
defmodule MyApp.Ingestion do
  use Broadway,
    producer: [
      module: {BroadwayCloudAWS.SQS.Producer, queue_url: queue_url()},  # (verify module name)
      concurrency: 5
    ],
    processors: [concurrency: 10],
    batchers: [default: [batch_size: 100, batch_timeout: 2_000]]

  def handle_message(_processor, message, _context), do: message
end
```

⚠️ Oban needs Postgres (its own table). For non-DB queue backends, look at Broadway producers or GenStage directly.

## Testing Stack

| Package | Role | Notes |
|---|---|---|
| ExUnit | The test framework | Async by default; tags + `setup` context |
| StreamData 1.4.0 | Property-based tests (`use ExUnitProperties`) | stdlib-adjacent; default choice |
| Mox | Concurrent mocks for explicit behaviours | Keeps boundaries honest (verify) |
| ExMachina | Test factories | `insert/0`-style data builders (verify) |
| Bypass | Mock HTTP: a real local server for client tests | Pairs with Req/Finch (verify) |
| Wallaby | Browser E2E | ⚠️ health uncertain (verify) — see landmines table |

Canonical property test:

```elixir
use ExUnitProperties

property "upcase is idempotent through downcase" do
  check all s <- string(:alphanumeric) do
    assert s |> String.upcase() |> String.downcase() |> String.upcase() ==
             String.upcase(s)
  end
end
```

## HTTP & Clients

| Package | Layer | Choose it when |
|---|---|---|
| Req | High-level client: JSON, retries, plugins | Default choice for calling APIs |
| Finch | Pooled HTTP/1+2 client on Mint | Perf-sensitive service-to-service clients; Req runs on it |
| Tesla | Middleware-stack client | Building SDK-style wrappers with composable middlewares |
| Mint | Low-level, process-less HTTP/1+2 | Rarely directly; foundation for the above |

API-only Phoenix: scaffold with `mix phx.new --no-html --no-assets` (verify flag names) and keep only the `:api` pipeline; do not drag the asset pipeline or HTML layouts into service apps.

Canonical Req call:

```elixir
req = Req.new(base_url: "https://api.example.com", retries: 3)  # (verify option names)
{:ok, resp} = Req.get(req, url: "/v1/users/42", json: %{include: "profile"})
```

Finch direct (pooled, no high-level sugar):

```elixir
# supervision tree
{Finch, name: MyApp.Finch}

{:ok, resp} = Finch.build(:get, url) |> Finch.request(MyApp.Finch)
```

## Config & Runtime

- Phoenix convention: `config/config.exs` (compile-time) + `config/runtime.exs` (env-driven, secrets). Keep secrets in `runtime.exs` via `System.fetch_env!/1`.
- ⚠️ Compile-time config in libraries is a trap — values bake into BEAM files. Prefer runtime reads; `Application.compile_env/3` only if you must.
- No dotenv dep required: direnv/env values reach the app through `System.*` in `runtime.exs`.

## Mail, Files & Odds (verify all)

| Package | Role |
|---|---|
| Swoosh | Mailer with provider adapters; Phoenix's default (verify) |
| Bamboo | Alternative mailer (verify health vs Swoosh) |
| `Oban.Plugins.Cron` | Cron scheduling without adding Quantum |

## Distribution & Clustering

| Package | Role | Cautions |
|---|---|---|
| libcluster | Automatic node formation (gossip, DNS, EPMD strategies) | Standard for k8s/Fly; configure strategy per environment |
| dns_cluster | Minimal DNS-based clustering | Simple Phoenix deploys; lighter than libcluster (verify scope) |
| Horde | Distributed Registry + DynamicSupervisor | ⚠️ maintenance status uncertain (verify) — weigh stdlib `:pg` + `:global` first |
| `:global` | Stdlib globally-registered names | ⚠️ single synchronizer bottleneck; registrations not atomic across netsplits — fine for low-churn singletons |
| `:pg` | Stdlib process groups | Good default for group membership (verify) |

Rule: the fewer distributed primitives, the better — prefer partition-tolerant designs (each node self-sufficient; Oban/Postgres for coordination) over Horde-style stateful clusters unless you truly need global process placement.

```elixir
# config/runtime.exs — libcluster topology (verify strategy module names)
config :libcluster,
  topologies: [
    k8s_dns: [strategy: Cluster.Strategy.KubernetesDNS, config: [application_name: "my_app"]]
  ]
```

## Caching & State

| Tool | Use | Pitfall |
|---|---|---|
| ETS (stdlib) | First tool for shared local state / read cache | Table dies with its owner process — plan `:heir` or restart logic |
| persistent_term | Global read-optimized terms (config, feature flags) | ⚠️ updates trigger global GC scans — only for rarely-changing values |
| Cachex | Featureful local cache: TTL, stats, fallback loaders | (verify version) |
| Nebulex | Multi-tier / distributed cache abstraction | More moving parts; only when local ETS truly isn't enough |

```elixir
:ets.new(:my_cache, [:named_table, :set, :public, read_concurrency: true])
:ets.insert(:my_cache, {key, value, System.system_time(:millisecond) + ttl_ms})
```

## Observability

| Package | Role | Notes |
|---|---|---|
| `:telemetry` | The event bus — every library emits `[:phoenix, :endpoint, :stop]`-style events | Attach handlers/metrics at application start; non-negotiable foundation |
| Phoenix LiveDashboard | Built-in `/dev/dashboard`: metrics, ETS, sockets, applications | Ships with Phoenix; guard the route in prod |
| OpenTelemetry | `opentelemetry` + Phoenix/Ecto instrumentation packages → OTLP collector | Tracing standard (verify package names/versions) |
| PromEx | Bundled Prometheus dashboards for Phoenix/Ecto/Oban | ⚠️ maintenance slowed (verify) — still functional; plain telemetry + prometheus.ex? exporter is the fallback (verify) |

Canonical handler attach:

```elixir
:telemetry.attach(
  "my-app-request-logger",
  [:phoenix, :endpoint, :stop],
  &MyApp.Telemetry.handle_event/4,
  nil
)
```

Metrics live in `Telemetry.Metrics` definitions consumed by LiveDashboard/PromEx (verify package name: `telemetry_metrics`).

Minimum viable setup: emit/receive `:telemetry` events everywhere → `Telemetry.Metrics` summary definitions → LiveDashboard in dev/staging → OpenTelemetry (or Prometheus) exporter in prod. Skip PromEx unless its dashboards are the deliverable.

## AI / ML

| Package | Role |
|---|---|
| Nx | Tensors + numerical definitions (`defn`), JIT compilation |
| Axon | Neural networks on Nx (verify) |
| Bumblebee | Run pre-trained transformers (embeddings, chat) inside BEAM (verify) |
| EXLA | XLA compiler backend — makes Nx/Axon fast |
| Livebook | Notebooks: exploration, Nx models, Kino widgets (verify) |

Agent-facing tooling (2026):

- **Phoenix 1.8 generated apps ship AGENTS.md** — keep it accurate when you add tooling.
- **Tidewave** (tidewave.ai) — MCP server for Phoenix apps: agents read routes/logs, run code in-app.
- **HexDocs MCP** — semantic search over hexdocs.
- ⚠️ "LocalDocs" is **not** real; offline docs = `mix hex.docs fetch` / offline mode.

Canonical Nx/EXLA usage:

```elixir
import Nx.Defn

defn softmax(t), do: Nx.exp(t) / Nx.sum(Nx.exp(t))

Nx.Defn.default_options(compiler: EXLA)  # JIT via XLA (verify option name)
```

Scoping: Nx/Axon/Bumblebee are for **local inference and numerics**. If the task is calling an LLM API, you need an HTTP client (Req) — not Nx. Livebook is the fastest way to prototype any of it.

## Dev Tooling 2026

| Tool | Version | Role |
|---|---|---|
| mise | — | De facto version manager (asdf legacy); pin erlang + elixir in `.mise.toml` |
| Expert | RC (mid-2026) | Official LSP amalgam: ElixirLS + Lexical + Next LS. Next LS archived; Lexical absorbed |
| ElixirLS | 0.31.0 | Maintained; **safest LSP default** until Expert stabilizes |
| Credo | 1.7.19 | Static analysis; custom rules in `.credo.exs` |
| Styler | 1.12.2 | Autofixing style plugin layered on `mix format` |
| Sobelow | — | Phoenix-focused security static analysis |
| Benchee | 1.5.1 | Benchmarks |
| StreamData | 1.4.0 | Property-based tests (`use ExUnitProperties`) |
| excoveralls | — | Coverage reporting (verify) |
| dialyxir | — | Dialyzer wrapper; supplement to compiler types on 1.19/1.20 |
| Burrito | 1.6.0 | Self-extracting cross-platform release binaries |
| ExDoc | (verify) | Docs generator behind hexdocs.pm; `@doc since:` tags surface per feature |

```toml
# .mise.toml — toolchain pins
[tools]
erlang = "29.0"
elixir = "1.20.4"
```

```elixir
# .formatter.exs — Styler as an autofix formatter plugin
[
  import_deps: [:phoenix, :ecto],
  plugins: [Styler, Phoenix.LiveView.HTMLFormatter],
  inputs: ["{mix,.formatter}.exs", "{config,lib,test}/**/*.{ex,exs}"]
]
```

## Process Pools & Utilities (verify all)

| Package | Role | Cautions |
|---|---|---|
| NimblePool | Pooling worker processes (Dashbit) | For expensive resource handles (verify health) |
| Poolboy | Classic pool | Aging; verify before new use |
| `:pool` / hand-rolled | Simple cases | An Ecto DBConnection-style pool often already exists for your resource |

## Security

- **Sobelow** in CI — catches Phoenix config issues, XSS/SQLi patterns, directory traversal.
- **`mix hex.audit`** — checks deps against Hex security advisories (verify invocation surface).
- **SBoM posture** — Elixir 1.19+ produces OpenChain-certified, signed CycloneDX/SPDX SBoMs; generate in release CI, don't hand-roll.
- ⚠️ Never `String.to_atom/1` user input regardless of OTP's lifted atom-size limit — atom table remains unbounded.

```bash
mix sobelow --config      # Phoenix security scan (verify flags)
mix hex.audit             # deps vs Hex security advisories
mix hex.docs fetch <pkg>  # offline docs — there is no "LocalDocs" product
```

## Choosing a Library — Checklist

1. **Maintained?** Last release/commit < ~12 months; issues triaged; archived on hex/github = walk away.
2. **Adoption**: hex download trend + who depends on it.
3. **Docs**: hexdocs quality, `@doc since:` tags, examples matching current APIs.
4. **License**: MIT/Apache-2 preferred; flag copyleft/commercial early.
5. **Floors**: package's Elixir/OTP requirements vs your project's — check before pinning.
6. **Commercial flags**: Oban Pro/Web are paid; know before the buildout depends on them.
7. **Native risk**: NIFs / port binaries → slower CI, musl/glibc and cross-compile pain.

### Batteries vs stdlib-first

| Need | Stdlib first | Reach for a dep when |
|---|---|---|
| JSON | `JSON` (Elixir 1.18+) / `:json` (OTP 27+) | Older floors or custom encoders → Jason |
| HTTP client | — | Basically always → Req (Finch under it) |
| Jobs / cron | `:timer` for toys only | Oban (Postgres); GenStage/Broadway for streaming ingestion |
| Cache | ETS / persistent_term | TTLs/stats → Cachex; tiers → Nebulex |
| Date math | `Date`/`DateTime`/`Duration` + `shift` | Rarely — Timex only for legacy codebases |
| Validation | — | Ecto changesets, even without a DB |
| HTTP server | — | Bandit (+ Plug); Phoenix for real apps |
| Clustering | `:pg` / `:global` simple cases | libcluster (+ Horde, health verify) for real formations |
| Testing | ExUnit + StreamData properties | excoveralls/mox as needed |
| Types | Elixir 1.20 compiler diagnostics | dialyxir as supplement |

Rule of thumb: **Phoenix + Ecto + Oban + Req + telemetry** covers ~90% of apps; add a library only when the stdlib API is missing, unsafe, or the package is the de facto standard.

Red flags — do not adopt: last commit > 1 year on a library that isn't "done"; permanent 0.x with breaking churn between minors; missing or broken hexdocs; a fork of a fork; issues auto-closed without resolution; a repo whose primary maintainer publicly stepped away (the Next LS / Lexical pattern).
