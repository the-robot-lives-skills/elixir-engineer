# Monkey Patching: Techniques & Dangers

> How to (rarely, carefully) alter the behavior of modules you don't own in Elixir/Erlang — ranked techniques, VM mechanics, and the failure modes that make runtime patching dangerous.

> Read when: "mock a third-party module in tests", "override a dep's function", "hot-patch a library bug in prod", "swap stdlib behavior", "shadow a module", or any request to redefine someone else's module.

## 0. Why patching is almost never the answer on BEAM

Erlang's code server keeps **up to two versions** of every module (current + old). Consequences that do not exist in most VMs:

- ⚠️ **Purges kill processes.** `:code.purge/1` (and any load that discards the old version) terminates every process still *executing* the old code, mid-instruction, with no supervision-tree involvement.
- ⚠️ **No global "patch point".** There is no single dispatch table to hook; each process holds direct references to module versions. A patch can be invisible to already-running processes and visible to new ones — non-deterministic behavior across the node.
- ⚠️ **Releases are immutable artifacts.** A runtime patch does not survive restart, deploy, or roll to other nodes unless you script it everywhere (see hot-code-loading.md for the full mechanics and cost).
- ✅ The BEAM-native answer to "change behavior I don't own" is **inject an implementation behind a behaviour or protocol** — explicit, visible in config, per-environment, testable.

Prefer design-over-patch, config-over-code, test-scope-over-runtime, and fork-over-patch — because each moves the change from invisible runtime state into reviewed, versioned artifacts.

## 1. Decision table

| Situation | Use | Do NOT use |
|---|---|---|
| Behavior must differ per deployment (env, tenant) | Behaviour + config-selected impl (§2.1) | Runtime patching |
| Extend a library's dispatch (new encoding, new adapter) | Protocol impl / new behaviour impl (§2.3) | Redefining the protocol module |
| Change default method of *your own* framework hierarchy | `defoverridable` + `super` (§2.2) | — |
| Test code that calls a third-party module without a behaviour | Mimic (§3.2) or Patch (§3.3) in tests | Runtime redefinition outside tests |
| Test code behind your seam | Mox (§3.1) | Patching concrete modules |
| Fix a bug in a vendored dep | Fork + `override: true` dep, PR upstream (§2.4) | `:code.load_binary` while you "get around to it" |
| Observe/reason about a third-party system in prod | Telemetry hooks, `:sys` debug fns (§5) | Patching to add logging |
| Emergency prod fix, cannot redeploy in time | `:code.load_binary` hot patch (§4 + hot-code-loading.md) — last resort | Shipping it as "the fix" |
| Make stdlib "better" globally | A wrapper module callers use explicitly (§5.3) | Shadowing stdlib (§6) |

## 2. Design it away (rank 1 — always try first)

### 2.1 Behaviour + config-selected implementation

```elixir
defmodule MyApp.Mailer do
  @callback deliver(msg :: map) :: {:ok, term} | {:error, term}
  @behaviour MyApp.Mailer

  def deliver(msg), do: impl().deliver(msg)
  defp impl, do: Application.get_env(:my_app, :mailer_impl, MyApp.Mailer.SMTP)
end

# config/prod.exs
config :my_app, mailer_impl: MyApp.Mailer.SendGrid
```

- ✅ Compile-time selection instead (`@impl_mod Application.compile_env(...)`) only when swapping must not cost a call — remember the bake-in trap (metaprogramming.md §4.6).
- This is dependency injection, Elixir-style: no container, no reflection — just a callback module chosen by config.

### 2.2 defoverridable for your own hierarchies

```elixir
defmodule MyApp.Job do
  defmacro __using__(_) do
    quote do
      def perform(args), do: {:ok, args}          # default first...
      defoverridable perform: 1                   # ...then mark overridable
    end
  end
end

defmodule MyApp.ReportJob do
  use MyApp.Job
  def perform(args), do: super(args) |> log()    # super/1 reaches the default
end
```

### 2.3 Protocol / behaviour impls as extension points

