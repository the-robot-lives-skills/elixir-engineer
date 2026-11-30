# Hot Code Loading & Upgrades

> The BEAM code server, dev-time reloads, and production hot upgrades: appup/relup mechanics, purge semantics, release_handler, tooling reality, and when to just roll containers instead.

> Read when: "reload a module", "-mode(embedded)", "appup/relup", "code_change", "release_handler", ":code.load_binary in prod", "purge killed my process", or planning zero-downtime upgrades.

## 1. Code server fundamentals

### 1.1 The `:code` module and load paths

- The Erlang code server loads modules on demand (interactive) or eagerly (embedded), resolving `Mod:f()` calls through the **load path** (`:code.get_path/0` — list of archive directories).
- Management: `:code.add_path/1`, `:code.add_paths/1`, `:code.del_path/1`, `:code.set_path/1`, `:code.load_file/1`, `:code.which/1` (beam path or `:preloaded`/`:cover_compiled`), `:code.all_loaded/0`, `:code.ensure_loaded/1`, `:code.is_loaded/1`.
- Releases: `mix release` lays out `lib/<app>-<vsn>/ebin/` trees and boot scripts; the release start script builds the initial path.

### 1.2 Interactive vs embedded mode

| Mode | Behavior | Set by |
|---|---|---|
| `interactive` (default) | Modules load from disk on first call | Plain `iex`/`mix run` |
| `embedded` | Nothing autoloads; modules load when their application starts or via explicit load | **`mix release` boots in embedded mode by default**; `-mode(embedded)` in `vm.args.eex` |

⚠️ Embedded-mode consequences (as of 2026-09): in a release, every module is typically loaded at boot, so "just reload the file" does nothing; IEx `r/1` recompiles to memory but embedded release code paths may not even exist as loose beams; hot patching must go through `:code.load_binary` (§5.4) or a real release upgrade (§4).

### 1.3 Current vs old versions; purge semantics

The server holds at most **two versions per module**:

- **current** — what `Mod:f()` resolves to for new calls;
- **old** — still executing somewhere; dies by purge or by being displaced again.

| Operation | Effect on processes running old code |
|---|---|
| `:code.load_binary/3` (or `l/1`, `r/1`) | None immediately — old version lingers; the *previous old* (if any) is purged first, which can kill |
| `:code.soft_purge/1` | Returns `false` if any process still runs old code — safe check, no kills |
| `:code.purge/1` | **Kills** every process still executing old code (`exit(:kill)`-style), returns whether it killed |
| `:code.delete/1` | Marks current as old without replacement (prelude to purge) |

⚠️ "Running old code" = the old version is on the process call stack *right now*. An idle gen_server is not running any code; it survives purges and its next callback runs the *current* version — with its old-shaped state (§4.6, §5). Long-running loops (recursive `Enum.reduce`, worker loops, busy NIF calls) are the ones that die.

⚠️ Local vs fully qualified calls inside a module: local calls (`do_work()`) stay on the version the process entered; fully qualified (`Mod.do_work()`) hop to current per call — this is why gen_server `loop/1` style code survives upgrades.

### 1.4 Sticky modules and directories

