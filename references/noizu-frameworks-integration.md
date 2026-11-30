# Noizu Frameworks Integration

> Concise integration reference for working in repos built on the Noizu Elixir framework ecosystem.
> Read when: you encounter `def_entity`, `Noizu.Repo`, `sref`, `use Noizu.Service`, `GenAI.Thread`, `InferenceProviderBehaviour`, `Noizu.Context`, or the `noizu_labs_*` / `genai*` hex packages.

## Provenance

Working distillation of the `noizu-frameworks` skill (authoritative deep source). This file is a standalone quick-reference for the `elixir-engineer` skill. For full API details, consult `noizu-frameworks` directly.

---

## Framework Landscape

| Library | Hex Package | Purpose |
|---------|------------|---------|
| `noizu_labs_core` | `noizu_labs_core` | EntityReference Protocol, Context, Records — foundation for all Noizu libs |
| `noizu_labs_entities` | `noizu_labs_entities` | `def_entity`, `def_repo`, field annotations, persistence macros |
| `noizu_labs_services` | `noizu_labs_services` | Distributed worker pools, `s_call!`/`s_cast!`, cluster coordination via `:syn` |
| `genai_core` | `genai_core` | ThreadProtocol, type system (Message, ChatCompletion, Tool, Model), graph execution |
| `genai` | `genai` | 9 LLM provider implementations (Anthropic, OpenAI, Gemini, Mistral, Groq, XAI, DeepSeek, Ollama, Zai) |
| `genai_local` | — | Local inference bridge between genai_core and ex_llama |
| `ex_llama` | `ex_llama` | Rustler NIF wrapping llama.cpp; 27 built-in chat templates |
| `elixir-weaviate` | `noizu_weaviate` | Weaviate vector DB client with class DSL and GraphQL queries |
| `fragmented_keys` | `fragmented_keys` | Composite cache-key invalidation via versioned tags |
| `smart_token` | `smart_token` | Stateful, auditable, single-use or time-limited auth tokens |
| `seed_helper` | `seed_helper` | Incremental, idempotent DB seeding with dependency ordering |
| `elixir-github` | `noizu_github` | Thin GitHub REST API client |
| `sendgrid_elixir` | `sendgrid` | SendGrid V3 email client with Phoenix template support |

### Dependency Lineage

```
noizu_labs_core (leaf)
├── noizu_labs_entities
│   └── noizu_labs_services
├── genai_core
│   └── genai
│       └── genai_local → ex_llama
└── smart_token

Independent: fragmented_keys, seed_helper, elixir-github, elixir-weaviate, sendgrid_elixir
```

### Generation Table

| Era | Stack | Pattern | Notes |
|-----|-------|---------|-------|
| V1 (legacy) | Older monolithic Noizu libs | Single combined package | Predates current split (unverified details — consult noizu-frameworks skill) |
| V2 (current) | `noizu_labs_core` → `entities` → `services` | Macro-driven scaffolding, ERP protocol, Context threading | The active, documented generation |
| New generation | `genai_core` + `genai` + providers | Protocol-driven LLM abstraction, ThreadProtocol, encoder pattern | Parallel to V2, shares `noizu_labs_core` as foundation |

---

## Entities: `def_entity` and the Entity System

### What It Generates

`def_entity do ... end` produces: struct, ERP implementation (`id/1`, `kind/1`, `ref/1`, `sref/1`, `entity/2`), Jason encoder, and `__noizu_meta__/0` callback with all annotations.

### Declaration

```elixir
defmodule MyApp.Entity.User do
  use Noizu.Entity

  @vsn 1.0
  @sref "user"                                        # String ref prefix → "ref.user.<id>"
  @persistence ecto_store(MyApp.Schema.User, MyApp.Repo) # Ecto backend

  def_entity do
    id :uuid                                              # UUID v4 auto-generated
    field :name
    field :email
    field :role, :viewer                                   # Default value
    field :time_stamp, nil, Noizu.Entity.TimeStamp         # created_on + modified_on
    field :author, nil, Noizu.Entity.UUIDReference         # Entity cross-ref

    @transient true
    field :computed_score                                  # Memory-only, not persisted

    @pii :sensitive
    field :ssn                                             # Redacted in logs/inspect

    @restrict :admin
    field :internal_notes                                  # ACL-gated on access

    @json as: :display_name
    field :name_formatted                                  # Alias in JSON output

    @json omit: true
    field :password_hash                                   # Excluded from JSON
  end

  jason_encoder()                                          # Opt into Jason encoding
end
```