```elixir
defimpl Jason.Encoder, for: MyApp.WeirdStruct do
  def encode(value, opts), do: Jason.Encoder.encode(Map.from_struct(value) |> scrub(), opts)
end
```

- ✅ Adding an impl for *your* type is the sanctioned extension point — no patching involved.
- ⚠️ Releases consolidate protocols: a runtime-added impl is invisible to a consolidated protocol. New impls must ship in the release build (metaprogramming.md §8).

### 2.4 Patching a dependency the supported way

```elixir
# mix.exs — fork, fix, point at the fork
{:some_dep, git: "https://github.com/you/some_dep", branch: "fix-crash", override: true}
# or for local iteration:
{:some_dep, path: "../some_dep", override: true}
```

- `override: true` ⚠️ silences version-conflict resolution — record *why* in a comment and remove when upstream merges your PR.
- ✅ This is reviewable, versioned, CI-tested, and survives deploys — everything a runtime patch is not.

## 3. Test-time patching (rank 2)

Patching is **legitimate inside tests** — the blast radius is one test process and the VM state is discarded after the run. Ranked by preference:

### 3.1 Mox — behaviour mocks (preferred)

```elixir
# mix.exs deps: {:mox, "~> 1.0", only: :test}
# test_helper.exs:
Mox.defmock(MyApp.MailerMock, for: MyApp.Mailer)
Application.put_env(:my_app, :mailer_impl, MyApp.MailerMock)

defmodule SendTest do
  use ExUnit.Case, async: true
  import Mox

  setup :verify_on_exit!

  test "sends welcome" do
    expect(MyApp.MailerMock, :deliver, fn %{to: to} ->
      assert to == "a@b.c"
      {:ok, :queued}
    end)

    Accounts.register(%{email: "a@b.c"})
  end
end
```

- Expectations are **private per test process** and verified on exit — async-safe by construction.
- ✅ Requires the code-under-test to call through a behaviour (§2.1) — which is exactly why the design-first approach pays off.

### 3.2 Mimic — VM-level module patching

```elixir
# deps: {:mimic, "~> 1.0", only: :test}
defmodule ExternalTest do
  use ExUnit.Case, async: true
  use Mimic   # copies the module; no behaviour needed

  test "handles 500" do
    expect(HTTPoison, :get, fn _url -> {:ok, %HTTPoison.Response{status_code: 500}} end)
    assert {:error, :upstream} = Client.fetch("https://api.example.com")
  end
end
```

- Works on concrete modules with no behaviour seam (third-party HTTP clients, `File`, clock modules).
- Mechanism: defines copying/proxy modules via the code server inside the test; with `use Mimic` + default mode it remains async-safe (per-owner stubs); `Mimic.copy/1` + `stub/3` for setup-shared stubs.
- ✅ The pragmatic choice for "the library exposes no behaviour and I'm not forking it for a test."
- ⚠️ Stubbed calls only affect code running through the module *atom* — direct remote calls compiled elsewhere resolve normally.

### 3.3 Patch — scoped patches with automatic restore

```elixir
defmodule SpaceTest do
  use ExUnit.Case, async: true
  use Patch

  test "censored name" do
    patch(Profiler, :full_name, "REDACTED")
    assert Profile.display(user) =~ "REDACTED"

    patch(Profiler, :full_name, fn first, last -> "#{first} #{String.at(last, 0)}." end)
    # function form; `expose/1` to test private functions; patches auto-restore at test end
  end
end
```

- Scoped to the test, restores automatically; ergonomic for partial patches (`inject`, `listen` for call interception).
- ⚠️ `expose/1` (private-function testing) papers over design smells — use sparingly.

### 3.4 meck — Erlang legacy

```elixir
:meck.new(MyMod, [:non_strict, :passthrough])
:meck.expect(MyMod, :fetch, fn _ -> {:ok, :stub} end)
# ... assertions, then ALWAYS:
:meck.unload(MyMod)
```

