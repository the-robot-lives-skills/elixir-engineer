# Testing

> ExUnit practice for Elixir: case structure and async rules, mocking via behaviours+Mox, process testing (GenServers/supervisors), Ecto sandbox, property tests, integration/E2E tags, determinism, coverage, flaky protocol, and a CI recipe.
> Read when: writing or reviewing `*_test.exs` files, wiring test support (DataCase/mocks/factories), debugging `async: true` or sandbox ownership errors, fixing flaky tests, or setting up CI for a Mix project.

## Mental model

ExUnit runs each test in its **own process**, and modules marked `async: true` run **in parallel**. Everything in this file follows from those two facts: shared mutable state (Application env, ETS, filesystem, named processes, sandbox connections) is the only way to break, so every pattern below is about isolating, injecting, or owning that state per test.

## ExUnit core

```elixir
defmodule MyApp.PricingTest do
  use ExUnit.Case, async: true

  describe "total/2" do
    test "sums line items", %{cart: cart} do ... end
    @tag :integration
    test "calls gateway", do: ...
  end

  setup %{test: test} do
    {:ok, pid} = start_supervised!({MyApp.Server, name: test})
    {:ok, server: pid}
  end

  test "pushes", %{server: pid} do
    send(pid, :push)
    assert_receive {:pushed, _}, 1_000
  end

  on_exit(fn -> File.rm_rf!("tmp/scratch") end)   # runs in a separate process, even on failure
end
```

| Construct | Rules |
|---|---|
| `use ExUnit.Case, async: true` | Only when nothing global is touched: no Application-env mutation, no fixed process names, no shared files, no global-mode mocks. DB tests qualify (sandbox). ✅ Default to `async: true` — because compile+run time dominates large suites. |
| `setup` vs `setup_all` | ⚠️ `setup_all` runs **once per module in its own separate process** — its returned context is copied to tests; PIDs it spawns are useless (dead/mismatched ownership), sandbox connections don't apply. Keep `setup_all` for pure constants; everything with processes or DB goes in `setup`. |
| `on_exit/2` | Cleanup runs after the test (separate process) even on failure; register with a name to override. |
| `describe`/`test` naming | Group by function; test names read as sentences. Context-style: `test "returns [] when cart empty"`. |
| Tags | `@tag :integration`, `@tag timeout: 60_000` (per-test ms), `@tag :capture_log`, `@tag :skip`; module-wide via `@moduletag`. |
| Filtering | `test_helper.exs`: `ExUnit.configure(exclude: [integration: true])`; run: `mix test --include integration`, `mix test --only smoke`. |
| `start_supervised!/1` | ✅ Prefer over bare `start_link` in tests — because it supervises under the test process, tears down after each test, and raises on bad return. |
| `assert_receive`/`refute_receive` | Message-based asserts with explicit timeout (default 100ms — always pass a generous explicit one for async work); `assert_received` for already-in-mailbox. |
| `capture_log/1`, `capture_io/2` | Silence/assert output; keep `:capture_log` tag on suites with noisy GenServers. |

Case templates (`ExUnit.CaseTemplate`) with `using do quote do … end` + built-in `setup` are how Phoenix's `ConnCase`/`DataCase` work — mirror that for your own app-wide helpers.

### Assertion quick reference

| Assertion | Use |
|---|---|
| `assert expr`, `refute expr` | Truthiness — pass a real expression, the failure message diff is generated from it |
| `assert match?(%User{id: 1}, value)` / `assert match?({:ok, %{id: _}}, value)` | Pattern-shaped asserts on structs/tuples |
| `assert_raise ArgumentError, ~r/msg/, fn -> boom() end` | Exceptions (the only way to test raises) |
| `assert_in_delta 1.0, result, 0.001` | Floats — ✅ never `==` on floats |
| `assert result == expected` | ✅ Prefer equality on small full values — because diffs show everything, unlike field-by-field asserts |
| `flunk("reason")` | Unreachable branches, exhaustive case guards in tests |

## Mocking philosophy

- **Prefer behaviours + Mox** — because dependencies become explicit (config-injected), expectations are private per-test, and `verify_on_exit!` fails tests that never called the mock.
- ❌ **Never mock the module under test** — mock at the boundary (HTTP clients, clock, payment gateway), or you're testing the mock.

