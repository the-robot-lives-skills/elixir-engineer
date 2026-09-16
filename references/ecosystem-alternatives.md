# Ecosystem Alternatives & Frontier

> Map of the 2026 Elixir package landscape: the verified defaults, the live alternatives worth knowing, and the frontier bets — with a recommendation on every contested choice.

> Read when: picking a library for a new need (HTTP, jobs, UI, clustering, parsing), auditing deps in an unfamiliar codebase, migrating off a legacy choice (Jason/Poison, Cowboy, Swarm, hackney, umbrella), or weighing a frontier bet (Ash, Hologram, Gleam, QuickBeam, ElectricSQL, FLAME). Facts verified 2026-09-02; anything less certain is marked `(verify)`.

## The 2026 Defaults Card

If a new project needs X and nothing special applies, use the default. Deviations need a written reason.

| Need | Default | Alternative worth knowing |
| --- | --- | --- |
| JSON | built-in `JSON` (Elixir 1.18+ / OTP 27+) | Jason (legacy codebases; maintenance mode) |
| Web server | Bandit (Phoenix 1.8 default) | Cowboy (incumbent prod; edge features) |
| HTTP client | Req | Finch (build client SDKs), Tesla (adapter swap), Mint (library authors) |
| HTML parsing / scraping | Floki | html5ever / lexbor NIF backends under Floki |
| Property tests | ExUnit + StreamData | — (use it; `mix test` sees it as plain ExUnit) |
| Mocks | Mox (behaviour-based) | Bypass (real HTTP), Hammox |
| Background jobs | Oban 2.24 | Quantum (pure cron), Broadway (streaming ingest) |
| Multi-node registry/supervision | Horde + libcluster | Swarm (unmaintained), `:global` (naming only) |
| Static analysis | Dialyzer + typespecs | Credo (style/lint); TypeCheck — stalling, skip for new code |
| Deploy artifact | `mix release` (bare or containerized) | Distillery — abandoned, never on new work |
| Full-stack UI | Phoenix LiveView 1.2 | Hologram (no round trips), QuickBeam (JS islands) |
| Declarative domain layer | plain Ecto until it hurts | Ash 3.x (when policy/API surface repeats) |
| Embedded/IoT | Nerves 1.14.x | AtomVM (MCUs, alpha) |
| CMS | Beacon 1.0 | hand-rolled LiveView admin |

## JSON: native vs Jason vs Poison

**Prefer built-in `JSON` (Elixir 1.18+ / OTP 27+) over Jason — because it ships with the toolchain, wraps OTP 27's `:json` NIF-backed parser, and outperforms Jason.** Jason is in maintenance mode: its plan (michalmuskala/jason#185) is a compatibility shim delegating to the built-in JSON on new Elixir, so existing dependents keep working but Jason gains nothing new. **Poison is dead in practice** — pre-1.0 API, years stale; never add it.