- Fine when testing Erlang code or in mixed teams; global to the node per version — ⚠️ pair with `:passthrough` for un-stubbed clauses and unload in `on_exit`; prefer Mimic/Patch for new Elixir suites.

### 3.5 Test-patching rules

- ✅ Patch behaviour seams (Mox) over concrete modules (Mimic/Patch) over `expose` of privates — because each step down hides design problems the patch then perpetuates.
- ✅ `async: true` only with per-test isolation (Mox always; Mimic/Patch in their default modes).
- ❌ Never patch in `test_helper.exs` globally — one suite's stub becomes every suite's hidden dependency.
- ⚠️ Patching `:timer`/`:os`/`DateTime.now` style modules: prefer injecting a clock behaviour; patch time only in tests you can't refactor (see anti-patterns.md guidance on time).

## 4. Runtime module redefinition (rank 3 — emergency only)

Mechanics (full background: hot-code-loading.md):

```elixir
beam =
  File.read!("patched/my_mod.beam")                    # exact patched beam bytes, same OTP + Elixir

case :code.soft_purge(MyMod) do                        # refuses while old code is running
  false -> raise "processes still running old MyMod — aborting"
  true ->
    {:module, MyMod} = :code.load_binary(MyMod, ~c"", beam)
end
```

What actually happens, step by step:

1. Loading new code makes the loaded version **current**; the previous current becomes **old**.
2. Old code lingers while any process has it on its call stack. Local calls keep executing the old version until they return; fully qualified `MyMod.f()` calls pick up the *current* version on the next call.
3. `:code.soft_purge/1` returns `false` if old code is still running (you decide to abort). `:code.purge/1` **kills** those processes. The next load/replace purges the previous old version — that's when stragglers die, possibly long after "the patch went fine".
4. Idle `gen_server`s survive: they aren't executing code between callbacks. Their next callback runs new code against **old-shaped state** — the classic post-patch crash loop (supervisor restarts into new code, old state, `FunctionClauseError`).

⚠️ Classification: **emergency-only, single-node, revert-by-restart.** Every `:code.load_binary` in prod must be paired with: an immediate permanent fix in the pipeline, the exact beam binary archived, and a note in the incident log. NIF-heavy modules: do not hot-patch (driver state per module version).

❌ Explicitly not techniques: `:code.add_path` + recompile to the same module name from a shell on a prod node, `l(MyMod)` in a prod remote shell attached to a release with a different source tree — both are untracked patches with the same purge risks and zero reproducibility.

## 5. Non-invasive alternatives (rank 1.5 — usually better than any patch)

### 5.1 Telemetry hooks

```elixir
:telemetry.attach(
  "observe-repo",
  [:my_app, :repo, :query],
  fn _event, measurements, metadata, _ -> Logger.debug(meta: metadata, query_time: measurements.query_time) end,
  %{}
)
```

- Libraries already emit `[:app, :component, :event]` telemetry (Ecto, Phoenix, Oban, Broadway...) — attach instead of patching logging into them. Verify the exact event names in the library's docs (as of 2026-09).

### 5.2 `:sys` debug functions for running processes

```elixir
:sys.get_state(pid)                  # peek at a gen_server's state (debug only)
:sys.replace_state(pid, fn state -> %{state | debug: true} end)   # ⚠️ debug/diagnosis only
:sys.trace(pid, true)                # stream all messages/handled calls to the shell
```

- ⚠️ These bypass the server's logic — never use `replace_state` as a "feature"; in prod it's for incident diagnosis, and it can wedge debug-mode processes if used carelessly. On modules implementing proper `:sys` debug callbacks this is the sanctioned way to inspect without patching.

### 5.3 Wrapper modules and `super`

```elixir
defmodule SafeFile do
  def read!(path), do: path |> File.read!() |> check_size()
  defp check_size(bin) when byte_size(bin) > 100 * 1024 * 1024, do: raise(ArgumentError, "too big")
  defp check_size(bin), do: bin
end
```

- ✅ A thin wrapper in *your* namespace beats shadowing or patching `File` — because callers opt in explicitly, grep finds all usage, and tests target one module.

