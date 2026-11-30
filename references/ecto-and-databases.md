# Ecto & Persistence

> Data-layer reference for Elixir: adapters, repo config, schemas, changesets, queries, bulk ops, transactions, migrations, multi-tenancy, performance, Oban, and when not to use Ecto at all.
> Read when: writing or modifying Ecto schemas/changesets/queries, configuring a Repo, writing migrations, choosing a tenancy strategy, tuning pool/queue settings, or deciding between Postgres, ETS, DETS, Mnesia, or file/S3 storage.

## Mental model

Ecto is four layers: **adapters** (driver processes) → **Repo** (connection pool + query executor) → **Query/Schema DSL** (compile-time-checked SQL) → **Changeset** (cast/validate/constrain pipeline). Nothing is implicit: no Active Record magic, no lazy loading — every association must be preloaded, every write goes through a changeset or an explicit bulk op. If you find yourself missing magic, you are about to write a bug.

## Adapters

| Adapter (hex pkg) | Database | Feature notes under Ecto |
|---|---|---|
| `postgrex` | PostgreSQL | Full Ecto coverage: `returning:` everywhere, `ON CONFLICT`, advisory locks, JSONB, arrays, partial indexes, RLS, `DISTINCT ON`, CTEs. Default choice. |
| `myxql` | MySQL 8+ | No `RETURNING` (verify — MySQL lacks RETURNING as of 2026-09), `on_conflict` maps to `ON DUPLICATE KEY`, no exclusion/advisory-lock features. |
| `tds` | MS SQL Server | Works, thinner coverage; verify current ecto_sql support level before choosing. |
| `exqlite` | SQLite | Single-writer ⚠️ (locks the whole DB on writes); supports `RETURNING` (SQLite ≥ 3.35, verify). Good for embedded/edge/small apps and fast local test DBs. |

- Prefer **PostgreSQL** over anything else — because it is the adapter Ecto features are designed against; other adapters lag on `returning`, conflict handling, and locking.
- Add the driver explicitly: `{:postgrex, ">= 0.0.0"}` — `ecto_sql` does not pin one for you.
- ❌ Don't pick MySQL/SQLite "for simplicity" then reach for `returning:` or concurrent indexes mid-project.

## Repo configuration

```elixir
defmodule MyApp.Repo do
  use Ecto.Repo, otp_app: :my_app, adapter: Ecto.Adapters.Postgres
end
```

| Config key | Meaning | Typical value |
|---|---|---|
| `pool_size` | Connections per node | 10 (Phoenix default; verify); see pool math below |
| `queue_target` | Checkout wait before DBConnection starts complaining/sampling | 50ms default (verify defaults) |
| `queue_interval` | Interval for queue-time sampling/log | 1s default (verify defaults) |
| `timeout` | Per-query execution timeout | 15000ms default (verify) |
| `connect_timeout` | TCP/connect timeout | 5000ms default (verify) |
| `ownership_timeout` | Sandbox/ownership checkout wait (matters for tests) | 15000ms default (verify) |
| `log` | Query logging: `:debug` (default), `:info`, `false`, or `{mod, fun, args}` | `false` or `:info` in prod |
| `telemetry_prefix` | Prefix for telemetry events (default `[:my_app, :repo]`) | rarely changed |
| `migration_lock` | Migration locking strategy (Postgres: `:pg_advisory_lock`, default; verify) | default |
| `socket_options`, `ssl` | TCP tuning, TLS to DB | as needed |

Queue tuning: when all pool connections are checked out, callers wait in a queue. If a waiter's wait exceeds `queue_target`, DBConnection logs "connection not available … dropped from queue after Xms" once per `queue_interval` window and keeps waiting until `timeout` (verify exact sampling semantics). The error means: more demand than `pool_size` for longer than `queue_target`.

- Prefer **raising `queue_target`/`queue_interval` modestly (e.g. 100ms/10s) before growing the pool** — because the queue absorbs bursts cheaply; a bigger pool just moves load to Postgres.
- ⚠️ If the queue error appears steadily under load, fix the slow queries (indexes) or increase `pool_size` within your DB's connection budget — don't just silence the log.

Telemetry — attach in your telemetry supervisor:

```elixir
[:my_app, :repo, :query]  # measurements: queue_time, query_time, decode_time, pool_time?, total_time; metadata: query, params, source
```

Aggregate `query_time` + `queue_time` per `source`. Sustained `queue_time` = pool too small or queries too slow; sustained `query_time` = missing indexes.