### Field Annotations

| Annotation | Effect |
|------------|--------|
| `@transient true` | Skip persistence entirely; memory-only field |
| `@pii :sensitive` / `@pii :low` | Redact in logs and inspect output |
| `@restrict :admin` / `@restrict :user` / `@restrict {:role, :manager}` | ACL gate on serialization/access |
| `@json true` / `@json omit: true` / `@json as: :alias` | Control Jason encoding behavior |
| `@vsn 1.0` | Schema version for migration-on-read evolution |
| `@sref "prefix"` | String ref prefix for `sref/1` output |

### Persistence Layers

```elixir
@persistence ecto_store(SchemaModule, RepoModule)  # Ecto/SQL (primary)
@persistence dummy_store()                          # No-op for testing
# Mnesia support via nuamnesia optional dep (unverified — consult noizu-frameworks skill)
```

Multiple persistence layers can coexist (e.g., Ecto primary + Mnesia cache).

### Metadata Inspection

```elixir
Noizu.Entity.Meta.meta(MyApp.Entity.User)        # Full metadata map
Noizu.Entity.Meta.sref(MyApp.Entity.User)         # "user"
Noizu.Entity.Meta.persistence(MyApp.Entity.User)  # Persistence config
Noizu.Entity.Meta.repo(MyApp.Entity.User)         # Repo module
Noizu.Entity.Meta.fields(MyApp.Entity.User)       # Field definitions
```

### Built-in Field Types

| Type | Module | Fields |
|------|--------|--------|
| TimeStamp | `Noizu.Entity.TimeStamp` | `created_on`, `modified_on` |
| UUIDReference | `Noizu.Entity.UUIDReference` | Reference to another entity by UUID |
| Extended UUIDReference | `Noizu.Entity.Extended.UUIDReference` | Reference with metadata (unverified — consult noizu-frameworks skill) |
| Path | `Noizu.Entity.Path` | Hierarchical path data (unverified — consult noizu-frameworks skill) |

### Entities vs Raw Ecto Schemas

| Aspect | Noizu Entity | Raw Ecto Schema |
|--------|-------------|-----------------|
| Definition | `def_entity` macro | `schema "table" do ... end` |
| Identity | Auto-implements ERP (ref, sref, entity) | Manual implementation required |
| Access control | `@restrict`, `@pii` annotations | None built-in |
| JSON encoding | `jason_encoder()` with `@json` annotations | Manual `@derive {Jason.Encoder, ...}` |
| Schema versioning | `@vsn` with migration-on-read | Manual migrations only |
| Persistence backend | Pluggable (Ecto, Mnesia, dummy) | Ecto only |
| Metadata | `__noizu_meta__/0` introspection | None |
| When to prefer | Any domain entity in a Noizu repo | Simple read-only projections, legacy tables |

---

## Repos: `Noizu.Repo`

### Definition

```elixir
defmodule MyApp.Entity.Users do
  use Noizu.Repo
  def_repo()           # Generates CRUD from entity's @persistence
  jason_repo_encoder() # Optional: Jason for list responses
end
```

### Generated CRUD Surface

`def_repo` generates standard operations keyed off the entity's `@persistence`:

| Function | Purpose |
|----------|---------|
| `get/3` | Fetch by ID + context |
| `create/3` | Persist new entity |
| `update/3` | Persist changes |
| `delete/3` | Remove entity |
| `list/3` | List with filtering (unverified signature — consult noizu-frameworks skill) |

### Noizu.Repo vs Ecto.Repo