```elixir
# 1. Behaviour + two impls
defmodule MyApp.Clock do
  @callback utc_now() :: DateTime.t()
  def utc_now, do: impl().utc_now()
  defp impl, do: Application.get_env(:my_app, :clock, MyApp.Clock.Real)
end

# 2. test_helper.exs
Mox.defmock(MyApp.ClockMock, for: MyApp.Clock)

# 3. config/test.exs
config :my_app, :clock, MyApp.ClockMock

# 4. the test
use Mox
setup :verify_on_exit!

test "expires stale carts" do
  expect(MyApp.ClockMock, :utc_now, fn -> ~U[2026-01-01 00:00:00Z] end)
  MyApp.Carts.expire_stale()
end
```

| Library | Mechanism | Use when |
|---|---|---|
| **Mox** (preferred) | Behaviour-based; ownership-checked; expectations private to the test | Anything you can define a behaviour for. For spawned processes: `Mox.allow(Mock, self(), task_pid)` or it fails on ownership |
| **Mimic** | Copies the target module; `Mimic.copy(SomeMod)` + `expect/patch` | Mocking modules you don't own / can't behaviour-ize (Erlang, third-party without callbacks) |
| **Patch** | DSL mocking with `use Patch` + `patch/3`, automatic restore | Module-function mocking with more ergonomic per-test scopes; also exposes process/fn hooks |
| **meck** | Erlang-era, global module redefinition | Legacy — don't introduce it; ⚠️ global by default, leaks across async tests |

- ✅ Prefer a hand-written **fake** (in-memory implementation of the behaviour) over `expect` chains for stateful deps (repos, queues) — because expectations encode call-order trivia that fakes absorb.
- Mox across spawned processes (Tasks, GenServers using the mock):

```elixir
task = Task.async(fn -> MyApp.Sync.pull() end)
Mox.allow(MyApp.GatewayMock, self(), task.pid)
Task.await(task)
```

- ⚠️ `Application.put_env` in tests is global mutable state — if you must, serialize those modules (`async: false`) or route config through the function-`impl()` pattern above.

## Testing GenServers

```elixir
test "handles info", %{server: pid} do
  send(pid, {:tick, 1})
  assert_receive {:handled, 1}, 1_000
end
```

| Rule | Why |
|---|---|
| ✅ Assert through the public interface: `GenServer.call`, `send` + `assert_receive` | Tests behavior, not internals |
| `:sys.get_state(pid)` | Legitimate in tests (debug APIs); ⚠️ use sparingly — it bypasses the API so refactors break tests silently. Prefer observing side effects |
| Restart testing | `Process.flag(:trap_exit, true)`; kill the child; assert the **supervisor** restarts it (new pid via registered name) |
| Timing | Never `Process.sleep/1` — ✅ `assert_receive` with explicit timeout — because sleeps are both flaky and slow |

```elixir
test "restarts under its supervisor" do
  start_supervised!({MyApp.Supervisor, []})
  old = GenServer.whereis(MyApp.Server)
  Process.exit(old, :kill)
  new = wait_until(fn -> GenServer.whereis(MyApp.Server) end, &(&1 and &1 != old))
  assert new != old
end
```

## Testing supervisors / DynamicSupervisor

```elixir
# Fixed supervisor
start_supervised!(MyApp.Supervisor)

# DynamicSupervisor with overrides, then start children against it
sup = start_supervised!({DynamicSupervisor, strategy: :one_for_one})
{:ok, child} = DynamicSupervisor.start_child(sup, {MyApp.Worker, id: 1})

# child_spec overrides without a custom module
spec = Supervisor.child_spec({MyApp.Worker, id: 2}, restart: :temporary)
start_supervised!(spec)
```

- Assert restart strategy by killing a child (`Process.exit(pid, :kill)`) and observing sibling restarts via registered names or `Process.monitor` + `assert_receive {:DOWN, …}`.
- ⚠️ Use unique/named-at-setup process identities (`name: %{test: test}`-derived) — a fixed `:global` or literal name collides across parallel async tests.

## Ecto testing

Sandbox checkout lives in `DataCase` (Phoenix generates it; replicate if bare Mix):

```elixir
defmodule MyApp.DataCase do
  use ExUnit.CaseTemplate

  using do
    quote do
      alias MyApp.Repo
      import Ecto
      import Ecto.Changeset
      import Ecto.Query
    end
  end

  setup tags do
    pid = Ecto.Adapters.SQL.Sandbox.start_owner!(MyApp.Repo, shared: not tags[:async])
    on_exit(fn -> Ecto.Adapters.SQL.Sandbox.stop_owner(pid) end)
    :ok
  end
end
```