## 6. Shadowing stdlib via code path / load order — DO NOT

The technique: compile your own `string.beam` (or any stdlib name), put its directory earlier in the code path (`:code.add_path/1` prepends), and every `String` call on the node resolves to yours. Why it's forbidden:

| Reason | Detail |
|---|---|
| ⚠️ Sticky directories refuse it | OTP's kernel/stdlib dirs are sticky; loading a module named like a sticky module from a non-sticky path errors (or silently diverges per node if you `:code.unstick_mod/1` first) |
| ⚠️ Release packaging breaks | `mix release` ships a fixed set of beams; your shadow path doesn't exist in the artifact — dev works, prod doesn't (or vice versa) |
| ⚠️ Version skew across nodes | Shadow presence differs per node/host → non-deterministic cluster behavior that looks like flaky infra |
| ⚠️ Upgrades purge into your patch | Any OTP/dep upgrade reloading the real module purges/interacts with your shadow in ways nothing documents |
| ⚠️ Audit/security | A shadowed crypto/parser module is indistinguishable from supply-chain compromise during review |

✅ If the stdlib behavior is wrong: wrapper module (§5.3), or library patch via fork (§2.4), or upstream PR. There is no case where code-path shadowing wins.

## 7. "You are about to do something dangerous" checklist

Before any runtime redefinition or shadow, every box must be checkable:

1. ☐ Is this a test? (If yes, use §3 and stop worrying.)
2. ☐ Have I tried: config-selected behaviour, protocol impl, defoverridable, fork+override, telemetry, wrapper? Name what ruled each out.
3. ☐ Same OTP version, same Elixir, same build flags as the running node? (Beams are not portable across them.)
4. ☐ Do I know which processes are executing the target module right now? (`:code.which/1`, supervisor inventory, `:erlang.processes/0` + stack checks — or accept `soft_purge` may refuse.)
5. ☐ Am I using `soft_purge` and aborting on `false` — never `purge` directly?
6. ☐ GenServers holding state: what runs when new code meets old state? (If the answer is a clause error, I am deploying a crash loop.)
7. ☐ NIFs, ports, ETS owners, or consolidated protocols touched by the module? (If yes: stop — hot-patching is contraindicated.)
8. ☐ Does the patch survive: process restart, node restart, next deploy, roll to other nodes? (If not, it's a timer, not a fix.)
9. ☐ Is the permanent fix already in review/CI, with this patch referenced in the incident?
10. ☐ Can I revert in one action (restart/redeploy), and does the on-call know how?

Any "no" → don't patch; escalate (deploy path, feature flag, or scheduled restart).

## 8. Quick reference — tool mechanics

| Tool | Layer | Scope | Async-safe | Restores | Best for |
|---|---|---|---|---|---|
| Mox | Behaviour | Per test process | ✅ | ✅ on verify | Code you own behind seams |
| Mimic | Code server (module copies) | Test owner | ✅ (default mode) | ✅ test end | Concrete third-party modules |
| Patch | Macro-scoped proxies | Test | ✅ | ✅ test end | Partial patches, interception |
| meck | VM (Erlang) | Node-wide per module | ⚠️ | Manual `unload` | Erlang suites, legacy |
| `:code.load_binary` | Code server | Node-wide | ❌ | Only by restart/next load | Emergency prod |
| fork + `override: true` | Build/deps | Whole app | n/a | Revert in git | Real dep fixes |
| telemetry / `:sys` | Observability | Read-mostly | n/a | detach/trace off | Prod insight without patches |

## Meta-review

```meta-review
(like)    Purge/kill mechanics and gen_server idle-survival nuance stated precisely, with the crash-loop consequence
(like)    Decision table + 10-point checklist make "when is this ever OK" auditable
(dislike) Mimic/Patch version claims kept generic ("~> 1.0") — pin exact async-mode semantics against current docs before relying on them
(dislike) No worked example of patching a *behaviour-less Erlang* module with Mimic — add if this file grows
```