## Schemas: `schema` vs `embedded_schema` vs schemaless

| Kind | Persists? | Use for |
|---|---|---|
| `use Ecto.Schema` + `schema "users"` | Yes | Tables. PKs, associations, `source` override. |
| `embedded_schema do … end` | No | Pure cast/validate containers; structs embedded in JSON columns (`field :line_items, {:array, LineItem}`); form-backed objects. `apply_changes/1` yields plain structs. |
| Schemaless | No | Queries over tables you don't own as schemas (`from u in "users"`); changesets with a `{data, types}` tuple. |

Schemaless changeset (documented pattern):

```elixir
types = %{name: :string, age: :integer}
{%{name: nil, age: nil}, types}
|> Ecto.Changeset.cast(%{"name" => "kim", "age" => "3"}, Map.keys(types))
```

- ✅ Prefer embedded schemas for nested JSON payloads — because cast/validation rules live with the struct, not in a giant nested changeset.
- ❌ Don't create a `schema` block for a table you never select from as a struct — use schemaless queries.

## Field types

Common `field :x, T` types: `:string`, `:binary`, `:integer`, `:float`, `:decimal`, `:boolean`, `:id`, `:binary_id`, `:date`, `:time`/`:time_usec`, `:naive_datetime`/`:naive_datetime_usec`, `:utc_datetime`/`:utc_datetime_usec`, `:map`, `{:array, T}`, `Ecto.Enum`, `:any` (polymorphic).

| Type | Notes / ⚠️ |
|---|---|
| `:binary_id` | UUID PKs. Schema: `@primary_key {:id, :binary_id, autogenerate: true}`; migration: `create table(:users, primary_key: false)` + `add :id, :binary_id, primary_key: true`. ⚠️ Random v4 UUIDs fragment B-tree locality → use UUIDv7 if available (Ecto 3.12+ has v7 generation — verify your version) or accept the write amplification. |
| `:utc_datetime` vs `:utc_datetime_usec` | ⚠️ `:utc_datetime` **truncates to whole seconds** — silently. If any caller may care about sub-second, use `:utc_datetime_usec` everywhere; mixing the two produces data that differs between write paths. |
| `:naive_datetime*` | ⚠️ No timezone. Prefer `:utc_datetime*`; convert at the edge (views/API). |
| `:decimal` | Money/tax/rates. Values are `%Decimal{}`; arithmetic via `Decimal.add/2`, `Decimal.mult/3`, `Decimal.div/2`, `Decimal.round/2`; compare with `Decimal.compare/2`, `Decimal.eq?/2` — kernel operators don't work. **Floats for money are banned** — ❌ binary float error compounds; ✅ `:decimal` + integer minor-units where possible. |
| `:map` | JSONB on Postgres (verify type mapping per adapter). ⚠️ Updates are read-modify-write in Elixir → lost-update races under concurrency; do JSON mutation in SQL (`fragment`) when concurrent writers are possible. |
| `{:array, :string}` | Postgres array. Migration default: `add :tags, {:array, :string}, default: []`. Membership queries via `fragment("? = ANY(?)", ^tag, p.tags)` or array operators. |
| `Ecto.Enum` | `field :status, Ecto.Enum, values: [:draft, :published, :archived]` — atoms in code, string/int in DB, validated at cast. ✅ Prefer over `:string` + `validate_inclusion` — because invalid values fail at cast with a typed error. |
| `:binary` | `bytea`. ✅ Keep blobs out of the DB (see File storage) — bloats tables, backups, replication. |

- Prefer **`:utc_datetime_usec` over `:utc_datetime`** — because truncation is invisible until a comparison or ordering bug surfaces.

## Associations

```elixir
schema "posts" do
  belongs_to :author, MyApp.Accounts.User          # FK author_id on posts
  has_many :comments, MyApp.Blog.Comment           # FK post_id on comments
  has_one :meta, MyApp.Blog.PostMeta
  many_to_many :tags, MyApp.Blog.Tag,
    join_through: MyApp.Blog.PostTag               # or [join: "posts_tags", through: [:post_id, :tag_id]]
  has_many :taggings, MyApp.Blog.PostTag
  has_many :tags, through: [:taggings, :tag]
end
```

