# Elixir Code Review Checklist

> Fillable review checklist for Elixir/OTP changes: correctness, OTP, concurrency, data, error handling, testing, performance, security, style, dependencies — with severity definitions and a findings-summary template.

> Read when: reviewing a PR or diff touching Elixir code, self-reviewing before merge, or triaging a suspicious module someone flagged. Run top to bottom; skip groups the change cannot touch.

House: Elixir 1.20.x · OTP 29 · Phoenix 1.8.x / LiveView 1.2.x · Ecto current.

## How to use

1. Resolve the house-style chain first (see footer) so style findings reference one recorded source.
2. Walk the groups in order; skip groups the diff cannot touch (e.g., no DB change → skip Data).
3. Log every failure as a finding using the severity scale below, then fill the findings-summary table.
4. ⚠️-marked items are hard stoppers — flag them even in drive-by one-line PRs.

| Severity | Meaning | Merge rule |
| :--- | :--- | :--- |
| S1 | Bug, security hole, data risk, prod crash path | Blocks merge |
| S2 | Design smell that will bite (unbounded mailbox, N+1 on hot path) | Blocks or requires follow-up issue with owner |
| S3 | Style/clarity/naming against recorded house style | Non-blocking |

## Correctness

- [ ] Pattern matches exhaustive — no catch-all clause silently swallowing unexpected shapes
- [ ] Every `{:ok, _}` / `{:error, _}` returned by called code is matched; no `_` discards on results
- [ ] Edge inputs exercised by the code or its tests: `nil`, `[]`, `0`, negative, empty string, unicode, oversized input
- [ ] Multi-clause functions ordered most-specific-first; guards actually constrain what they claim to
- [ ] No accidental variable rebinding across a pipeline that the next step assumes unchanged
- [ ] Module attribute values are compile-time constants — nothing runtime-dependent smuggled in
- [ ] Numeric comparisons never rely on float equality; money/precision math on `Decimal`
- [ ] Date/time logic handles calendar edges (month-end, DST, leap day) via `Date`/`DateTime` stdlib functions, not hand-rolled arithmetic
- [ ] String handling explicit about byte vs grapheme boundaries (`byte_size` vs `String.length`) wherever sizes/limits matter

## OTP

- [ ] Every process started via child spec under a supervisor — no bare `start_link` at call sites
- [ ] Restart type deliberate (`:permanent` / `:transient` / `:temporary`); restart intensity sane (not a crash amplifier)
- [ ] Supervisor strategy matches the failure model (`one_for_one` vs `rest_for_one`/`one_for_all` — the dependency order is documented)
- [ ] Every `GenServer.call` has an explicit timeout; no default-timeout calls to processes that can stall
- [ ] Mailbox bounded or provably drained — no `handle_info` storm, no selective receive on a hot queue
- [ ] No god process: no single named server serializing hot-path work (worked-example-genserver-bottleneck pattern)
- [ ] Process names not assumed global where the code may run multi-instance or in tests — Registry/`:via` addressing where lookup is dynamic
- [ ] Post-init work in `handle_continue`, not a self-sent boot message; `terminate/2` cleanup only where it can actually run
- [ ] `Registry`/`PartitionSupervisor` partition counts match where both are used

## Concurrency

- [ ] ETS tables declare `read_concurrency`/`write_concurrency` to match access; no read-then-write race window (use `update_counter`/`insert_new` or owner serialization)
- [ ] ETS heir / lifecycle decided — the table dies with or outlives its owner on purpose
- [ ] No cross-process message-order assumptions (two sends from A arrive at B in order; A→B then C→B does not)
- [ ] Timeout/receive loops pair every timeout with `make_ref` — no stale-timeout aliasing on a reused message shape
- [ ] Registry `:unique` collisions handled — duplicate-start paths match `{:error, {:already_started, pid}}` deliberately
- [ ] Shared state via ETS / `:persistent_term` / Registry — not process dictionary, not mutable module attributes
- [ ] `Task.async` results always awaited or supervised; no orphaned tasks outliving their request
- [ ] `Task`/`GenServer` shutdown timeouts compatible with the supervisor's (`:brutal_kill` vs graceful)