| Aspect | Noizu.Repo | Ecto.Repo |
|--------|-----------|-----------|
| Creation | `use Noizu.Repo` + `def_repo()` macro | `use Ecto.Repo, otp_app: :my_app` |
| API surface | `get/3`, `create/3`, `update/3`, `delete/3`, `list/3` (entity-centric) | `get/2`, `insert/1`, `update/1`, `delete/1`, `all/1` (query-centric) |
| Context threading | Every call takes `context` as last arg | No context parameter |
| Caching/invalidation | Hooks into `@persistence` backend; pairs with `fragmented_keys` (unverified integration — consult noizu-frameworks skill) | Manual via `Ecto.Adapters.SQL` cache or app-level |
| Query composability | Entity-centric; use Ecto queries in the underlying Schema module for complex cases | Full Ecto.Query DSL |
| When to use | Standard CRUD on Noizu entities | Complex joins, aggregations, raw SQL |

---

## Services: Distributed Worker Pools

### Pool Architecture

```
Pool (top-level module — use Noizu.Service)
├── PoolSupervisor (OTP root)
│   ├── Server (request dispatcher)
│   ├── WorkerSupervisor → Seg0, Seg1, … (fragmented to avoid bottleneck)
│   └── Registry (process lookup)
├── NodeManager (cross-node coordination via :syn)
├── DispatcherRouter (message routing)
└── ClusterManager (cluster-wide health)
```

`use Noizu.Service` auto-generates the five-module hierarchy: Pool, PoolSupervisor, WorkerSupervisor, Server, Worker.

### Key Patterns

```elixir
# Synchronous call (raises on error)
MyApp.TaskPool.s_call!(ref, message, context, options, timeout)

# Async fire-and-forget
MyApp.TaskPool.s_cast!(ref, message, context, options, timeout)

# Pin to specific node
MyApp.TaskPool.get_direct_link!(ref, context, options)

# Worker lifecycle
MyApp.TaskPool.wake!(ref, context, options)   # Ensure worker alive (lazy spawn)
MyApp.TaskPool.kill!(ref, context, options)   # Terminate worker
MyApp.TaskPool.reload!(ref, context, options) # Reload worker state
MyApp.TaskPool.fetch(ref, field, context, options)  # Read worker state
MyApp.TaskPool.ping(ref, context, options)    # Health check
```

### Supervision Integration

```elixir
children = [MyApp.EmailPool.spec(Noizu.Context.system(), [])]
Supervisor.start_link(children, strategy: :one_for_one)
```

### Key Behaviors

- Lazy spawning — workers created on first `s_call!`/`s_cast!`, not at startup
- Fragmented supervision — multiple segments per supervisor (target 2,500 workers/segment)
- `:syn` distributed process registry for cross-node worker discovery
- Sticky workers can be pinned to specific nodes
- Graceful message rerouting during worker respawn or node offload

---

## GenAI / LLM Provider Threads

### Thread Lifecycle

```elixir
alias GenAI.Thread.Standard, as: Thread

thread = Thread.new()
|> GenAI.with_model(:"claude-sonnet-5")
|> GenAI.with_message(:system, "You are a helpful assistant.")
|> GenAI.with_message(:user, "Explain OTP in Elixir.")
|> GenAI.with_setting(:temperature, 0.7)
|> GenAI.with_setting(:max_tokens, 1024)

{:ok, %GenAI.ChatCompletion{choices: [%{message: msg}], usage: usage}} = GenAI.run(thread, context)
```

### Thread Types

| Type | Use Case |
|------|----------|
| `GenAI.Thread.Standard` | Linear turn-by-turn; single or multi-turn without complex state |
| `GenAI.Thread.Session` | Stateful, persists conversation across multiple interactions |

### Core Types

| Type | Purpose |
|------|---------|
| `GenAI.Message` | `role` (:system/:user/:assistant/:tool) + `content` + `tool_calls` + `metadata` |
| `GenAI.ChatCompletion` | Response: `choices`, `usage` (token counts), `provider`, `model` |
| `GenAI.Tool` | Function schema: `name`, `description`, `parameters` (JSON Schema) |
| `GenAI.Model` | `model` atom, `provider` atom, `encoder` module, `details` map |
| `GenAI.Setting.*` | Hierarchical: global → provider → model; temperature, top_p, max_tokens, etc. |