| Piece | Rule |
|---|---|
| `belongs_to` | FK lives on **this** schema's table. `foreign_key:`/`references:` override names. |
| `has_many`/`has_one` | FK lives on the **other** schema's table. |
| `many_to_many` with schema module | Join schema can carry extra columns (`position`, timestamps) and be queried/preloaded directly. |
| `many_to_many` with `[join: "table", through: [fk1, fk2]]` | Ecto manages join rows implicitly. Use only when the join table is pure. ✅ Prefer a join schema for anything non-trivial — because you will eventually want `position` or direct queries. |
| `has_* :through` | Read-only traversal, composable; no FK management. |

### `on_replace` semantics (default `:raise` ⚠️)

Applies when a replacement arrives via `cast_assoc`/`put_assoc` (a new child list/set where a child id is missing):

| `on_replace` | `has_one`/`has_many` | `many_to_many` | `belongs_to` |
|---|---|---|---|
| `:raise` (default) | ⚠️ Raises at runtime — the safe default forcing a conscious choice | same | same |
| `:mark_as_invalid` | Adds changeset error, no delete | same | same |
| `:nilify` | Sets FK to nil (row survives) | n/a | Sets FK nil |
| `:update` | Updates existing child with new params | Updates join row (verify) | Updates assoc |
| `:delete` | ⚠️ **Deletes the child row** (not just unlink) | Deletes only the join row (target survives) | Deletes the associated row |

- ⚠️ `:delete` does not run Ecto changeset callbacks on the deleted rows and can hit FK violations when children have dependents — model `ON DELETE CASCADE` at the DB or handle explicitly.
- ❌ Don't set `on_replace: :delete` casually on `has_many` to "sync a list" — a client omitting one id permanently destroys that row.

## Preload patterns

```elixir
# Separate batched queries (one per assoc, IN-list per level)
Repo.preload(posts, [:author, comments: [:user]])
# Query-embedded (single round trip, join fan-out)
from p in Post, join: a in assoc(p, :author), preload: [author: a]
# Custom preload query (ordering, filtering, scoping)
Repo.preload(posts, comments: from c in Comment, order_by: [asc: c.inserted_at])
# Nested
Repo.preload(posts, author: [profile: :avatar])
```

| Rule | Why |
|---|---|
| ✅ Default to `Repo.preload` after fetching | Simple; no join fan-out; limits stay correct. |
| Use join+preload when you'd otherwise do 3+ round trips or need assoc columns in `where`/`order_by` | Fewer queries; but ⚠️ joining a `has_many` multiplies rows — `limit`/`offset` then apply to the fanned-out set, not parents. |
| Custom preload queries | Fine for ordering/scoping; ⚠️ a `where` that matches zero rows yields `[]`/missing assoc **silently** — data-dependent behavior, not an error. |
| Per-tenant scoping in preloads | ⚠️ Preload queries bypass any tenant scoping you do in context functions — re-apply tenant filters inside custom preload queries (`from c in Comment, where: c.tenant_id == ^tenant`) or you leak across tenants. |
| N+1 detection | Any `Repo.*` call inside `Enum.map` over rows is the smell. Watch telemetry/log volume scaling with row counts. ✅ Preload before iteration; aggregate in SQL (`Repo.aggregate`) instead of counting per row. |

## Changesets

```elixir
def changeset(user, attrs) do
  user
  |> cast(attrs, [:email, :name, :role])           # allowlist; unknown keys silently dropped ⚠️
  |> validate_required([:email, :name])
  |> validate_format(:email, ~r/@/)
  |> unsafe_validate_unique(:email, MyApp.Repo)    # friendly early check (race-prone)
  |> unique_constraint(:email)                     # race-proof DB-backed check
end
```

| Function | Runs where | Race-proof? |
|---|---|---|
| `cast/3`, `validate_*` | In memory | No — TOCTOU window between check and write |
| `unsafe_validate_unique/3` | SELECT before write | ⚠️ No — advisory only |
| `unique_constraint/3` | DB constraint → changeset error on `{:error, cs}` | ✅ Requires a DB unique index; without one it silently does nothing |
| `foreign_key_constraint/3`, `no_assoc_constraint/2`, `check_constraint/2`, `exclusion_constraint/2` | DB constraint translation | ✅ Same pattern: name the constraint or pass `name:` |

### Validation quick reference