| | Built-in `JSON` | Jason | Poison |
| --- | --- | --- | --- |
| Status | stdlib default | maintenance mode (shim plan #185) | dead |
| Requires | Elixir 1.18+ AND OTP 27+ | any | any |
| Performance | fastest (OTP `:json`) | good | poor |
| Keys option | `keys: :atoms` | `keys: :atoms` | `keys: :atoms` |
| Struct encoding | `JSON.Encoder` / `JSON.Decoder` protocols | `Jason.Encoder` protocol | n/a |

```elixir
# Before (Jason)                       # After (built-in)
Jason.decode!(body)                    JSON.decode!(body)                 # string keys
Jason.decode!(body, keys: :atoms)      JSON.decode!(body, keys: :atoms)
Jason.encode!(map)                     JSON.encode!(map)
```

Migration notes:

- **Single seam first.** If the codebase calls `Jason.*` in 200 places, funnel through one wrapper module, then swap the engine there. This is exactly the shape of the jason#185 shim — do it in your app too:

```elixir
defmodule MyApp.JSON do
  @moduledoc "One JSON seam. Engine swaps here."
  if Code.ensure_loaded?(JSON) do   # Elixir 1.18+ / OTP 27
    defdelegate decode!(data, opts \\ []), to: JSON
    defdelegate decode(data, opts \\ []), to: JSON
    defdelegate encode!(term), to: JSON
    defdelegate encode(term), to: JSON
  else
    defdelegate decode!(data, opts \\ []), to: Jason
    defdelegate decode(data, opts \\ []), to: Jason
    defdelegate encode!(term), to: Jason
    defdelegate encode(term), to: Jason
  end
end
```

- Struct derives change name: `@derive Jason.Encoder` → `@derive JSON.Encoder` (and decoder `@derive JSON.Decoder` where relevant).
- Feature gaps exist — e.g. Jason's `pretty: true` encode option has no direct built-in equivalent in 1.18 (`(verify)` current option surface on your Elixir version). If you rely on an exotic Jason option, keep Jason via the seam rather than reimplementing.
- Phoenix still reads `config :phoenix, :json_library` (`(verify)` Phoenix's auto-detect order on your version) — set it explicitly to `JSON` on 1.18+ apps.
- ⚠️ `keys: :atoms` materializes an atom per JSON key at runtime. Feeding it external input exhausts the atom table and takes the node down. See the atom-exhaustion entry in **bugs-and-oddities**; use `:atoms` only for trusted, closed sets of keys.

## Web Servers: Bandit vs Cowboy

**Prefer Bandit on new Phoenix apps — it is the Phoenix 1.8 default, pure Elixir, and implements HTTP/1, HTTP/2, and WebSocket.** Built on Thousand Island, a pure-Elixir connection-acceptor/supervisor tree with rich telemetry (`bandit`, `thousand_island` span families) — one-liner: Thousand Island owns accept + connection processes; Bandit speaks HTTP inside them.

| | Bandit | Cowboy | elli |
| --- | --- | --- | --- |
| Language | pure Elixir | Erlang | Erlang |
| HTTP/1 + HTTP/2 + WS | yes | yes | HTTP/1 only |
| Status | Phoenix 1.8 default, active | battle-tested incumbent | dormant |
| Where you'll meet it | new projects | most existing prod | old one-off servers |

- Existing prod on Cowboy: leave it unless you have a reason — it works and is maintained. Swapping is usually one config line plus a load test.
- Swap/check like this:

```elixir
# Per-endpoint (config/runtime.exs or dev.exs):
config :my_app, MyAppWeb.Endpoint,
  adapter: Bandit.PhoenixAdapter        # or Phoenix.Endpoint.Cowboy2Adapter

# Global default for generated endpoints — exact key (verify):
config :phoenix, :adapter, Bandit.PhoenixAdapter
```

- When Cowboy stays: dependency on adapter-specific behavior or Plug shims built around Cowboy internals; HTTP/2 trailers `(verify)`; niche profiling parity. If the app runs and you don't know why it's on Cowboy, that's not a reason to migrate — it's a reason to leave it.
- Prefer Bandit for new work — because it is the tested default path in Phoenix 1.8, gets the fixes first, and pure Elixir makes stack traces legible.

## HTTP Clients: Req / Finch / Tesla / Mint / hackney / :httpc

**Prefer Req in application code — because it is the community default (0.7.x line, ~950 Hex dependents), Finch-backed, and its step pipeline folds retries, auth, and encoding into one API.** Drop lower only with a reason.

| Library | Level | Use it when |
| --- | --- | --- |
| Req 0.7.x | high-level, Finch-backed | default for all app HTTP |
| Finch | pooling layer (Mint-based) | building client SDKs; you need direct control of pools |
| Tesla | middleware DSL, adapter-swappable | wrapping third-party SDKs; swapping adapters (finch/hackney/mint) |
| Mint | low-level HTTP/1+2, no process model | library authors; custom transports/proxies |
| hackney | legacy pool client | never on new work; migrate when touched |
| `:httpc` | OTP inets | zero-dependency one-off scripts only |

```elixir
# Req: the whole common case
req =
  Req.new(
    base_url: "https://api.example.com",
    retry: :transient,                       # retries on 5xx/timeouts w/ backoff
    connect_options: [timeout: 5_000],
    finch: MyApp.Finch                       # shared pool, see below
  )

Req.get!(req, url: "/users/1", auth: {:bearer, token}).body
Req.post!(req, url: "/users", json: %{name: "Ada"}).body
```

```elixir
# Finch pooling — one child, per-host pools; give it to Req
children = [
  {Finch,
   name: MyApp.Finch,
   pools: %{
     default: [size: 10],
     "https://api.example.com" => [size: 20, count: 4, protocols: [:http2]]
   }}
]
```

- Retries/middleware: Req steps are the middleware. `retry: :transient` (or a keyword list with `delay`, `max_retries`) covers most needs; custom behavior = append request/response steps (`Req.Request.append_request_steps/2`), not a wrapper module:

```elixir
# Attach an auth step once; every request through `req` carries it
req =
  req
  |> Req.Request.append_request_steps(
    inject_api_key: fn req ->
      Req.Request.put_header(req, "x-api-key", fetch_key())
    end
  )
```

- Tesla's test seam: `adapter: Tesla.Adapter.Finch` in prod, `Tesla.Mock` in tests — a clean Mox-able boundary when you wrap a third-party SDK:

```elixir
# test support
Tesla.Mock.mock(fn %{method: :get, path: "/users/1"} ->
  %Tesla.Env{status: 200, body: %{"id" => 1}}
end)
```

- Req tests without HTTP: dependency-inject a `Req.Step`/fun, or run against `Bypass`. Keep the client behind one module either way.
- ⚠️ Don't build ad-hoc retry loops around Finch/Mint — you'll rebuild Req badly. If you're writing a retry loop, you wanted Req.
- hackney appears in older stacks (often via Tesla default adapter). When you meet it: pin the Tesla adapter to Finch first, then drop hackney from the tree.

## HTML & Parsing

**Prefer Floki — because it is the de-facto HTML/CSS-selector library, pure-Elixir by default with pluggable NIF parsers.** Backends: html5ever (Rust NIF) and lexbor bindings (via `fast_html`) — switch for speed or HTML5 spec conformance; mochiweb-based default is fine for most jobs.

```elixir
# Scraping pattern: Req + Floki
titles =
  "https://example.com/blog"
  |> Req.get!()
  |> Map.get(:body)
  |> Floki.parse_document!()          # or parse_fragment!/1
  |> Floki.find("h2.post-title a")
  |> Enum.map(&Floki.text/1)

# attributes: Floki.attribute(doc, "a", "href")
```

- For feeds/XML: `Saxy` (fast streaming SAX) or `SweetXml` (XPath, legacy-friendly). For JSON-as-parser targets, see the JSON section above.
- Parser correctness is a property-testing target: feed generated garbage/edge HTML through StreamData and assert invariants (no crashes, idempotent text extraction). See the StreamData guidance in the testing references.
- ⚠️ Don't regex HTML. If the page is JS-rendered, Req+Floki gets nothing — you need headless browsing; say so rather than scraping an empty shell.

## Full-Stack UI: LiveView vs Hologram vs the rest

**Prefer LiveView as the default — because it is mature (1.0 shipped Dec 2024; 1.2 current), server-authoritative state over one WebSocket, and the whole Phoenix ecosystem (components, forms, testing, telemetry) targets it.**

| Option | Model | Status 2026-09 | Verdict |
| --- | --- | --- | --- |
| Phoenix LiveView | server state over WS, server-rendered diffs | 1.0 Dec 2024 → 1.2 current, mature | default |
| Hologram | compiles a subset of Elixir to browser JS — client+server run Elixir, no round trips, offline-capable | 1.0-era maturity; sponsored by Curiosum | promising, higher risk — see below |
| Surface | LiveView component DSL | dormant — LiveView absorbed its component model (HEEx function components) | legacy; don't adopt |
| PhoenixVapor | early no-compile-down alternative | very early | (unverified — watch only) |
| QuickBeam | JS run inside BEAM contexts | pre-1.0 (~0.10.x) | niche fit — see its section below |

- **Hologram**: the bet is real — write Elixir, get browser JS, no state round trips, offline-capable UIs. The cost: a constrained Elixir subset, a young ecosystem, and 1.0-era maturity — expect rough edges and a smaller talent pool. Use it deliberately on UIs where round-trip latency or offline genuinely matters; hand implementation off to the **hologram-engineer** skill rather than freelancing it. Otherwise LiveView.
- Surface: if you find it in a codebase, plan the migration to plain HEEx function components — the concepts map almost one-to-one; the library is not going anywhere.
- Prefer LiveView over an SPA for CRUD/productivity surfaces; reach for React/Vue only when the feature is genuinely client-heavy (canvas, 3D, offline-first) — and then consider QuickBeam-style islands before adding a full JS build.

## Ash vs Plain Ecto

Verified 2026-09-02: `ash` 3.32.x, `ash_postgres` 2.12. Ash resources declare actions/attributes/relationships/policies and are grouped into **Domains**; Ecto is still underneath — AshPostgres compiles resources to Ecto queries against your Postgres schema.

| Package | Version (2026-09) | Role |
| --- | --- | --- |
| ash | 3.32.x | declarative resource framework |
| ash_postgres | 2.12 | data layer over Ecto/Postgres |
| ash_authentication | 4.x | auth (password/OAuth/tokens) |
| ash_graphql | current | GraphQL API from resources |
| ash_json_api | current | JSON:API from resources |
| ash_phoenix | current | forms/LiveView integration |
| ash_oban | current | scheduled/queued actions |

```elixir
defmodule MyApp.Tickets.Support do
  use Ash.Domain, otp_app: :my_app
  resources do
    resource MyApp.Tickets.Ticket
  end
end

defmodule MyApp.Tickets.Ticket do
  use Ash.Resource, domain: MyApp.Tickets.Support, data_layer: AshPostgres.DataLayer

  postgres do
    table "tickets"
    repo MyApp.Repo
  end

  attributes do
    uuid_primary_key :id
    attribute :subject, :string, allow_nil?: false
  end

  relationships do
    belongs_to :reporter, MyApp.Accounts.User
  end

  actions do
    defaults [:read]
    create :open do
      accept [:subject]
      change relate_actor(:reporter)
    end
  end

  policies do
    policy always() do
      authorize_if actor_attribute_equals(:admin, true)
    end
  end
end
```

**Choose Ash when** the same concern repeats across many resources — per-resource authorization policies, soft flows (create/approve/close), and multiple API surfaces (GraphQL + JSON:API + LiveView forms) that should stay consistent. That repetition is what Ash deletes; one declaration feeds queries, policies, forms, and APIs.

**Choose plain Ecto when** the app is schema-centric, leans on hand-tuned SQL, has a thin API surface, or the team is averse to framework magic. Ecto queries are explicit and greppable; Ash moves that explicitness into DSL — powerful, but you debug the framework when it surprises you.

- Mid-project adoption: possible but nontrivial (recurring elixirforum threads) — adopt per-domain, not app-wide, and don't mix Ash and hand-rolled context functions over the same tables.
- ⚠️ Bus factor: core is Zach Daniel + a small team. Mitigate: pin exact versions, schedule upgrade windows, keep Ash at the domain boundary so worst-case retreat is per-domain, not per-app.
- Prefer plain Ecto for greenfield until the repetition threshold is crossed — because Ash's payoff is consistency at scale, and small apps pay its learning curve without collecting it.

## IoT & Embedded: Nerves / AtomVM

| | Nerves | AtomVM |
| --- | --- | --- |
| Target | Linux-class SBCs (Raspberry Pi Zero/3/4/5, BeagleBone, x86_64, Grisp) | microcontrollers (ESP32 et al.) |
| Model | full OTP bundled into `fwup` firmware images, A/B OTA | minimal BEAM on MCU, Elixir/Erlang subset |
| Version | 1.14.x, maintained | v0.7-alpha |
| Fleet/OTA | NervesHub — OSS self-hosted; managed = NervesCloud; client lib `nerves_hub_link` | none of the kind |

- Nerves: firmware = OTP runtime + your release, packaged by `fwup`; tooling is `mix nerves.new` → `mix firmware` → `mix burn`. Treat the device as a Phoenix-adjacent deploy target, not exotic.
- AtomVM: BEAM on ESP32-class hardware; got the ElixirConf EU 2025 keynote. Alpha — prototype-grade; for shipping MCU firmware today it's a research bet, not a default.
- ⚠️ **Grizzly is Z-WAVE, not Zigbee.** `grizzly` 9.x (SmartRent) speaks Z-WAVE. There is **no mature BEAM Zigbee stack** — Zigbee means serial/NCP protocol work or bridging to a dongle driver outside the BEAM. Don't let a `grizzly` dependency in a codebase read as "Zigbee support".

```console
mix nerves.new sensor_hub --target rpi4
cd sensor_hub
mix firmware            # build .fw image
mix burn                # flash SD card
mix nerves_hub.device   # fleet provisioning via NervesHub
```

## Gleam: the Other BEAM Language

Verified 2026-09-02: Gleam v1.18.x, steady release cadence, ~21k GitHub stars — niche but fast-growing. Gleam compiles to **Erlang AND JavaScript**; the Erlang output is plain `.beam` modules, so **Elixir↔Gleam interop goes both ways**: Elixir calls Gleam functions directly as Erlang modules, and Gleam reaches Elixir/Erlang via `@external` FFI.

| | Gleam on BEAM | Gleam on JS |
| --- | --- | --- |
| Maturity | production-usable | production-usable |
| With | standard OTP ecosystem (Erlang libs) | `gleam-javascript` runtime |
| UI | Lustre (Elm-architecture, SSR) | Lustre (same code, browser) |

- Ecosystem worth knowing: **Lustre** (Elm-architecture UI, server-side rendering), **Wisp** (web framework), **mist** (web server). No macros, no metaprogramming — static types and algebraic data types instead, with strong inference.
- When an Elixir engineer reaches for it: (1) you want static types on the BEAM for a greenfield service; (2) isomorphic BEAM+browser code (validation, domain logic shared client/server via the JS target); (3) type-safe hot paths embedded in a larger Elixir system. Not: mid-delivery teams with deep Phoenix/Ecto integration — interop is real but tooling attention splits.
- Calling Gleam from Elixir:

```elixir
# Gleam: src/my_app/things.gleam
#   pub fn double(x: Int) -> Int { x * 2 }

# Elixir — Gleam compiles to plain Erlang modules on the BEAM:
:my_app@things.double(2)   #=> 4
# (verify module naming: `my_app@things` vs mangled `my_app@@things` forms;
#  check the emitted .beam in _build or `:code.all_loaded()` rather than guessing)
```

- Reverse direction, in Gleam: `@external(erlang, "my_elixir_mod", "run") fn run() -> Nil` — that's the FFI seam.
- Prefer Elixir for the app shell and Gleam for typed cores — because the two interoperate at module level and you keep Phoenix/Ecto's ecosystem where it's strongest.

## QuickBeam: JS inside the BEAM

Verified 2026-09-02: [github.com/elixir-volt/quickbeam](https://github.com/elixir-volt/quickbeam). QuickJS embedded via **Zigler NIFs**; each runtime context is a **GenServer** owning an isolate. JS values map to BEAM terms directly — **no JSON serialization hop**. TypeScript transpiled via an **OXC**-based pipeline (no Node in the deploy); DOM via **lexbor**.

- **LiveView integration**: contexts can be linked to a LiveView process so the JS context is cleaned up on disconnect.
- Examples ship for Preact SSR and Phoenix Channels.
- **Beam API** exposes BEAM primitives to JS: PIDs, monitors, RPC, and a `:pg`-backed BroadcastChannel.

```elixir
# Illustrative — pre-1.0 API, check the README for exact calls
{:ok, ctx} = QuickBeam.start_link()
QuickBeam.eval(ctx, "1 + 1")                              # JS value ↔ BEAM term, no JSON
QuickBeam.eval(ctx, "({greet: n => `hi ${n}`}).greet('beam')")
QuickBeam.link_context(ctx, liveview_pid)                 # cleanup on disconnect
```

- Use-case fit: sandboxed user-supplied JS (agents, calculators, template hooks), SSR islands for JS component ecosystems inside Phoenix, JS-heavy LiveView interop without a Node sidecar.
- ⚠️ Early-stage risk verdict: pre-1.0 (~0.10.x), 417 stars, young org, MIT. Promising, not a foundation. If you use it: pin the exact version, isolate every call behind your own module seam, and budget for API churn. Don't architect core product flows around it yet.

## Distributed State & Clustering

**Prefer Horde over Swarm — because Swarm is unmaintained and Horde is the standard: distributed `Registry` + `DynamicSupervisor` with delta-CRDT replication. Always pair it with `libcluster` for node discovery.**

```elixir
# libcluster: pick the strategy per platform (Gossip LAN, DNSPoll, Kubernetes)
config :libcluster, topologies: [
  fly6pn: [strategy: Cluster.Strategy.DNSPoll,
           config: [poll_interval: 5_000,
                    query: "myapp.internal",        # Fly.io WireGuard private net
                    node_basename: "myapp"]]
]

# Horde: registry + supervisor that survive node churn
{Horde.Registry, name: MyApp.DistRegistry, keys: :unique},
{Horde.DynamicSupervisor, name: MyApp.DistSupervisor, strategy: :one_for_one}
```

- Fly.io pattern: private networking is WireGuard (6PN) — every machine reaches every other on `.internal` names, so libcluster's DNS strategy (`Cluster.Strategy.DNSPoll`) or a Fly-specific libcluster package is all you need. No public ports.
- Using Horde in practice — names must go through Horde's registry (not local `Registry`), and children start through the Horde supervisor so any node can own them:

```elixir
# Register a named process on the distributed registry
Horde.Registry.register(MyApp.DistRegistry, {:session, id}, self())

# Start a child wherever the cluster has capacity — not pinned to this node
child = {MyApp.Work.Session, session_id: id}
Horde.DynamicSupervisor.start_child(MyApp.DistSupervisor, child)
```

- `:global` works for coarse naming but its partition behavior (majority quorum, silent side unregistration) bites in real splits — see the `:global` cautions in the **concurrency-and-scalability** reference before reaching for it.
- ⚠️ The rule that keeps you out of trouble: **Horde places processes; it is not a database.** Keep authoritative state in Postgres; node memory is cache and transient process state at best. Anything a node can lose on partition must be reconstructable from Postgres or disposable.

## Background Jobs

**Prefer Oban — because it is the default (OSS 2.24): Postgres-backed queues, isolated jobs, telemetry, and a cron plugin, with no extra infra.** Oban Pro and Oban Web are the commercial tiers from Soren (oban.pro) — workflows, bulk insert engines, dashboards; worth it once you have multi-step pipelines or heavy throughput.

```elixir
# deps: {:oban, "~> 2.24"}
config :my_app, Oban,
  repo: MyApp.Repo,
  queues: [default: 10, mailers: 20],
  plugins: [
    {Oban.Plugins.Cron, crontab: [{"0 2 * * *", MyApp.Work.NightlyRollup}]},
    Oban.Plugins.Pruner
  ]

# fire-and-insert (safe across nodes)
%{user_id: user.id} |> MyApp.Work.Welcome.new() |> Oban.insert()
```

- **Quantum** (cron) remains the go-to pure scheduler `(verify current maintenance cadence)` — but prefer `Oban.Plugins.Cron` when the scheduled work is a job anyway: one execution model, retries, and history for free.
- **When GenStage/Broadway instead**: consuming external queues/streams (Kafka, SQS, high-rate event pipelines) where you need demand-driven backpressure over data streams rather than durable job execution — see **concurrency-and-scalability** for the GenStage/Broadway decision.
- ⚠️ Don't run scheduled work on `:timer`/`Process.send_after` in a single supervisor and call it cron — no persistence, no retry, no dedup across nodes. That's what Oban's cron plugin is for.

## Cutting Edge 2025-2026

| Tech | Version (2026-09) | What it is | Recommendation |
| --- | --- | --- | --- |
| FLAME | 0.5.x (phoenixframework org) | spin up whole copies of your app as elastic "lambdas" (Fly Machines, EC2) for heavy work | solid if your provider is supported; elastic side-jobs without a queue |
| ElectricSQL | electric.ax + `phoenix_sync` (official) | Postgres → LiveView/mobile local-first sync (Shapes); Postgres is the source of truth | strong momentum; evaluate for live dashboards/local-first mobile |
| Beacon | 1.0 | CMS built on LiveView | ⚠️ not the retired 2017 `beacon` package — check the hex page |
| wasmex | 0.15 | run WASM modules in BEAM via NIFs | good sandbox seam for foreign/untrusted compute |
| Phoenix.new | 2025 (Fly.io) | AI app builder generating Phoenix apps | watch; its output is ordinary Phoenix you then own |
| gRPC | elixir-grpc 0.11 + `protobuf` + `buf` | protobuf/gRPC stack | small-team maintained; only when interop demands gRPC — otherwise JSON APIs |
| TypeCheck | stalled since 2024 | runtime type validation from specs | skip for new code — prefer typespecs + Dialyzer |
| Tidewave | current (Dashbit) | dev-server tooling exposing your project to AI coding agents | useful companion for agent-driven dev |
| HexDocs MCP | current | hexdocs as an MCP server for agents | use it — grounded docs beat hallucinated APIs |
| set-theoretic types | Elixir 1.20 milestone | gradual, set-theoretic type system for the language | track it; don't block work on it |

Vetting note: during verification for this document, one plausible-sounding package ("Horizon") **could not be verified to exist at all**. That is the standing lesson: every frontier claim gets checked (Hex page, repo recency, docs, dependents) before it reaches a production plan — the absence of evidence is silent until you look.

## Umbrella vs Single App

**Prefer a single app with clean module boundaries — because the community consensus (hexdocs umbrella guidance) is that umbrella friction rarely pays for greenfield work.** An umbrella's deps/path config, test orchestration, and release plumbing add ceremony from day one and pay off only under real boundaries.

Reach for umbrella only when you have: genuinely separate deployables, truly shared libraries with independent release cadences, or team boundaries that enforce compile-time walls.

- Single app + `MyApp.Billing` / `MyApp.Identity` context modules gives you 90% of the discipline for 10% of the cost.
- Migration path: single → umbrella later is mechanical-ish (contexts become apps, paths are rewired). ⚠️ The reverse — collapsing an umbrella into a single app — is painful. If you must pick wrong, pick single.
- ⚠️ Umbrella apps that share a DB and always deploy together are the worst of both worlds: all the ceremony, none of the isolation. If you inherit one, don't add a new umbrella child — add a context.

## Choosing Among Competitors

### Legacy names you'll meet in unfamiliar codebases

When auditing an older codebase, these dep names map to verdicts fast:

| You find | Verdict |
| --- | --- |
| `poison` | dead — migrate to built-in `JSON` |
| `httpoison` / `httpotion` | legacy — migrate to Req |
| `hackney` (direct) | legacy — hide behind Req/Finch |
| `distillery`, `exrm` | abandoned — migrate to `mix release` |
| `swarm` | unmaintained — migrate to Horde |
| `gen_stage` for jobs | fine as substrate; jobs belong in Oban |
| `surface` | dormant — port components to HEEx function components |
| `timex` | still works; prefer `DateTime` stdlib + `tzdata` for new code |
| `ex_machina` | fine, still standard for factories |
| `credo` | fine — style, not a typesystem |
| `dialyxir` | fine — the Dialyzer runner, keep it |
| `elixir_make` / Rustler NIFs | check musl/Alpine build story before adopting in prod images |

### Adoption checklist

Checklist, in order — all eight before adopting anything not on the Defaults Card:

1. **Maintenance signal** — release within the last 6 months? Closed issues triaged? A perfect library that ships yearly is a liability.
2. **Bus factor** — one author? (Ash's Zach Daniel, QuickBeam's young org — know what you're standing on.)
3. **Hex traction** — downloads and *dependents* (dependents > downloads: harder to fake).
4. **Docs quality** — guides + moduledocs, not just a README. HexDocs MCP makes this cheap to check.
5. **License** — Apache-2/MIT fine; flag anything else before it lands in a product.
6. **OTP/Elixir floor** — does it demand an OTP version your prod image can run? (e.g. built-in JSON needs OTP 27.)
7. **NIF surface** — native deps change your build story (musl/Alpine images, cross-compilation, CI time). A Rust NIF on Alpine is a project, not a dep.
8. **Escape hatch** — is there a pure-Elixir fallback behind the NIF, or an adapter interface (Tesla, Floki parsers, Req steps) you can swap?

Then close the loop with the rule this whole card exists to enforce: **defaults first; deviate only with a written reason.** The written reason is the deliverable — it's what the next engineer (or agent) reads when they wonder why the codebase runs Tesla over Req.