## Data

- [ ] No N+1: associations preloaded or queries batched/joined where loops iterate results
- [ ] New hot-path queries hit indexes; EXPLAIN reviewed, not assumed
- [ ] Invariants enforced by DB constraints (unique, FK, check) — validations alone never suffice
- [ ] Migrations lock-aware: `create_index(concurrent: true)` on large tables; `@disable_ddl_transaction` only with its lock trade-offs understood
- [ ] Migration backward-compatible with previous app version (expand → contract, never contract now)
- [ ] Money as `Decimal` (never float); tz-aware datetimes (`utc_datetime_usec`) or an explicitly recorded naive-datetime decision
- [ ] `Repo.transaction` scopes are small; no HTTP calls or long work inside a transaction
- [ ] Multi-step writes use `Ecto.Multi` — not nested manual `Repo.transaction` calls with ad-hoc rollback logic
- [ ] `on_conflict`/upsert semantics reviewed for races (what two concurrent upserts produce is specified, not accidental)
- [ ] Bang functions (`insert!`, `update!`) only where failure is genuinely unrecoverable; tagged tuples at the boundary

## Error handling

- [ ] Tagged-tuple contracts at boundaries (`{:ok, value}` / `{:error, reason}`); exceptions for programmer/bug paths only
- [ ] `rescue`/`catch` scope minimal — no blanket rescue that converts crashes into `nil`
- [ ] Let-it-crash decision explicit: supervisor restart is the recovery for unexpected states; explicit error path for expected ones
- [ ] `Logger` level matches semantics (`error` for operator action needed; `warning` for degraded; never log-and-continue on data loss)
- [ ] `Logger.metadata(request_id, tenant_id, ...)` set at entry points so errors are traceable
- [ ] Raise reasons carry inspectable context (structured terms, not strings that erase structure)

## Testing

- [ ] Behavior covered at public boundaries; new clauses/branches have matching tests
- [ ] `async: true` only where actually safe (no shared ETS, no global named processes, per-test sandbox data)
- [ ] No `Process.sleep` flake-bombs — synchronize via messages, `test_pid` probes, or assert-receive
- [ ] Factories build the minimal valid aggregate; tests pin only the fields they assert on
- [ ] External calls stubbed at the client boundary (Mox/behaviours), not with `Req`-level monkey-patching
- [ ] Slow/integration tests separated (`@tag :integration`) so the default suite stays fast
- [ ] Telemetry/log-event contracts asserted (attach a test handler) where events are the public behavior
- [ ] `assert_receive` patterns bind to specific pids/refs — no wildcard matches that any stray message satisfies
- [ ] Property-test candidates flagged: parsers, serializers, money math, round-trip codecs
- [ ] Failure-path tests exist (timeouts, `{:error, _}` branches), not just the happy path

## Performance

- [ ] Output built as iolists/binaries — no O(n²) string concatenation in loops
- [ ] `Stream` for large lazy pipelines; materialized exactly once (and `Enum.into`/`run` actually drives it)
- [ ] Timers cancelled / stale `send_after` messages cleaned when state changes invalidate them
- [ ] Hot-path repeated lookups served from ETS / `:persistent_term` instead of GenServer `call` round-trips
- [ ] Large binaries retained as sub-binaries deliberately; `:binary.copy` only where full-binary retention is required
- [ ] No per-request atom/table/process creation that outlives the request
- [ ] Hot-path performance claims backed by benchee/telemetry numbers, not intuition
- [ ] LiveView large collections rendered via streams (`stream/3`), not assigns of unbounded lists

## Security