### Provider Configuration

```elixir
config :genai, :anthropic, api_key: System.get_env("ANTHROPIC_API_KEY")
config :genai, :openai,    api_key: System.get_env("OPENAI_API_KEY")
config :genai, :gemini,   api_key: System.get_env("GEMINI_API_KEY")
config :genai, :ollama,   endpoint: "http://localhost:11434"
```

Runtime override: `GenAI.with_api_key(thread, provider, key)`. Switch providers by changing `with_model/2` — everything else stays the same.

### Settings Resolution Order

1. Thread-level (`with_setting`) — highest priority
2. Model-level (`with_model_setting`)
3. Provider-level (`with_provider_setting`)
4. Global config (`config :genai, :provider_name, ...`)

---

## Cache Invalidation (FragmentedKeys)

```elixir
# Build composite key from versioned tags
tag_user = FragmentedKeys.Tag.Standard.new("User", user_id)
tag_site = FragmentedKeys.Tag.Constant.new("Site", "main", 1.0)
key = FragmentedKeys.Key.new("UserProfile", [tag_user, tag_site])
cache_key = FragmentedKeys.Key.get_key_str(key)  # MD5 of tag versions

# Invalidate: bump a tag's version → all dependent keys produce new hashes
FragmentedKeys.Tag.increment(tag_user)
```

Backends: `CacheHandler.Memory` (Agent, dev/test), `CacheHandler.Redis` (Redix, production). `KeyRing` provides template factories for namespaced key families.

---

## Interplay with Stock Elixir/OTP

| Noizu Pattern | Stock Elixir/OTP Equivalent | Notes |
|---------------|---------------------------|-------|
| `use Noizu.Entity` + `def_entity` | `defstruct` + manual protocol impl | Macros generate struct + ERP + encoder + metadata in one block |
| `use Noizu.Repo` + `def_repo` | `Ecto.Repo` callbacks | Wraps Ecto with context threading; use raw Ecto for complex queries |
| `use Noizu.Service` | `GenServer` + `DynamicSupervisor` + `Registry` | Generates 5-module hierarchy with `:syn` cluster coordination |
| `s_call!` / `s_cast!` | `GenServer.call` / `GenServer.cast` | Adds context, routing, node-pinning, lazy spawn |
| `Noizu.Context` | Process dictionary / `Logger.metadata` | Explicit record threaded as function arg; no process-dict abuse |
| `Noizu.EntityReference.Protocol` | Manual `case` dispatch on type | Polymorphic identity: ID, ref tuple, sref string, or full struct all normalize |
| Erlang `record` (ref, context) | Struct | Zero overhead, pattern-matchable in function heads |
| `GenAI.ThreadProtocol` | Direct HTTP client call | Protocol-based: same API surface, swap providers via `with_model/2` |
| `InferenceProviderBehaviour` | N/A | Contract: `models/1` + `do_run/3`; add providers without modifying core |
| `:syn` process registry | `:global` / `:pg` | Used internally by Noizu.Service for cluster coordination |
| Finch HTTP pool (GenAI) | `:httpc` / Hackney | Auto-started by GenAI.Application supervisor |

### Metaprogramming Expectations

- `def_entity`, `def_repo`, `use Noizu.Service` are compile-time macros — they generate modules, struct definitions, and protocol implementations. Expect `__noizu_meta__/0` callbacks, auto-generated child modules, and convention-based module naming.
- Annotations (`@pii`, `@transient`, `@restrict`, `@json`) are module attributes accumulated at compile time. Order matters when using block syntax.

### Supervision / Telemetry

- Pools return `spec/2` for inclusion in application supervisor trees (`strategy: :one_for_one`).
- NodeManager tracks failures/minute, health metrics, and load per node (unverified telemetry integration — consult noizu-frameworks skill).