- `test_helper.exs`: `Ecto.Adapters.SQL.Sandbox.mode(MyApp.Repo, :manual)`; each test's writes roll back at `stop_owner` → **`async: true` is safe for DB tests**.
- ⚠️ **Transactional-test limits**: the sandbox holds one connection per test wrapped in a transaction — a second connection to the same Repo **deadlocks** (nested `Repo.transaction` on the same conn is fine; a second checkout is not). Tasks/workers must be allowed in: `Ecto.Adapters.SQL.Sandbox.allow(Repo, self(), task_pid)`, or run the test in `shared: true` mode (`Sandbox.mode(Repo, {:shared, self()})`) for non-async suites.
- Testing unique constraints — seed a conflicting row, then assert the constraint translation:

```elixir
test "duplicate email is a friendly error" do
  insert(:user, email: "a@b.c")
  assert {:error, %Ecto.Changeset{errors: [email: {"has already been taken", _}]}} =
           %User{} |> User.changeset(%{email: "a@b.c"}) |> Repo.insert()
end
```

⚠️ This only passes if the changeset declares `unique_constraint(:email)` **and** the DB has the index — the test is what catches both halves.

### Testing Phoenix controllers (ConnCase)

```elixir
setup do
  {:ok, conn: Phoenix.ConnTest.build_conn()}
end

test "creates a post", %{conn: conn} do
  conn = post(conn, ~p"/api/posts", %{title: "hi"})
  assert %{"id" => id} = json_response(conn, 201)
  assert Repo.get_by(Post, id: id)
end
```

| Helper | For |
|---|---|
| `get/2`, `post/3`, `put/3`, `delete/2`, `dispatch/5` | Drive the plug pipeline through `ConnCase` — no network, no server |
| `json_response(conn, status)` / `html_response(conn, status)` | Assert status + parse body |
| `redirected_to(conn)` | Location header of redirects |
| `Phoenix.ConnTest.init_test_session(conn, %{...})` | Pre-seed session for auth flows |

- ✅ Prefer conn-level tests over spinning the real HTTP server for controller coverage — because they're fast, sandbox-compatible, and `async: true`.

### Testing LiveViews (Phoenix.LiveViewTest)

```elixir
{:ok, view, html} = live(conn, ~p"/posts/1")
assert html =~ "My Post"
assert has_element?(view, "#comment-form")

view |> element("a", "Delete") |> render_click()
assert_patch(view, ~p"/posts")
{:ok, _view, html} = follow_redirect(result, conn)
```

- `render_click/render_submit/render_change` drive events; `form(view, "#f", %{...}) |> render_submit()` fills forms; `assert_patch/assert_redirect` assert navigation.
- ✅ Prefer LiveViewTest over browser E2E for LiveView behavior — because it runs the real server-side LiveView process without a browser, fully async/sandbox-compatible.

## Property-based testing (StreamData)

```elixir
use ExUnitProperties

property "encode/decode is a round trip" do
  check all user <- user_gen(), max_runs: 100 do
    assert user |> MyApp.encode() |> MyApp.decode() == user
  end
end

defp user_gen do
  gen all name <- StreamData.string(:printable, min_length: 1),
          age <- StreamData.integer(0..150) do
    %{name: name, age: age}
  end
end
```

| Concept | Notes |
|---|---|
| `check all` / `property` | `property` is a `test` that generates cases; `max_runs` defaults ~100 |
| Shrinking | Failures shrink to a minimal counterexample and print a **seed** — reproduce exactly with `mix test --seed <seed>` |
| Generators | `integer/1`, `string/2`, `member_of/1`, `one_of/2`, `fixed_map/1`, `map_of/2`, `list_of/1`, `bind/2`, `filter/2`, `scale/2` |
| ✅ High-value targets | Parsers/serializers (round-trip), changeset invariants (valid input ⇒ accepted, invalid ⇒ rejected with error), idempotent functions (`f(f(x)) == f(x)`), SQL builders |
| ⚠️ Costs | Slower than examples; keep `max_runs` modest in CI, crank locally |

## Integration / E2E

```elixir
# tag the tier
@moduletag :integration

# test_helper.exs
ExUnit.configure(exclude: [:integration])

# run explicitly
mix test --include integration
```

API-level integration (no browser): start the endpoint in test config (`server: true`) and hit it over HTTP — ✅ prefer **Req** for client tests:

```elixir
test "health endpoint", %{..} do
  assert {:ok, %Req.Response{status: 200}} = Req.get("http://localhost:4002/health")
end
```