- [ ] ⚠️ `:binary_to_term` never on untrusted input (executes terms; `[:safe]` at best, or a non-exec format like JSON)
- [ ] ⚠️ No atoms created from user input (`String.to_atom` banned; `String.to_existing_atom` with a rescue path)
- [ ] ⚠️ No secrets in committed config — `config.exs` clean, everything secret in `runtime.exs` + env/secret store
- [ ] `fragment()` interpolation parameterized (`^` bindings); no string-built SQL/where clauses
- [ ] Untrusted payloads size-limited at the boundary (body limit, list-length caps) before deep processing
- [ ] File/socket paths and commands never assembled from unvalidated input
- [ ] Browser endpoints ship `put_secure_browser_headers`/CSP defaults; API endpoints skip cookie auth unless intended
- [ ] Sessions/tokens: signed, expiry enforced, rotation on privilege change; no hand-rolled crypto

## Style

- [ ] House style chain resolved — the reviewer knows which style source governs this repo (see footer) and the diff follows it
- [ ] `mix format --check-formatted` clean
- [ ] Credo: no majors; strict-mode extras triaged as deliberate or silenced with justification
- [ ] `@doc` + `@spec` on public API; `@impl true` on every behaviour callback; `@moduledoc` on new modules
- [ ] `@doc` examples on public modules where usage is non-obvious
- [ ] Names match the surrounding codebase's domain vocabulary (same concept, same word)
- [ ] No commented-out code or dead clauses left behind; git history preserves it

## Web layer (Phoenix / LiveView)

- [ ] Params validated/whitelisted at the boundary (`snake_case`-safe permit lists); mass-assignment impossible
- [ ] CSRF token flow intact for browser forms; API auth scheme consistent with the rest of the app
- [ ] LiveView state mutations only via `assign` — no direct `pid` sends bypassing the component contract
- [ ] `handle_params`/`handle_event` paths validated; URL-driven state cannot be crafted into unauthorized reads
- [ ] LiveView sockets: `live_socket_id` tied to session so logout terminates sockets; no cross-tenant topic subscriptions
- [ ] Uploads/consumers limited (size, count, accepted types) server-side, not just in client markup
- [ ] Telemetry emitted for new operations (`[:app, :context, :action]` shape) matching existing naming

## Dependencies

- [ ] `mix.lock` diff reviewed line by line in the PR (new deps: license, maintenance, transitive weight)
- [ ] Version-gated code properly guarded (`function_exported?`/`Code.ensure_loaded?` at runtime, `Version.match?` for conditionals) — not compile-time guesses that break on lock bumps
- [ ] No new deprecation warnings; `MIX_ENV=prod mix compile --warnings-as-errors` passes
- [ ] Dep upgrades compile-time-clean; breaking-change notes for upgraded deps actually read

## Quick verdict pairs

Pattern-match exhaustiveness:

```elixir
# ❌ catch-all erases the contract
def handle_info(msg, state), do: {:noreply, state}

# ✅ unknown messages crash the process — the supervisor decides
def handle_info(msg, state), do: raise("unexpected message: #{inspect(msg)}")
```

Waiting for a condition in tests:

```elixir
# ❌ timing-based, flakes under CI load
Process.sleep(500)
assert Repo.get!(User, id).confirmed

# ✅ synchronization, not hope
assert_receive {:user_confirmed, ^id}, 1_000
```

Decoding external data:

```elixir
# ❌ remote code execution on hostile input
term = :erlang.binary_to_term(untrusted)

# ✅ a format that cannot execute anything
{:ok, term} = JSON.decode(untrusted)
```

---

**House style:** resolve the style chain once per task at bootstrap per the house-style-protocol reference — identify the governing source (repo convention file → skill reference → formatter defaults), record it, then review against that recorded source without re-litigating per file.

**Findings summary** (copy into review output):

| Severity | File:Line | Issue | Fix |
| :--- | :--- | :--- | :--- |
|  |  |  |  |