| Function | Checks | Signature notes |
|---|---|---|
| `validate_required/3` | Non-nil (and non-empty-string) | ⚠️ Runs on every cast — required fields absent from params still fail if already nil |
| `validate_length/3` | `min:`, `max:`, `is:`, `count: :graphemes \| :bytes \| :words` | Use `count: :bytes` for DB-char-limit fidelity on UTF-8 |
| `validate_number/3` | `greater_than:`, `less_than_or_equal_to:`, `equal_to:`, … | Accepts Decimal values |
| `validate_format/3` | Regex match | For syntax only — email "validation" is not deliverability |
| `validate_inclusion/3` / `validate_exclusion/3` | Membership | ✅ Prefer `Ecto.Enum` for fixed vocabularies |
| `validate_confirmation/3` | Field matches `:field_confirmation` param | Passwords, emails |
| `validate_acceptance/3` | Checkbox-ish truthiness | TOS fields |
| `validate_change/3` | Custom: `fn field, value -> [{field, {msg, opts}} \| []] end` | The extension point — wrap one-liners into named private validators |

- ✅ Prefer pure `validate_*` chains over `Ecto.Multi`-encoded business rules — because validation errors collect into one changeset instead of failing transaction step 3.

- ⚠️ **Why both**: two processes can both pass `unsafe_validate_unique`, then both insert; only the DB constraint catches the loser — `unique_constraint` turns that integrity error into a normal `{:error, changeset}` instead of a 500.
- `optimistic_lock(:lock_version)` — schema-level. `Repo.update` adds `lock_version` to `WHERE`; concurrent edit → `Ecto.StaleEntryError`; caller reloads and retries. Use for user-editable aggregates, not high-contention counters.
- Error rendering for APIs:

```elixir
Ecto.Changeset.traverse_errors(changeset, fn {msg, opts} ->
  Enum.reduce(opts, msg, fn {k, v}, acc -> String.replace(acc, "%{#{k}}", to_string(v)) end)
end)
```

(Phoenix apps: `PhoenixTranslation` in views is the usual layer; keep the raw changeset in the `{:error, cs}` tuple until the edge.)

| `put_assoc` vs `cast_assoc` | When |
|---|---|
| `cast_assoc(:comments)` | Params come from outside (form/JSON) and map to assoc shape |
| `put_assoc(:tags, tags)` | You build the records in code (e.g. `Repo.all(from t in Tag, where: t.name in ^names)`) |

- ⚠️ `put_assoc(:tags, list)` **replaces the whole association** (subject to `on_replace`) — preload current children and append if you mean to add.
- ⚠️ Empty-params traps: `cast(cs, %{}, [:email])` produces no changes → `Repo.update` no-ops returning `{:ok, struct}` (validators like `validate_required` still run). Typo'd keys vanish silently (allowlist). `""` on a `:string` field stays `""` (non-string types cast `""` → nil); `validate_required` treats empty strings as missing (verify whitespace-only semantics) — trim at cast via a custom step if that matters.

## Queries

```elixir
import Ecto.Query

filters = dynamic([p], p.public == true)
filters = if title, do: dynamic([p], ^filters and ilike(p.title, ^"%#{title}%")), else: filters
filters = if author_id, do: dynamic([p], ^filters and p.author_id == ^author_id), else: filters

from p in Post,
  where: ^filters,
  order_by: [desc: p.inserted_at],
  limit: ^per_page,
  offset: ^(page * per_page)
```

| Tool | Pattern |
|---|---|
| Pin operator `^` | All external values — compile-checked type coercion |
| `dynamic/2` | ✅ Compose filters in steps instead of branching whole queries — because each branch stays one query |
| `fragment/1` | `fragment("lower(?)", p.email)`. ⚠️ **Injection**: interpolated Elixir values (`fragment("... #{x}")`) are raw SQL — user-controlled `x` = vulnerability. Pass data with `^`: `fragment("? @> ?::jsonb", p.meta, ^filter_map)`. Use fragments only for what the DSL lacks (jsonb ops, `date_trunc`, lock clauses). |
| Join types | `join`/`inner_join`, `left_join` (nil-filled structs — ⚠️ preload-style semantics, empty assoc becomes `nil`/`[]`), `inner_lateral_join` (PG `LATERAL`, top-N-per-group), `cross_join`; `join: x in Thing, on: x.id == ^external_id` for non-association joins |
| CTEs | `with_cte` in `from` (Ecto ≥ 3.10, verify) with `recursive_ctes: true` for recursive queries — ✅ prefer over raw-SQL fragments when the shape fits |
| Subqueries | `from u in User, where: u.id in subquery(from p in Post, select: p.author_id)`; subqueries also valid in joins/select. |
| Windows | `windows: [w: [partition_by: p.author_id, order_by: [desc: p.inserted_at]]]`, `select: %{rn: row_number() |> over(:w)}` — dedupe-to-latest, running totals. |
| `distinct` | `distinct: true` (SELECT DISTINCT) or PG `DISTINCT ON`: `distinct: [desc: p.author_id]`. ⚠️ On Postgres, `DISTINCT ON` expressions must lead `order_by`. |
| Aggregates | `Repo.exists?(query)`, `Repo.aggregate(query, :count)`, `first/last` — ✅ prefer over fetching lists to count in Elixir. |