---

## Practical Guidance

| Task | Noizu Module/Pattern | Gotchas |
|------|---------------------|----------|
| Define a domain entity | `use Noizu.Entity` + `def_entity` with `@persistence ecto_store(Schema, Repo)` | Still need a separate Ecto `schema` module for the actual table definition |
| Generate CRUD | `use Noizu.Repo` + `def_repo()` on a separate module | Repo module name is convention: plural of entity (e.g., `Users` for `User`) |
| Thread context through calls | `Noizu.Context.system()`, `.admin()`, `.restricted()`, `.internal()` | Always pass as last arg; never use process dictionary |
| Normalize entity identity | `Noizu.EntityReference.Protocol.id/1`, `.ref/1`, `.sref/1` | Works on struct, ref tuple, sref string, or bare ID — `@fallback_to_any true` |
| Create a worker pool | `use Noizu.Service` + implement `__pool__`, `__worker__`, `__server__` | Workers are lazy-spawned on first call, not at boot |
| Send sync/async work to pool | `s_call!` / `s_cast!` with ref, message, context, options, timeout | `s_call!` raises on error; use `s_cast!` for fire-and-forget |
| Call an LLM | `GenAI.Thread.Standard.new() |> GenAI.with_model(:model_id) |> GenAI.run/2` | Model is an atom; provider resolved from model name or explicit `%GenAI.Model{}` |
| Add a new LLM provider | Implement `GenAI.InferenceProviderBehaviour` + `EncoderBehaviour` | Register via `config :genai, :provider_name, ...` |
| Cache with auto-invalidation | `FragmentedKeys.Key.new(name, [tags])` + `Tag.increment(tag)` to bust | Constant tags for stable dimensions (site, env); Standard tags for mutable ones |
| Generate stateful auth token | `SmartToken.new(settings) |> single_use() |> validity_period(hours: 24)` | Dual-token design prevents timing attacks; bind dynamic data with `SmartToken.bind!` |
| Seed DB incrementally | `seed({"Name", "1.0"}) do ... end` + `requires_seed({"Dep", "1.0"})` | Tracks completed seeds in DB; `set_handle`/`handle` for cross-seed data sharing |
| Vector search / RAG | `Noizu.Weaviate.GraphQL.Get` + `Where.add_near_text` → inject into `GenAI.Thread` | Configure endpoint + API key via `config :noizu_weaviate` |

---

## Recognition Checklist

When working in a Noizu-based repo, expect to encounter:

- **`def_entity do ... end`** blocks — macro-generated entity definitions with field annotations
- **`use Noizu.Repo` + `def_repo()`** — macro-generated CRUD modules
- **`use Noizu.Service`** — worker pool definitions with `__pool__`, `__worker__`, `__server__` callbacks
- **`Noizu.Repo` children** — repo modules as `MyApp.Entity.<PluralName>`
- **`sref` strings** — format `"ref.<sref-prefix>.<id>"` in logs, DB foreign keys, and cross-system references
- **`ref(module:, id:)` records** — Erlang records for in-memory entity references
- **`context` as last argument** — every service/repo function takes a `Noizu.Context` record
- **`Noizu.Context.system()` / `.admin()`** — context constructors in seeds, tests, background jobs
- **`GenAI.Thread.Standard.new() |> GenAI.with_model(...) |> GenAI.run/2`** — LLM call pattern
- **`GenAI.Provider.*` modules** — one per LLM provider, each with an Encoder sub-module
- **`FragmentedKeys.Tag.Standard.new` / `.increment`** — cache invalidation via versioned composite keys
- **`:syn` dependency** — distributed process registry required by `noizu_labs_services`
- **Umbrella `in_umbrella: true`** deps for `noizu_labs_core`, `noizu_labs_entities`, `noizu_labs_services` in monorepos
- **Ecto schema + entity separation** — `MyApp.Schema.User` (Ecto table) coexists with `MyApp.Entity.User` (Noizu entity); `@persistence` bridges them
- **`__noizu_meta__/0`** — compile-time metadata callback on every entity module