# Releases & Packaging

> What `mix release` produces and how to run it: release anatomy, boot-time config, vm.args, overlays, ERTS/stripping, systemd and Docker deploys, Phoenix specifics, and the standard production failure modes.
> Read when: building a release, assembling deploy artifacts (Docker/systemd), debugging a release that crashes at boot, wiring runtime config/migrations/clustering into production, or explaining a release directory to someone.

## What `mix release` Produces

`MIX_ENV=prod mix release` emits a self-contained, bootable directory under `_build/prod/rel/<name>/`:

```console
my_app/
├── bin/
│   └── my_app              # management script: start | start_iex | daemon | daemon_stop |
│                           #   rpc | remote | eval | pid | version  (see below)
├── erts-14.2.5/            # bundled Erlang runtime (when include_erts: true) — bin/, lib/
├── lib/
│   ├── my_app-0.1.0/
│   │   ├── ebin/           # compiled .beam files + my_app.app manifest (see below)
│   │   └── priv/           # static assets, migrations/, gettext locales, templates
│   ├── my_app_web-0.1.0/   # umbrella children each get their own app dir
│   └── phoenix-1.7.14/     # every dependency, compiled, own ebin/priv
├── releases/
│   ├── 0.1.0/              # one dir per release version
│   │   ├── my_app.rel      # release manifest: app name/version list the release contains
│   │   ├── start.boot      # boot script — what erl -boot loads to start the release
│   │   ├── sys.config      # boot-time config (built from config.exs/prod.exs at release time)
│   │   ├── env.sh          # shell env sourced by bin/my_app (RELEASE_* vars, PATH tweaks)
│   │   ├── env.bat         # Windows twin of env.sh
│   │   ├── iex             # per-release iex wrapper
│   │   ├── start           # per-release start wrapper (used by env bootstrapping)
│   │   └── vm.args.eex     # templated VM flags -> vm.args (rendered at build)
│   ├── COOKIE               # distribution cookie file (auto-generated, chmod 400)
│   └── start_clean.rel     # boot manifest for `bin/my_app eval` (boots no apps)
└── (unpack artifacts from --tar live here too)
```

Notes on the tree:

- `bin/my_app` is a POSIX shell script (runs on ash/busybox ✅) that sources `releases/<vsn>/env.sh`, then execs the bundled ERTS.
- `lib/<app>-<vsn>/priv/` is why code referencing `Application.app_dir(:my_app, "priv")` works identically in dev and release.
- Everything is relocatable; the release discovers its own root via `RELEASE_ROOT_DIR` — don't `cd` assumptions into scripts, use the env vars.

`bin/my_app` commands:

| Command | Effect |
|---|---|
| `start` | Foreground boot (what systemd/Docker exec). |
| `start_iex` | Foreground boot inside IEx. |
| `daemon` | Detach with OS-level daemonization; `daemon_stop` stops it; `pid` prints PID. |
| `rpc <expr>` | Run expression in the running node, wait, print result (requires distribution). |
| `remote` | Attach a remote IEx shell to the running node. |
| `eval <expr>` | Run expression in a fresh node using `start_clean` boot (no apps started) — how migrations/hooks run. |
| `version` | Print release version. |

⚠️ `rpc`/`remote` require `RELEASE_DISTRIBUTION=name|sname`; with `none` they cannot attach.

## The `.app` Manifest

Each app ships `lib/<app>-<vsn>/ebin/<app>.app` — the OTP application resource file. Mix generates it from your `mix.exs`:

| Field | Generated from | Meaning |
|---|---|---|
| `description` | `@moduledoc`-adjacent project metadata / default | Human-readable description |
| `vsn` | `project[:version]` | App version; drives release dir naming |
| `modules` | Files matched by `elixirc_paths` | All compiled modules |
| `registered` | `application[:registered]` | Process names the app registers (used on crash "revive" reporting); almost always left empty |
| `applications` | Inferred from `deps` (startable deps) + explicit entries | Apps started **before** this one, in order |
| `extra_applications` | `application[:extra_applications]` | Non-dep apps to start (`:logger`, `:crypto`, …) |
| `mod` | `application[:mod]` | `{MyApp.Application, []}` — boot callback; absent ⇒ library (never started) |
| `env` | `application[:env]` | **Default** app-env values; any later config (sys.config, runtime.exs, put_env) overrides |
| `included_applications` | rarely set | Apps to start as part of this app, hidden from which_applications — avoid |