Composition convention: context modules export small `where_*`/`order_*` query builders returning `%Ecto.Query{}`; endpoints pipe them. ✅ Prefer this over hand-rolled string SQL — because the compiler checks field names/types per release.

## Bulk operations

```elixir
Repo.insert_all(User, rows, returning: [:id])            # rows: list of maps or an INSERT...SELECT query
Repo.update_all(from(u in User, where: u.id in ^ids), set: [active: false])
Repo.delete_all(from(s in Session, where: s.expires_at < ^now))
```

- ⚠️ **All three skip changesets**: no validations, no schema callbacks, and `insert_all` does **not** autogenerate timestamps — supply `inserted_at`/`updated_at` yourself (it does autogenerate PKs). Validate/normalize upstream before calling.
- `on_conflict` (Postgres native; myxql translates to `ON DUPLICATE KEY`, verify coverage):

```elixir
Repo.insert_all(User, rows,
  on_conflict: [set: [updated_at: ^now]],   # or :nothing, :raise, {:replace, [:field]}, or a full query
  conflict_target: [:email],
  returning: [:id]                          # Postgres only (verify others)
)
```

- Returns `{count, returned | nil}`.
- Batch large loads: `rows |> Stream.chunk_every(1_000) |> Enum.each(&Repo.insert_all(User, &1, timeout: 60_000))`.

## Transactions & `Ecto.Multi`

```elixir
Repo.transaction(fn ->
  case withdraw(account, amt) do
    {:ok, _} = ok -> ok
    {:error, reason} -> Repo.rollback(reason)      # fun returns {:error, reason}
  end
end, timeout: 30_000)
# a raised exception rolls back then re-raises
```

```elixir
Ecto.Multi.new()
|> Multi.insert(:user, user_changeset)
|> Multi.insert(:account, fn %{user: u} -> Account.changeset(%Account{}, %{owner_id: u.id}) end)
|> Multi.run(:audit, fn _repo, %{user: u} -> MyApp.Audit.log("created", u) end)   # must return {:ok, _} | {:error, _}
|> Multi.merge(fn %{user: u} -> other_steps(u) end)
|> Repo.transaction()
# {:ok, changes} | {:error, failed_step_name, failed_value, changes_so_far}
```

| Need | Tool |
|---|---|
| Atomic fun, simple | `Repo.transaction(fn -> … end)` |
| Named steps, values passed between, structured errors for APIs | ✅ `Ecto.Multi` — because the error tuple names the failing step and shows prior changes |
| `Isolation levels` | First statement in the tx: `Repo.query!("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE")` (verify whether your Ecto version exposes a first-class option) |
| `SELECT FOR UPDATE` | `from j in Job, where: j.state == ^"pending", limit: 1, lock: "FOR UPDATE SKIP LOCKED"` — row locks held to commit/rollback |
| Postgres advisory locks | Inside the tx: `Repo.query!("SELECT pg_advisory_xact_lock($1)", [lock_id])` — `*_xact` variants auto-release on commit/rollback. ⚠️ Use stable integer keys (e.g. ids from a `locks` table), not hashes that drift between releases |
| Burst of many small queries, no atomicity | `Repo.checkout(fn -> … end)` — pins one connection; ✅ saves repeated checkout overhead; ⚠️ not a transaction |

- ⚠️ Don't hold transactions across external I/O (HTTP calls, mail sends) — you hold a pool connection and row locks for the full round trip. Commit, then publish.

## `Repo.stream` (chunking through big result sets)

```elixir
Repo.transaction(fn ->
  from(p in Post, where: p.published)
  |> Repo.stream(max_rows: 500)
  |> Stream.chunk_every(500)
  |> Stream.each(&process_batch/1)
  |> Stream.run()
end, timeout: :infinity)
```