Browser E2E: **(as of 2026-09) verify current tooling** — Wallaby (WebDriver/ChromeDriver) vs community Playwright wrappers; the landscape shifts. Default ordering: LiveView tests via `Phoenix.LiveViewTest` (`element/3`, `submit_form/3`, `render_click/1`) cover most interaction **without** a browser; reserve real-browser E2E for the few critical money-path flows.

- Tag tiers: `:unit` (default, sandboxed, mocked edges) / `:integration` (real DB+HTTP, still local) / `:e2e` (browser, rare). CI runs unit+integration; e2e nightly or pre-release.

## Time / random injection

- **Clock behaviour** (see Mocking section): real impl `DateTime.utc_now/0`; tests inject fixed `DateTime`. ✅ Prefer passing `now` as an argument through context functions when practical — because it removes the mock entirely.
- **Random**: inject the generator: `defp token(fun \\ fn -> :rand.bytes(16) end)`. For tests needing reproducible `:rand`, seed explicitly (`:rand.seed(:exsss, 1)`) in `setup` — ⚠️ `:rand` state is per-process, so seeding in `setup_all` doesn't cover test processes.
- ⚠️ Any test whose assertion depends on `DateTime.utc_now()` or unseeded randomness is a flaky test waiting for a midnight/timezone boundary to fire.

## Coverage

| Tool | Use |
|---|---|
| `mix test --cover` | Built-in Erlang `cover`; fine locally, slow, no HTML/report ecosystem |
| `excoveralls` | ✅ For CI — `mix coveralls.github`/`.json`/`.html`; per-file totals + diffs |

Pragmatic thresholds: aim ~70–80% line coverage with **critical paths at ~100%** (money, auth, data migrations); don't chase a repo-wide 100% — because it manufactures assertion-free tests. Coverage is a map of blind spots, not a score.

- ✅ Use coverage per-module in review (`mix coveralls.html` and open the touched files) rather than as a CI gate — because the gate incentivizes noise.
- ⚠️ `--cover` uses the Erlang `cover` backend and slows suites noticeably; keep it out of the default dev loop.

## Flaky-test protocol

1. **Reproduce**: rerun with the printed seed: `mix test --seed 987654 test/path_test.exs:42`; run the module repeatedly in a loop to surface races.
2. **Diagnose class**: timing (`Process.sleep`, missing timeout) → replace with `assert_receive`; order (shared state, `setup_all` leftovers) → isolate per test; concurrency (name collisions, global mocks) → unique names, Mox ownership.
3. **Quarantine**: `@tag :flaky` + `ExUnit.configure(exclude: [:flaky])` in CI only if you cannot fix immediately — a tagged test with a ticket beats a deleted one.
4. ⚠️ **Never `Process.sleep/1`** in a test — it encodes a guess; use `assert_receive …, timeout` or a poll helper.
5. Run CI with realistic parallelism (`mix test --max-cases N`) so races reproduce there too.

### `mix test` flags worth knowing

| Flag | Effect |
|---|---|
| `test/file_test.exs:42` | Run the single test at that line |
| `--seed N` | Deterministic order + reproduces a property/shrinking failure |
| `--stale` | Run only tests affected by changed files (fast inner loop) |
| `--failed` | Rerun only previously failed tests (state in `tmp/`) |
| `--only tag` / `--exclude tag` | Tier selection (pairs with `ExUnit.configure`) |
| `--max-cases N` | Parallel test-process count (default is CPU-count based) |
| `--trace` | Sequential + verbose — the debugging mode; ⚠️ also the mode where timing-dependent races vanish |

## Testing Oban workers (brief)

```elixir
test "welcome job sends email" do
  assert :ok = Oban.Testing.perform_job(MyApp.Jobs.Welcome, %{"user_id" => user.id})
end
```

- `perform_job/2` validates args against `worker/0`/`args` constraints and runs `perform/1`; pair with Mox expectations for the side effect (mailer).
- `Oban.insert(MyWorker.new(args))` inside a sandboxed test enqueues without executing (testing mode `:manual` default) — assert the row, or flip to `:inline` to execute immediately.

## CI recipe

```elixir
# mix.exs
defp aliases do
  [
    ci: ["format --check-formatted", "compile --warnings-as-errors", "credo --strict", "dialyzer", "test"],
    setup: ["deps.get", "ecto.setup"]
  ]
end
```

GitHub Actions sketch:

```yaml
jobs:
  ci:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: {POSTGRES_PASSWORD: postgres}
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready --health-interval 5s --health-timeout 5s --health-retries 10
    strategy:
      matrix:
        include:
          - {elixir: "1.18", otp: "27"}   # (as of 2026-09) verify current versions
          - {elixir: "1.17", otp: "26"}
    steps:
      - uses: actions/checkout@v4
      - uses: erlef/setup-beam@v1          # (verify action name/version)
        with: {elixir-version: "${{ matrix.elixir }}", otp-version: "${{ matrix.otp }}"}
      - uses: actions/cache@v4
        with:
          path: |
            deps
            _build
          key: mix-${{ matrix.elixir }}-${{ matrix.otp }}-${{ hashFiles('mix.lock') }}
      - run: mix deps.get
      - run: mix ecto.create && mix ecto.migrate
        env: {MIX_ENV: test}
      - run: mix ci
        env:
          MIX_ENV: test
          DATABASE_URL: ecto://postgres:postgres@localhost/postgres
      # PLT for dialyzer: cache priv/plts keyed on otp+elixir+deps fingerprint
```

- ✅ Cache `deps/` + `_build/` on the `mix.lock` hash and the PLT separately (dialyzer's PLT build dominates CI time).
- ⚠️ Keep `--warnings-as-errors` on in CI — compiler warnings are where type drift surfaces first.

## Fixtures vs factories

| Approach | Pros | Cons |
|---|---|---|
| Fixtures (explicit builder functions, static files) | Deterministic, greppable, zero magic | Verbose; drifts from schema; combinatorial growth |
| Factories (`ex_machina`: `insert(:user)`, `build(:post)`) | Concise; association graphs; works with sandbox | ⚠️ Hides coupling — tests pass because a factory quietly built half the object graph |

- ✅ Prefer factories for DB-backed records + a few explicit fixture builders for exact-shaped payloads — and keep factory trait usage shallow.
- ⚠️ Factory anti-pattern: defaults that silently satisfy validations the test claims to exercise (`insert(:user)` with an auto-generated email proves nothing about email validation).

## Test-support conventions

```
test/
  support/            # compiled with :test — DataCase, ConnCase, factories, mocks, fakes
  fixtures/           # non-compiled static data (JSON payloads, certs)
  my_app/             # tests mirror lib/ layout
  test_helper.exs     # sandbox mode, Mox.defmock, ExUnit.configure
```

- `mix.exs`: `elixirc_paths: elixirc_paths(Mix.env())` with `elixirc_paths(:test) = ["lib", "test/support"]` — support modules compile only for tests.
- ✅ Keep shared helpers in `test/support`, not `lib/` — because nothing test-only ships to prod; ❌ don't put app logic there either (it never compiles in `:prod`).
- ✅ Helpers that mutate global state must clean up in `on_exit` or they poison the next parallel module.

## Doctests

```elixir
defmodule MyApp.Math do
  @doc """
  Doubles an integer.

      iex> MyApp.Math.double(21)
      42

  """
  def double(n), do: n * 2
end

defmodule MyApp.MathTest do
  use ExUnit.Case, async: true
  doctest MyApp.Math
end
```

- ✅ Good for tiny, contract-shaped examples; ⚠️ they drift into implementation-detail transcripts — keep each example to a line or two and never assert on map key order (use `Map.new/1`-style canonical output).
- `doctest` failures are test failures; that's the point.

## Benchmark boundary

- Benchee (and friends) are **not tests**: don't gate CI on timings (machine variance) and don't put benchmarks in `test/`.
- ✅ Keep benchmark scripts in `bench/` or `priv/bench`, run manually/nightly:

```console
mix run bench/decode.exs   # Benchee.run(%{"v1" => &decode_v1/1, "v2" => &decode_v2/1})
```

- If a perf regression matters, assert a *structural* invariant in tests (e.g., "no N+1: ≤ 3 queries") via telemetry counts, not milliseconds.

## Top pitfalls (quick list)

1. `async: true` + Application env / fixed names / global mocks = cross-test contamination.
2. `setup_all` runs in a different process — no sandbox, dead PIDs in the copied context.
3. Mocking the module under test; or `Application.put_env` without ownership (use behaviours + Mox).
4. `Process.sleep` anywhere — replace with `assert_receive` + timeout.
5. Second DB connection inside a sandboxed test deadlocks — allow or share the owner.
6. `unique_constraint` test without the DB index (or without the changeset line) should fail — it's testing both halves.
7. Time/random read inline — inject clock and seed or accept timezone-boundary flakes.
8. Coverage theater: assertion-free tests chasing 100%.
9. Deleting flaky tests instead of fixing or quarantining them.