Sanity checks an agent should run when a release misbehaves:

```console
# did the app get built with the callback module wired?
grep -o '{mod,[^}]*}' _build/prod/lib/my_app/ebin/my_app.app
# which apps does it think must start first?
grep -o '{applications,\[[^]]*\]}' _build/prod/lib/my_app/ebin/my_app.app
```

## Building: `mix release` Invocations

```console
MIX_ENV=prod mix release                    # default profile, app name, project version
MIX_ENV=prod mix release --overwrite        # replace existing dir without prompting ✅ for CI
MIX_ENV=prod mix release my_profile         # named profile from releases/0 in mix.exs
MIX_ENV=prod mix release --path out/deploy  # custom output dir
MIX_ENV=prod mix release --tar              # also emit _build/prod/rel/my_app-0.1.0.tar.gz
```

- ⚠️ **The `MIX_ENV=prod` gotcha**: bare `mix release` builds in `:dev` — dev-only deps enter resolution, `start_permanent` is off, code is dev-compiled, and the bundled ERTS is your dev toolchain. It boots and looks fine until prod diverges. Always `MIX_ENV=prod` for artifacts; put it in the Makefile/CI so nobody types it.
- `--tar` vs dir: tar is for shipping through registries/artifact stores; untar **on the same OS/arch/libc family** then run `bin/my_app start`. The tarball is not cross-platform.
- Multiple profiles in mix.exs:

```elixir
defp releases do
  [
    my_app: [            # default: named same as app
      include_erts: true,
      strip_beams: [keep: ["docs"]],
      overlays: overlays(),
      steps: [:assemble, :tar]
    ]
  ]
end
```

## Config at Release Time: What's Baked vs Evaluated

Timeline of one config value:

1. `mix release` runs → `config/config.exs` + `prod.exs` evaluated **on the build machine** → results written into `releases/<vsn>/sys.config`.
2. `bin/my_app start` boots → **`config/runtime.exs` is evaluated now, on the target, every boot** (using the release's embedded Elixir), merged over sys.config.
3. Application starts → `Application.get_env/2` reads live values.

Consequences:

- ✅ Everything environment-specific lives in runtime.exs (see mix-and-dependencies ref for layering) — because sys.config values are frozen at build time and one artifact must serve every environment.
- ⚠️ Module-body reads / attributes baked at compile time never see runtime.exs overrides (compile-bake trap, mix-and-dependencies ref).
- ⚠️ sys.config strictness: recent OTP releases validate `sys.config`/`.app` contents more strictly at boot (bad terms/types that older OTP silently tolerated now crash the boot). Exact OTP version of the behavior change — **(verify)** before assuming an old release config still parses.
- `MIX_ENV=prod` at build decides which `config/<env>.exs` import runs — another reason the gotcha above matters.

### config_providers (external config at boot)

```elixir
# mix.exs release profile
releases: [
  my_app: [
    config_providers: [
      {Config.Reader, path: "/etc/my_app/config.exs"},                  # read a file
      {MyApp.VaultConfigProvider, []}                                   # custom: fetch secrets, Application.put_env
    ]
  ]
]
```

Providers run during release init, **before applications start** — the standard seam for Vault / a secrets manager / cloud-secret injection. A custom provider implements `init(args)` and calls `Config.Reader`/`Application.put_env` itself. Prefer env vars + runtime.exs over custom providers when a flat set of variables suffices — because providers are more moving parts (they ship in the release and fail at boot).

### Runtime env var resolution pattern

```elixir
# config/runtime.exs
required = fn key -> System.fetch_env!(key) end          # raises with a clear message if missing
optional  = System.get_env("FEATURE_X", "false") == "true"  # default + parse

config :my_app, :db_password, required.("DB_PASSWORD")
```

✅ Prefer `System.fetch_env!/2` for values the app cannot boot sanely without — because it turns a half-running deployment into an immediate, readable crash (`environment variable SECRET_KEY_BASE is missing`).

## vm.args(.eex)

Template at `rel/vm.args.eex` → rendered into `releases/<vsn>/vm.args`; every line becomes an erl flag:

```erlang
## Name/distribution
-name my_app@${HOSTNAME}          # longnames (DNS-routable); -sname for local/LAN
-setcookie ${RELEASE_COOKIE}      # ⚠️ avoid hardcoding: prefer the COOKIE file/env.sh

## Scheduler & process headroom
+S 4:4                            # schedulers:schedulers_online (default: all cores; pin in cgroups to limit)
+P 1048576                        # max processes (default ~262k; raise for high-fanout workloads)
+Q 65536                          # max ports (sockets/files; raise above ~16k connection servers)
+sbwt none                        # scheduler busy-wait: none|medium|long — 'none' cuts idle CPU in containers
                                  #   (verify recommended value for your OTP; defaults have shifted across versions)

## Encrypted distribution (mention-level)
-proto_dist inet_tls              # plus inet_tls_dist config in sys.config — required for
                                  #   clustering across untrusted networks
```

- Cookie facts: `releases/COOKIE` (mode 400) is generated at build; override with `RELEASE_COOKIE` env or `-setcookie`. ⚠️ A leaked cookie = arbitrary code execution on the node (remote shell). ⚠️ Mismatched cookies are the #1 cause of `{:badrpc, :nodedown}`.
- Distribution modes via `RELEASE_DISTRIBUTION`: `none` (default — no epmd, no clustering), `sname`, `name`.
- ⚠️ `-name` requires working DNS/reverse lookup; in k8s prefer `name@$(hostname -i)`-style or pod-FQDN.

## Release Customization: Hooks, Overlays, Steps

- **Templates** (build time): `rel/env.sh.eex`, `rel/env.bat.eex`, `rel/vm.args.eex`, `rel/remote.vm.args.eex` in the project root — rendered into the release.
- **Overlays** (build time): contents of `rel/overlays/` are copied wholesale into the release root (Phoenix scaffolds `rel/overlays/bin/migrate`, `bin/server` this way). Programmatic form:

```elixir
releases: [my_app: [overlays: [{:copy, "bin/support_script", "bin/support_script"},
                               {:mkdir, "var/log"}]]]
```

- **Build steps** (build time): `steps: [:assemble, &my_step/1, :tar]` — functions taking `%Mix.Release{}`; the seam for post-assembly tweaks (inject files, sign, compute checksums).
- **Boot-time hooks**: the `pre_start` / `start` / `post_start` / `init` hook names commonly cited come from the Distillery era / OTP release conventions; **Mix releases do not ship that exact hook list — (verify the exact hook mechanism for your Elixir version)**. In Mix releases the equivalent seams are:
  - `rel/env.sh.eex` — runs before the VM on every invocation (prep, export vars).
  - `config_providers` — external config between VM boot and app start.
  - Your `Application.start/2` callback — the true "init hook" (start children, run boot logic).
  - `bin/my_app eval "Module.fun()"` in your entrypoint/compose/systemd wrapper for pre-start jobs like migrations.

**Prefer env.sh.eex + eval-in-entrypoint over patching bin/my_app — because the generated script is a build artifact you'd re-patch every release.**

## include_erts & strip_beams

| `include_erts:` | Behavior | When |
|---|---|---|
| `true` (default) | Bundle the build host's ERTS into the release | ✅ Default for Docker/systemd deploys — because the artifact then needs no Erlang installed on the target |
| `"/path/to/erts"` (string) | Bundle ERTS from a specific install | Building on a host with multiple OTPs, pinning runtime version explicitly |
| `false` | No ERTS in the release; target must have a **compatible** Erlang installed | Multi-arch artifact reuse where target version is guaranteed (e.g., official erlang base image); smaller artifact |

⚠️ **Host-match requirement**: ERTS binaries are OS/arch/libc-specific. A release built on macOS does not run on Linux; a glibc (Debian) build may not run on musl (Alpine); an ERTS pinned to OTP 26 won't accept beams compiled for 27. Build in the same base image family you deploy on — Docker multi-stage below is the standard answer.

`strip_beams:` (default `true`) strips debug chunks from shipped beams:

- `strip_beams: true` — smaller artifacts; stack traces still work (line info kept), but `debug_info` is gone (no decompilation, Dialyzer on the artifact, some trace tooling).
- `strip_beams: [keep: ["docs"]]` — keeps `Docs` chunks so `Code.fetch_docs/1` / `h` work inside the release. ✅ prefer this — because remote debugging without module docs is misery and the size cost is small.

## musl / Alpine Gotchas

- **NIFs**: any C-linked dep (`bcrypt_elixir`, `exqlite`, `lexer`-style parsers, crypto-adjacent) must be **compiled in the same musl image it runs in**. Prebuilt glibc `.so` files fail with loader errors (`libstdc++.so.6: No such file`, `Error loading NIF`). Build in builder stage, or `apk add` the same `-dev` packages in builder.
- **`libssl` mismatch**: Erlang/OTP links specific OpenSSL majors. Alpine 3.20 = OpenSSL 3.x; an OTP built against 1.1 will fail `:crypto`/`:ssl` load. Use ERTS matching your image's OpenSSL (the hexpm images declare it in the tag).
- **ncurses**: IEx/`remote` shells on Alpine need `ncurses-libs` — missing it gives cryptic terminal/`-user_drv` errors. `apk add --no-cache ncurses-libs openssl libstdc++` is the standard runtime triple.
- **DNS**: musl's resolver behaves differently (no round-robin parallel queries in older musl); long-lived sockets + DNS churn can hold stale IPs — relevant for clusters using hostnames; keep `+Q`/reconnect backoffs sane.
- The release `bin/my_app` script is POSIX sh — busybox ash ✅; but ⚠️ any custom `rel/env.sh.eex` you write must also stay POSIX sh (no bashisms).

## Deploy Target: systemd

```ini
# /etc/systemd/system/my_app.service
[Unit]
Description=my_app
After=network-online.target
Wants=network-online.target

[Service]
Type=exec
User=myapp
Group=myapp
WorkingDirectory=/opt/my_app
EnvironmentFile=/etc/my_app/env          # DB_PASSWORD=... SECRET_KEY_BASE=... (root-owned, 600)
ExecStart=/opt/my_app/bin/my_app start   # foreground — systemd owns lifecycle
Restart=always
RestartSec=5
KillSignal=SIGTERM
TimeoutStopSec=30                        # OTP flushes/stops apps on SIGTERM
LimitNOFILE=65536                        # match/raise above vm.args +Q port headroom
# Optional hardening:
NoNewPrivileges=true
ProtectSystem=full
ReadWritePaths=/var/tmp/my_app           # RELEASE_TMP target

[Install]
WantedBy=multi-user.target
```

- ✅ Prefer foreground `start` under systemd over `daemon` mode — because systemd then supervises restarts and owns signal handling; `daemon` mode fights the supervisor.
- Env file is the secrets channel — never put them in the unit file (it's world-readable in `/etc/systemd/system`).
- Rolling releases: replace `/opt/my_app` (untar new release, keep `releases/COOKIE` if the node participates in a cluster) then `systemctl restart`.

## Deploy Target: Docker (multi-stage)

```dockerfile
# ---- builder ----
FROM hexpm/elixir:1.17.3-erlang-27.1-alpine-3.20-openssl-3.3.2 AS builder
# (image tag shape as of 2026-09 — pick the exact tag matching your Elixir/OTP/OpenSSL trio)
ENV MIX_ENV=prod LANG=C.UTF-8
WORKDIR /app

# deps layer (cache-friendly): copy only manifests first
COPY mix.exs mix.lock ./
COPY apps apps                       # umbrella: copy children's mix.exs via a dep-tree restore step
RUN mix do local.rebar --force, local.hex --force, deps.get

# code layer
COPY . .
RUN mix compile

RUN mix release --overwrite --path /app/built

# ---- runtime ----
FROM alpine:3.20
RUN apk add --no-cache ncurses-libs openssl libstdc++ && \
    addgroup -g 10001 app && adduser -u 10001 -G app -S -H -s /bin/sh app
WORKDIR /app
COPY --from=builder --chown=app:app /app/built ./
ENV PORT=4000 RELEASE_TMP=/tmp
USER app
EXPOSE 4000
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -qO- http://127.0.0.1:${PORT}/health || exit 1
CMD ["bin/my_app", "start"]
```

- ✅ Multi-stage keeps build toolchain (Elixir, rebar3, gcc, hex cache) out of the runtime image; final image ≈ release + ncurses/openssl/libstdc++.
- ✅ Non-root UID (explicit `-u 10001`, not `nobody`) — releases write only to `RELEASE_TMP`/`/tmp` on a read-only-root deployment.
- ⚠️ `bin/my_app start` as PID 1: the Erlang VM handles SIGTERM (init:stop), but zombies from any port-spawned children won't be reaped — add `tini --` (or use `daemon` + a wrapper) if your app spawns OS processes.
- Dep caching nuance: with umbrella/path deps, `COPY mix.exs mix.lock` alone isn't enough — each child needs its mix.exs present for `deps.get`. Copy child manifests explicitly in the deps layer.
- Build cache: keep `deps.get` before `COPY . .` — any source change then reuses the dep layer.

## Phoenix-Specific Release Config

```elixir
# config/prod.exs (build-time defaults)
config :my_app, MyAppWeb.Endpoint,
  cache_static_manifest: "priv/static/cache_manifest.json",
  server: true                          # ⚠️ without this the release boots fine and serves NOTHING

# config/runtime.exs (boot-time, per environment)
if config_env() == :prod do
  config :my_app, MyAppWeb.Endpoint,
    url: [host: System.fetch_env!("PHX_HOST"), port: 443, scheme: "https"],
    http: [ip: {0, 0, 0, 0, 0, 0, 0, 0}, port: String.to_integer(System.fetch_env!("PORT"))],
    secret_key_base: System.fetch_env!("SECRET_KEY_BASE"),
    server: true
end
```

- ⚠️ **The classic Phoenix release bug**: app boots green, no listener. Cause: `server: true` missing (dev sets it via `config/dev.exs`; prod defaults false). Check `:ranch`/bandit children if unsure.
- Port: read from env in runtime.exs (above); never hardcode in prod.exs.
- `check_origin` + `PHX_HOST` must agree with your ingress/TLS terminator or LiveView sockets will reject.
- Clustering for PubSub/Quantum/Oban across replicas — two standard options:

```elixir
# Option A: dns_cluster (Phoenix 1.8 scaffold default)
config :dns_cluster, query: "my-app-headless.default.svc.cluster.local"
# and MyApp.Cluster (DNSCluster, query: Application.get_env(:dns_cluster, :query) || :ignore)
# in your supervision tree

# Option B: libcluster (Gossip/Kubernetes strategies)
config :libcluster,
  topologies: [k8s: [strategy: Cluster.Strategy.Kubernetes,
                    config: [kubernetes_node_basename: "my_app",
                             kubernetes_selector: "app=my_app"]]]
```

  Both need `RELEASE_DISTRIBUTION=name` + a routable node name in env.sh/vm.args. Prefer the scaffold-provided path (`dns_cluster` on Phoenix 1.8+, libcluster otherwise) — because hand-rolled EPMD discovery re-solves solved problems.

## Migrations & Boot Sequence

Two workable patterns — pick per platform:

1. **Migrate on boot** (single-replica or entrypoint-serialized): `bin/my_app eval "MyApp.Release.migrate()"` (via overlay script `bin/migrate` called from Docker CMD/systemd ExecStartPre). Simple; ⚠️ multi-replica race: replicas booting simultaneously run overlapping migrations → duplicate-index errors, lock contention, mixed versions during rollout.
2. **Gated pre-deploy job** (k8s/Helm): a Job/Hook that runs `bin/my_app eval "MyApp.Release.migrate()"` once **before** the Deployment rolls. ✅ Prefer this with ≥2 replicas — because exactly one migration runner makes the rollout deterministic.

```elixir
# lib/my_app/release.ex — the standard Ecto migration runner
defmodule MyApp.Release do
  def migrate do
    {:ok, _, _} = Ecto.Migrator.with_repo(MyApp.Repo, &Ecto.Migrator.run(&1, :up, all: true))
  end
end
```

- ⚠️ If you must boot-migrate with multiple replicas, serialize with a Postgres advisory lock around the migrate call (some stacks, e.g. Oban-provided or Fly-style helpers, do this already — verify before stacking your own).
- Never `mix ecto.migrate` inside a release — Mix does not ship.
- Keep migrations backward-compatible for one release cycle when using rolling deploys (old replicas + new schema).

## Rollback

- Rollback = redeploy the previous **image tag** (helm rollback / Argo undo / `docker run` old tag). The release dir naming (`releases/<vsn>/`) matters only within one artifact; across deploys the whole artifact is replaced.
- ⚠️ Schema/migration coupling: old image + new schema must still work (rule above) or rollback needs a `Ecto.Migrator.run(repo, :down)` step run deliberately — data-destroying `down`s are usually write-once-wrong; prefer forward-fix migrations.
- Tag immutability matters: rolling to `:latest` is not a rollback — because what `:latest` points to changed.

## Common Release Failure Table

| Symptom | Root cause | Fix / how to read it |
|---|---|---|
| Crash loop; log: `** (RuntimeError) environment variable SECRET_KEY_BASE is missing.` (or `key :password not found in: ...`) | runtime.exs `fetch_env!` on a var the unit/Deployment didn't set | The stack trace names runtime.exs line — grep that line, add the env to EnvironmentFile/Deployment env. ✅ This crash-at-boot is fetch_env! working as designed |
| `function :crypto.hash/2 is undefined (module :crypto is not available)` or `libcrypto.so.3: cannot open shared object file` | musl/libssl mismatch; NIF or OTP built against different OpenSSL | Rebuild in matching image; `apk add openssl` (runtime) + matching hexpm builder tag |
| `Error loading NIF ... libstdc++.so.6: No such file` / beam `exec format error` | NIF built on glibc/macOS running under musl; or wrong-arch artifact | Compile NIFs in same-musl builder; never ship artifacts across OS/arch |
| `bin/my_app remote` / `rpc` → `{:badrpc, :nodedown}` | Cookie mismatch, `RELEASE_DISTRIBUTION=none`, or name/DNS unresolvable | Match RELEASE_COOKIE across nodes; set `RELEASE_DISTRIBUTION=name`; verify `-name` host resolves |
| Boots then `{%{...}, {:httpd, {:eaddrinuse, ...}}}` / `unable to listen on port 4000` | Port taken: old instance alive, k8s port double-bind, hard-coded port | `bin/my_app pid`, free the port; drive port via `PORT` env |
| App boots, logs green, no HTTP responses | `server: true` missing in prod endpoint config (Phoenix) | Add to prod.exs/runtime.exs; confirm ranch/bandit child in supervision tree |
| Logs write attempts fail / app crashes under read-only fs | Release root or CWD is read-only; app writes logs/files relative to it | Set `RELEASE_TMP=/tmp/...`; log to stdout (✅ containers) via Logger console backend |
| `** (Mix) The task "ecto.migrate" could not be found` inside release | Mix isn't in releases | Run `bin/my_app eval "MyApp.Release.migrate()"` instead |
| Two replicas race; duplicate index/constraint errors on boot | Both running migrations on boot | Pre-deploy job or advisory-lock serialization (see Migrations) |
| `sys.config` parse error at boot on new OTP | Stricter validation rejecting terms older OTP tolerated | Fix the offending config value; (verify which OTP tightened this) |
| Release larger than expected / `Code.fetch_docs` empty | `strip_beams` default stripped docs chunk | `strip_beams: [keep: ["docs"]]` |
| Clustering nodes never see each other (PubSub dead) | `RELEASE_DISTRIBUTION=none` or no cluster strategy started | Set distribution mode + wire dns_cluster/libcluster into the supervision tree |

## Hot-Code Paths

OTP release hot-code upgrades (appups, relups, release_handler) and live code replacement are out of scope here — see the skill's `hot-code-loading` reference for that path; the default deploy model above is stop/start with immutable artifacts.