- ⚠️ Raises outside a transaction. Long-running streams hold a connection and an open snapshot (vacuum pressure on Postgres) — for huge tables prefer keyset batching (`where: p.id > ^last_id, order_by: p.id, limit: ^5_000`) per mini-transaction.

## Escape hatch: raw SQL

```elixir
result = Repo.query!("SELECT id, email FROM users WHERE tenant_id = $1", [tenant_id])
rows = Enum.map(result.rows, fn [id, email] -> %{id: id, email: email} end)
```

- Use for: `EXPLAIN (ANALYZE, BUFFERS)`, `pg_advisory_*`, admin/ops statements, anything the DSL can't express.
- ⚠️ Bypasses schemas, changesets, and adapter-level decoding niceties — you map `%Postgrex.Result{rows}` manually. ✅ Prefer the DSL whenever expressible — because it stays compile-checked and portable across adapters.

## Timeouts map

| Timeout | Applies to | Default (verify all) |
|---|---|---|
| `connect_timeout` | Establishing a DB connection | 5000ms |
| `queue_target` + `queue_interval` | Waiting for a pool connection | 50ms / 1s |
| `timeout` | A single query/transaction run | 15000ms |
| `ownership_timeout` | Sandbox/ownership checkout (tests) | 15000ms |

- ✅ Pass a larger `timeout:` per slow query (`timeout: 60_000`) rather than raising the global — because a generous global hides pool exhaustion and runaway queries.

## Migrations

| Command | Effect |
|---|---|
| `mix ecto.gen.migration add_index_on_posts` | Creates timestamped module in `priv/repo/migrations` |
| `mix ecto.migrate` / `--step N` / `--to VSN` | Run pending migrations |
| `mix ecto.rollback` / `--step N` | Reverse via `down` |
| `mix ecto.migrations` | Status list (up/down) |
| `mix ecto.create` / `ecto.drop` | Database lifecycle (config from repo config) |
| `mix ecto.dump` / `ecto.load` | Dump/load schema to `priv/repo/structure.sql` |
| `mix ecto.setup` / `ecto.reset` | Phoenix app aliases (create + migrate + seed) — verify in `mix.exs` |

Migration style: `def change` for reversible DSL ops; explicit `def up`/`def down` when `execute` or irreversible ops are involved (with `execute "up-sql", "down-sql"` pairs).

### Data migrations — batch them ⚠️

Backfills inside migrations run while one node holds the migration lock and (by default) a transaction:

- ✅ Batch by keyset (`where: id > ^last, limit: 5_000`) with `Repo.insert_all`/`update_all` per batch, a small `Process.sleep` throttle, and progress logs.
- ✅ Make the migration idempotent (re-runnable) and cheap to detect completion.
- ✅ For very large backfills: ship the column (nullable) in the migration and run the backfill as an Oban job / deploy script; migration only ensures schema.
- ⚠️ A whole-table `update` in one migration on a 50M-row table = one giant transaction, replication lag, lock storms.

### Concurrent index creation (Postgres)

```elixir
@disable_ddl_transaction true
@disable_migration_lock true

def up do
  execute "CREATE INDEX CONCURRENTLY posts_author_id_idx ON posts (author_id)"
end

def down do
  execute "DROP INDEX CONCURRENTLY IF EXISTS posts_author_id_idx"
end
```

- ⚠️ `CONCURRENTLY` cannot run in a transaction hence the disables; a failed build leaves an **INVALID** index — `DROP INDEX` and retry (check `\d` output / `pg_index.indisvalid`).

### ALTER lock guidance (Postgres)

| Operation | Lock | Guidance |
|---|---|---|
| `ADD COLUMN` (constant default) | ACCESS EXCLUSIVE, brief | Fine; ⚠️ volatile default functions rewrite the table |
| `ADD COLUMN … NOT NULL` | Scan (skippable on modern PG with a valid `CHECK` constraint) | Add `CHECK (col IS NOT NULL) NOT VALID` → `VALIDATE CONSTRAINT` → `SET NOT NULL` |
| Change column type | ACCESS EXCLUSIVE + rewrite | Expand/contract with a new column |
| `ADD FOREIGN KEY` | Validation scan while holding restrictive locks | `NOT VALID` then `VALIDATE CONSTRAINT` |
| `ADD UNIQUE CONSTRAINT` | Full scan + exclusive window | `CREATE UNIQUE INDEX CONCURRENTLY` then `ADD CONSTRAINT … UNIQUE USING INDEX` (brief lock; verify) |
| `CREATE INDEX` | Blocks writes | `CREATE INDEX CONCURRENTLY` |
| `DROP COLUMN`, `RENAME` | Brief ACCESS EXCLUSIVE | ⚠️ Rename breaks the still-running previous release — expand/contract instead |