- OTP marks core app dirs sticky (`:code.stick_dir/1`); loading a module over a sticky module's name from elsewhere is refused (protects kernel/stdlib from accidental shadowing).
- `:code.unstick_mod/1` / `:code.unstick_dir/1` exist — ⚠️ using them to override stdlib is the shadowing anti-pattern (monkey-patching.md §6); don't.
- Diagnose with `:code.is_sticky/1` and `:code.modd/0`-style listings (verify helper set against your OTP's `code` docs, as of 2026-09).

## 2. Dev-time reloads

| IEx helper | Does |
|---|---|
| `recompile` (IEx in a Mix project) | Full `mix compile` of the project, reloads changed modules |
| `r MyMod` / `r [A, B]` | Recompile + load from source in memory (ephemeral — gone at VM restart; path set to memory) |
| `l MyMod` | Load (and purge) the already-compiled module from its beam path |
| `c "file.ex"` | Compile file (to memory or `:in_memory`/dir per opts) and load |
| `flush` | Drain shell mailbox after reload-induced messages |

Erlang-side helpers: `:c.c/1` (compile+load an `.erl`), `:c.l/1` (load a compiled module) — verify exact helper names/arity against your OTP `c` module docs before scripting around them (as of 2026-09).

Dev-loop wiring that avoids manual reloads:

- `@external_resource "priv/template.eex"` — module recompiles when the asset changes (metaprogramming.md §4.4).
- Compiler watchers in `mix.exs`: `watchers: [npm: ["run", "watch"]]` (dev-only), `compilers: [:phoenix] ++ Mix.compilers()` style hooks for codegen steps.
- ⚠️ Reloads don't migrate state: live processes keep running old code until purged/killed or naturally fully-qualifying their next call — "it reloaded" ≠ "behavior changed everywhere". Restart the relevant supervisor/singleton instead when state shape matters.

## 3. Production hot upgrades — prerequisites

All of these, or the rest of §4 is theater:

1. **Same OTP version and flavor** on old and new (NIF/driver compatibility; no ERTS changes — emulator changes are `restart_new_emulator`, i.e. a restart).
2. Both versions **built the same way** — same toolchain, same release pipeline; don't mix a dev `mix run` node with a release node.
3. **Old beams available** — the upgrade needs old + new code to build instructions and roll back.
4. A **single supervising strategy**: `release_handler` manages the node's release directory layout — your deploys must not fight it (no containers stamping over `lib/`).
5. App state has a **migration story** (code_change or restart-new-process plan).

## 4. The full hot-upgrade path

### 4.1 `.appup` file

Per-application instruction file: `ebin/<app>.appup`, version-keyed:

```erlang
%% {"NewVsn", [{UpFromVsn, Instructions}], [{DownToVsn, Instructions}]}
{"2",
 [{"1",
   [%% fetch the new beams into the script
    {load_object_code, {my_app, "2", [my_server, my_mod]}},
    %% point of no return — after this, rollback requires executing down-instructions
    {load, {my_server, brutal_purge, soft_purge}},
    {load, {my_mod, brutal_purge, soft_purge}},
    {update, my_server, {advanced, []}},      %% calls code_change/3 with Extra=[]
    {purge, [my_server, my_mod]},             %% hard purge stragglers (kills!)
    {apply, {my_app, migrate, []}}]}],
 [{"1",
   [{load_object_code, {my_app, "1", [my_server, my_mod]}},
    {load, {my_server, brutal_purge, soft_purge}},
    {load, {my_mod, brutal_purge, soft_purge}},
    {update, my_server, {advanced, []}},
    {purge, [my_server, my_mod]}]}]}.
```

Instruction cheat-sheet (see OTP `appup` docs for the full grammar — verify modifier forms for your OTP, as of 2026-09):

| Instruction | Meaning |
|---|---|
| `{load_object_code, {App, Vsn, Mods}}` | Stage beams from the new release dir |
| `{load, {Mod, PrePurge, PostPurge}}` / `{load_module, {Mod, Pre, Post}}` | Make beam current. `Pre` = before update (`soft` waits / `brutal` proceeds) purge; `Post` = after (usually `soft_purge`) |
| `{add_module, Mod}` / `{delete_module, Mod}` | Brand-new / dropped module |
| `{update, Mod, {advanced, Extra}}` | Suspend supervisor children → call `Mod`-managed processes' `code_change(OldVsn, State, Extra)` → resume. Plain `{update, Mod}` reloads without state migration |
| `{update, Mod, supervision}` | Changed supervisor/sup-bridge structure |
| `{stop, [Mods]}` / `{start, [Mods]}` | Stop/start applications or processes wholesale |
| `{apply, {M, F, A}}` | Run arbitrary migration code at this point |
| `{restart_emulator, []}` | Restart the VM (soft — still within release machinery) |
| `{restart_new_emulator, []}` | Emulator changed — full restart (OTP/Elixir version bumps live here, i.e. **not** a hot upgrade) |

`purge` vs `remove`: `purge` destroys old code and kills stragglers; prefer sequencing `{load, ...}` with `soft_purge` post-purge and explicit `{purge, ...}` only where you've proven quiescence.

Purge modifiers on `{load, ...}`/`{load_module, ...}` and `{update, ...}` instructions:

| Modifier | When it runs | Behavior |
|---|---|---|
| `brutal_purge` (pre) | Before the instruction | Immediately kills processes running old code — use only on provably quiescent modules |
| `soft_purge` (pre) | Before the instruction | Skips the load/update if old code still runs (upgrade aborts at that point) |
| `brutal_purge` (post) | After the instruction | Kills stragglers — same as a later `{purge, ...}` |
| `soft_purge` (post) | After the instruction | Leaves old code in place until it's free; the module keeps 2 versions (a later load will force the purge) |

⚠️ The common safe default is `brutal_purge` pre + `soft_purge` post: load unconditionally, clean stragglers gently afterward. Reach for pre-`soft_purge` when a load must not proceed under load; reach for any `brutal` post only when you've audited who can be mid-callback.

### 4.2 `.relup` generation

`relup` = ordered, cross-application script for the whole release. Built with `:systools` from old + new `.rel` files and appups:

```erlang
%% in an escript/build step, with both releases' ebin dirs on the path:
systools:make_relup("my_app_4_0",          %% new .rel name
                    ["my_app_3_9"],        %% up-from old .rel(s)
                    ["my_app_3_9"],        %% down-to old .rel(s)
                    [{path, ["path/to/3.9/ebin", "path/to/4.0/ebin"]},
                     {outdir, "relups"}]).
```

- Both `.rel` files must list the same core apps; only upgraded apps differ. Missing dependent modules in the appup/paths → load failures *mid-upgrade* (§5).
- Mix has **no official appup/relup generator** — hand-write or use community tooling (§4.4).

Relup ordering rules the tooling enforces and you must not break:

1. All `{load_object_code, ...}` instructions first, then `point_of_no_return`, then execution instructions.
2. `{load, ...}`/`{load_module, ...}` before any `{update, ...}` of the same module — updates operate on loaded code.
3. Pre-dependency order: load a dependency's new version before loading modules that call it (`make_relup` derives most of this from `.app` deps; verify with a dry-run).
4. `{apply, {M, F, A}}` migrations run at their script position — after the code they rely on is current, before anything that assumes migrated data.
5. `{restart_new_emulator, ...}` / `{restart_emulator, ...}` last, only when an application instruction genuinely requires it.
6. Down-instructions mirror up-instructions in reverse — write the down half, don't let tooling synthesize an unmigratable one.

### 4.3 release_handler flow (OTP-managed nodes)

```
%% on the target node, given releases/<newvsn>/ unpacked next to the running one:
{ok, Vsn}   = :release_handler.unpack_release("4.0").
{ok, _, _}  = :release_handler.check_install_release("4.0").   %% dry-run smoke first
{ok, _, _}  = :release_handler.install_release("4.0").          %% runs relup; node now on new code (temporary)
%% verify, then:
:ok         = :release_handler.make_permanent("4.0").
:release_handler.which_releases().                              %% audit old/new/permanent states
```

- `install_release` rewrites boot scripts for the new version and executes the relup instructions in order; rollback = `install_release(OldVsn)` (executes down-instructions).
- ⚠️ Between `install_release` and `make_permanent`, a node restart boots the *old* release — a feature (auto-rollback) and a trap (your "verified" fix vanishes on restart until permanent).
- Rollback is not free: down-instructions must also migrate state back — design `code_change` both directions or make migrations reversible-by-rebuild.

### 4.4 Tooling reality (as of 2026-09)

| Tool | Status |
|---|---|
| distillery | **Archived** — do not adopt for new work |
| `mix release` (OTP baked) | Standard packaging; **no appup/relup generation** |
| rebar3 + relx | Full release_handler-grade flow incl. appups in Erlang ecosystems |
| Community appup generators / mix plugins | Exist, sparsely maintained — **verify current community tooling before committing a pipeline to one** (as of 2026-09) |

Practical stance: hot upgrades in Elixir/Mix land are hand-maintained machinery. Budget for owning appups per version pair forever, or don't start.

### 4.5 `code_change` in GenServers

```elixir
@impl true
def code_change(old_vsn, %__MODULE__{} = state, _extra) when is_integer(old_vsn) do
  {:ok, migrate_state(state)}      # up-migration; run during upgrade while process suspended
end
# optional down-migration clause when old_vsn is {:down, vsn} during rollback
```

- Runs only if the appup uses `{update, Mod, {advanced, []}}`; plain `{update, Mod}` skips it.
- ⚠️ Timeouts: processes are suspended during `code_change` — long migrations stall their callers and the upgrade; do heavy data migration via `{apply, ...}` into ETS/DB, keep `code_change` to struct reshaping.
- Raw Erlang processes: implement `sys` `system_code_change/4` or accept restart semantics.

### 4.6 State-shape rules

- Idle gen_servers: survive the upgrade, run **new code on old state** on the next message. Every new clause that pattern-matches state must tolerate (or `code_change` must fix) the old shape — else first-message crash → supervisor restart loop.
- Process-owned ETS: process death (from purges or `restart` instructions) destroys its tables — plan `:heir`/ETS ownership transfer or a `{stop,...}`/`{start,...}` rebuild.
- ⚠️ The mix of old/new versions is *per module*, so a half-upgraded node is real: design inter-module contracts to tolerate one-version skew (fully qualified calls, explicit versioned modules for protocols-in-flight).

How `{update, Mod, {advanced, []}}` actually walks the supervision tree:

1. OTP finds every process whose gen_server module is `Mod` (proc_lib-registered; plain `spawn` processes are invisible to this and only get load/purge semantics).
2. Each gets the `sys` system-message dance: `sys:suspend` → `code_change(OldVsn, State, Extra)` (your migration) → `sys:change_code` swaps the process's module pointer → `sys:resume`.
3. Suspended processes back up their callers — a hung `code_change` propagates as timeouts upstream, so keep it cheap (§4.5).
4. `{update, Mod, supervision}` covers the special case of the *supervisor module itself* changing (child spec re-evaluation, strategy changes).
5. Whole-application change without per-process migration: `{stop, [App]}` → `{start, [App]}` restarts children fresh — ⚠️ state is lost by design; use when rebuilding from source-of-truth beats migrating in place.


### 4.7 Worked end-to-end: 1.0 → 1.1 toy upgrade

Layout (release_handler-managed host, no containers):

```text
/srv/myapp/releases/1.0/           # running release (permanent)
/srv/myapp/releases/1.1/           # new release, unpacked here by unpack_release
/srv/myapp/releases/1.0/releases/relup   # relup placed with the OLD release's scripts
```

Build steps (build host, both versions' ebins present):

```erlang
%% 1. rel files exist: myapp_1_0.rel, myapp_1_1.rel; appup: ebin/myapp.appup in 1.1
systools:make_script("myapp_1_1", [{path, ["1.1/ebin"]}, {outdir, "1.1"}]).
systools:make_script("myapp_1_0", [{path, ["1.0/ebin"]}, {outdir, "1.0"}]).
systools:make_tar("myapp_1_1", [{path, ["1.1/ebin"]}, {outdir, "pkg"}]).   %% tarball for the target
systools:make_relup("myapp_1_1", ["myapp_1_0"], ["myapp_1_0"],
                    [{path, ["1.0/ebin", "1.1/ebin"]}, {outdir, "pkg"}]).
%% 2. relup + myapp_1_1.tar.gz ship to the node; relup goes into releases/1.1/ ... per release_handler layout
```

Node steps:

```erlang
{ok, _, _} = :release_handler.unpack_release("1.1").
{ok, _, _} = :release_handler.check_install_release("1.1").  %% smoke; abort on error tuples
{ok, _, _} = :release_handler.install_release("1.1").        %% executes relup up-instructions
%% verify traffic + app logs; then commit:
:ok = :release_handler.make_permanent("1.1").
%% rollback at any point before permanent: :release_handler.install_release("1.0")
```

What each party contributed: appup (per-app semantics: which modules load, who gets `code_change`, what migration applies), relup (cross-app ordering for this version pair), release_handler (directory staging, boot-script rewrite, restart persistence, rollback bookkeeping). Mix supplies the first via hand-written appup only — the rest is OTP stock.

### 4.8 Nerves / embedded twist

- Firmware is a whole-image artifact: "upgrade" = swap partitions and reboot — *not* release_handler appup flow. Hot upgrades matter on Nerves only for long-lived never-reboot targets, usually via `:code.load_binary` deltas or IEx-driven `r/1` on the wire.
- ⚠️ Nerves systems pin OTP per firmware — a beam hot-patched from a mismatched OTP build bricks into a reboot loop.
- ✅ Default: ship new firmware; reserve in-field hot patches for devices that genuinely cannot reboot (verify your platform's OTA tooling, as of 2026-09).

## 5. Common failure modes

| Failure | Symptom | Prevention |
|---|---|---|
| Missing module in `load_object_code`/paths | `{error, ...}` mid-relup, node stuck between versions | Build relup with complete `{path, ...}` lists; `check_install_release` first |
| Hard purge during traffic | Random process deaths (busy workers) | `soft_purge` pre/post; quiesce queues; upgrade in low-traffic windows |
| New code, old state | `FunctionClauseError` storm after install | `code_change` + `{advanced, []}`; tolerance clauses; staged canary node |
| State not migrated back on rollback | Downgrade crash loops | Symmetric `code_change({:down, ...})` or rebuild-from-source-of-truth |
| OTP/Elixir version bump attempted hot | `restart_new_emulator` — it's a restart | Never; rebuild image/redeploy (§6) |
| Consolidated protocol missing new impl | `Protocol.UndefinedError` only in release | Rebuild + reconsolidate in the new release |
| Node-version skew in cluster | Subtle cross-node misbehavior | Upgrade nodes in lockstep; feature-flag incompatibilities |
| `install_release` not made permanent, node restarts | "Fixed" bug reappears | `make_permanent` after verification; monitor `which_releases` |

## 6. When to hot-upgrade vs. just roll

| Context | Guidance |
|---|---|
| Container/k8s deploys (this repo's default) | **Rolling restart / blue-green.** Immutable images, health-gated rollout, instant rollback by tag — the code server adds nothing here ⚠️ except ways to corrupt a pod |
| OTP or Elixir version bump | Never hot — full restart/redeploy |
| Warm-state cost dominates (huge caches, model loads, session loss = user pain) | Prefer externalizing warm state (ETS→Redis/PG, snapshot/warmup hooks) over hot upgrades |
| **Nerves / embedded devices**, no downtime windows, no orchestrator | Hot upgrades earn their cost here — this is the canonical use case |
| Telecom/industrial extreme-uptime SLAs | Same — with dedicated tooling owners and rehearsed rollback drills |

Emergency prod hot-patch via `:code.load_binary` (monkey-patching.md §4): same purge risks as §1.3, plus — releases run embedded (§1.2), so `load_binary` is the only runtime option; the patch is wiped by the next restart/roll. Pair with monkey-patching.md §7 checklist; treat it as an incident action, never a release strategy.

## 7. Operational quick reference

```elixir
## Inspect what's loaded / where
:code.all_loaded()
:code.which(MyMod)                     # path | :preloaded | :cover_compiled | :non_existing
:code.is_loaded(MyMod)

## Check purge safety before touching a module
:code.soft_purge(MyMod)                # false => old code still running

## Which release am I on?
:release_handler.which_releases()
:code.get_mode()                       # :interactive | :embedded
```

Decision defaults for this stack: dev = `recompile`/`r` + `@external_resource`; prod = git-push → image → rolling restart (see monorepo deployment docs); hot upgrade/load_binary = Nerves/embedded or incident-only.

## Meta-review

```meta-review
(like)  Purge semantics tied to concrete process states (idle gen_server vs busy loop) instead of hand-waving
(like)  Honest tooling section: distillery archived, no official Mix appup path, verify community options
(dislike) appup modifier grammar (pre_purge/post_purge forms) simplified — pin against the OTP appup doc table before writing a real relup
(dislike) No worked end-to-end mini-repo walk (rel + appup + systools + release_handler on a 2-version toy) — add if this file grows
```