### Zero-downtime expand/contract

1. **Expand**: deploy migration adding new nullable column/table; deploy code writing **both** old and new.
2. **Migrate**: batched backfill (above); verify parity.
3. **Contract**: deploy code reading only new; deploy migration removing old.
- ⚠️ Every migration must be safe against the *previous* release still serving traffic — the DB has no knowledge of your deploy order.

### Migration locking

ecto_sql takes a Postgres advisory lock by default (`migration_lock: :pg_advisory_lock`, verify) so only one node migrates at a time. ⚠️ If a migrator dies mid-run while holding the lock, verify the lock was released (advisory locks die with the connection; if stale, investigate holder sessions in `pg_locks`) before forcing another run.

`mix ecto.dump` produces `structure.sql` — a snapshot for diffing. ✅ Prefer versioned migrations as the source of truth — structure.sql drifts.

Production **releases** have no Mix: ship a release task that runs the migrator, e.g. `Ecto.Migrator.with_repo(Repo, fn _ -> Ecto.Migrator.run(Repo, :up, all: true) end)` behind `MyApp.Release.migrate/0` (verify the exact helper against your Ecto/Phoenix versions). Run it as a pre-start job in k8s/helm — never from app boot on every node (the advisory lock serializes them, but boot-latency races are still ugly).

## Multi-tenancy strategies

| Strategy | Mechanism | Pros | ⚠️ Cons |
|---|---|---|---|
| `tenant_id` column | Column on every tenant table; queries scoped in context functions | One pool, simple ops, cross-tenant analytics easy | One missed `where` = leak; enforce scope centrally; Postgres RLS as hard backstop (`SET LOCAL app.tenant_id = ^id` per tx + policies) |
| Schema prefix | Per-tenant PG schema; `Repo.all(query, prefix: "tenant_acme")`, migrations with `prefix:` option | Strong isolation per tenant | Migrations ×N (or a tenant-migration runner); catalog bloat at thousands of tenants; every call must carry `prefix:` ⚠️ |
| Dynamic repos | One Repo process per tenant DB, started on demand; `MyApp.Repo.put_dynamic_repo(name)` / `Repo.with_dynamic_repo(name, fun)` (Ecto ≥ 3.5, verify) | Full isolation incl. separate databases/servers | Connection count × tenants; tenant repo lifecycle management (start/stop/supervise) is on you |
| Read replicas | Second Repo module, same schemas, pointing at replica | Read scaling | ⚠️ Replication lag — read-your-writes breaks; route per-context, never mix a write + immediate same-tx read across repos |

- ✅ Default to `tenant_id` + RLS — because it survives the "one forgotten where" class of bug; prefixes/dynamic repos are for hard isolation or large tenants.

RLS backstop sketch (Postgres):

```sql
CREATE POLICY tenant_isolation ON posts
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

```elixir
Repo.transaction(fn ->
  Repo.query!("SELECT set_config('app.tenant_id', $1, true)", [tenant_id])  # true = tx-local
  # ... all queries in this tx are now hard-scoped
end)
```

## Testing (sandbox — mechanics)

```elixir
# test/test_helper.exs
Ecto.Adapters.SQL.Sandbox.mode(MyApp.Repo, :manual)

# test/support/data_case.ex (Phoenix generates this)
setup tags do
  pid = Ecto.Adapters.SQL.Sandbox.start_owner!(MyApp.Repo, shared: not tags[:async])
  on_exit(fn -> Ecto.Adapters.SQL.Sandbox.stop_owner(pid) end)
  :ok
end
```

- Each test's writes roll back automatically → `async: true` is safe for DB tests.
- ⚠️ `ownership_timeout` errors ("connection not owned / ownership … timeout"): a process (Task, GenServer, worker) outside the test process used the connection — fix with `Ecto.Adapters.SQL.Sandbox.allow(Repo, self(), pid)` or `shared: true` mode. Full ExUnit workflow lives in this skill's Testing reference.

## Performance

- **EXPLAIN**: `MyApp.Repo.explain(query)` returns/prints the plan (Ecto ≥ 3.9, verify), or `Repo.query!("EXPLAIN (ANALYZE, BUFFERS) " <> sql)`.
- **Pool math**: total connections = `pool_size × app instances + Oban queues + migrations + consoles` must fit under DB `max_connections` minus reserved. ✅ Budget from the DB side outward.
- **Prepared statement cache**: DBConnection caches prepared queries per connection keyed by query shape; thousands of distinct shapes (dynamic `IN` lists of varying length) churn it — normalize query shapes.
- **Read caching**: context-layer ETS/ConCache with write-through invalidation in the same context function that commits the write; ⚠️ ETS is per-node — broadcast invalidation (PubSub) or accept staleness across nodes.
- ✅ Prefer fixing indexes/queries over caching — because a cache adds an invalidation correctness problem.

## Oban (brief)

Postgres-backed job queue — jobs live in the `oban_jobs` table.

```elixir
# migration
Oban.Migrations.up(version: 12)

# config
config :my_app, Oban,
  queues: [default: 10, mailers: 20],        # queue: concurrency
  plugins: [
    {Oban.Plugins.Cron, crontab: [{"0 * * * *", MyApp.Jobs.HourlyRollup}]},
    Oban.Plugins.Pruner
  ]

defmodule MyApp.Jobs.Welcome do
  use Oban.Worker, queue: :mailers, max_attempts: 5, unique: [period: 300]
  @impl Oban.Worker
  def perform(%Oban.Job{args: %{"user_id" => id}}), do: ...
end
```

- `Oban.insert/2` (or `Oban.insert/3` inside a `Multi`) enqueues; insert participates in the sandbox/transaction like any `insert_all`.
- Tests: `Oban.Testing.perform_job(MyApp.Jobs.Welcome, %{"user_id" => 1})` validates args and runs `perform`; verify plugin names available in your Oban version (`Oban.Plugins.Lifeline` etc., verify).
- ✅ Prefer Oban over hand-rolled `SKIP LOCKED` queues, `Process.send_after` schedulers, or cron-in-app — because retries, uniqueness, isolation, and observability come built in.

## ETS / DETS / Mnesia decision

| Store | Persistence | Hard limits | Use when |
|---|---|---|---|
| ETS | **None — RAM only, lost on stop/crash** | Memory-bounded | Caches, counters, lookup tables, rate limiters — *not* persistence |
| DETS | File | ⚠️ 2GB file limit, slow | Tiny single-node local datasets; rare |
| Mnesia | RAM + disk copies, transactions, distribution | disc_copies tables must (effectively) fit in RAM; cluster/ops tooling thin | Rare: small cluster of stateful nodes with no acceptable DB dependency |

- ✅ Prefer Postgres/Ecto for anything durable — because backups, migrations, query tooling, and ops knowledge all exist there.
- ⚠️ Mnesia is "usually-not": it hands you distributed-database operations without the operational ecosystem. Reach for ETS first (volatile is fine for most uses), and only escalate with a stated durability requirement.

## File storage & S3

- Keep binaries out of the DB; store metadata in Ecto (`key`, `content_type`, `byte_size`, `checksum`) and the blob in object storage or a filesystem the app controls.
- Dev/local: `File.cp!/2`, tmp dirs — never as a production strategy.
- S3 via `ex_aws` + `ex_aws_s3`:

```elixir
ExAws.S3.put_object("my-bucket", "uploads/abc.bin", binary, content_type: "application/octet-stream")
|> ExAws.request()

{:ok, %{body: binary}} = ExAws.S3.get_object("my-bucket", "uploads/abc.bin") |> ExAws.request()
# presigned upload/download URLs: see ExAws.S3.presigned_url/5
```

## Top pitfalls (quick list)

1. `:utc_datetime` truncates sub-second data silently — default to `_usec`.
2. Floats for money — banned; `:decimal` + `Decimal` functions only.
3. `unique_constraint` without a DB index does nothing; validators alone race.
4. `insert_all` skips changesets and does not set timestamps.
5. `on_replace: :delete` deletes rows on list-sync; default `:raise` is a feature.
6. `Repo.preload` queries bypass tenant scoping done in context functions.
7. Fragment interpolation is raw SQL — pin all data with `^`.
8. Transactions held across HTTP calls exhaust the pool.
9. Non-concurrent `CREATE INDEX` blocks writes; failed `CONCURRENTLY` leaves INVALID indexes.
10. ETS is volatile — it is a cache, not storage.
