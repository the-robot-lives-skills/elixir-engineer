# Worked Example: From mix.exs to Deployable Release

> A production release walk-through for a Phoenix app shipped as a Docker image: config audit, vm.args, `mix release` anatomy, multi-stage Dockerfile, gated migrations, deploy/rollback, and boot crash-loop triage.

> Read when: turning an app into a first containerized release, auditing config for compile-time leakage, setting up migrations in a multi-replica deployment, or diagnosing a release that boot-loops. Complements the releases-and-deployment and configuration references with a concrete trace.

## Scenario

`Reportly` (Phoenix + Ecto + Postgres) must ship as a Docker image. Requirements: no host Erlang/Elixir at runtime, all secrets from environment at boot, migrations never race across replicas, and rollback means redeploying a previous image tag. Elixir 1.20.x on OTP 29.

## Step 1 — Config audit: what is baked vs read at boot

Elixir config has two tiers; confusing them leaks secrets into images or causes boot failures.

| File | Evaluation time | Baked into the release? | Use for |
| :--- | :--- | :--- | :--- |
| `config/config.exs` (+ per-env `prod.exs`) | Compile time (`mix compile`) | Yes — values frozen into `.beam`/`sys.config` | Framework plumbing, non-secret constants |
| `config/runtime.exs` | Boot time, on every node | No — code ships, values resolve per boot | DB URLs, ports, secrets, pool sizes |

Audit the prod path for compile-time reads of anything environment-shaped:

```console
$ MIX_ENV=prod grep -rn "Application.compile_env\|Application.fetch_env" config/ lib/
config/prod.exs:14: config :reportly, ReportlyWeb.Endpoint, url: [host: System.get_env("PHX_HOST")]
```

That `PHX_HOST` read happens **at compile time** — the value is baked into the image. If it differs per environment, the image is wrong or silent. Move it:

```elixir
# config/runtime.exs — evaluated at boot
import Config

if config_env() == :prod do
  config :reportly, ReportlyWeb.Endpoint,
    url: [host: System.fetch_env!("PHX_HOST"), port: 443, scheme: "https"],
    http: [ip: {0, 0, 0, 0, 0, 0, 0, 0}, port: String.to_integer(System.fetch_env!("PORT"))],
    secret_key_base: System.fetch_env!("SECRET_KEY_BASE")

  config :reportly, Reportly.Repo,
    url: System.fetch_env!("DATABASE_URL"),
    pool_size: String.to_integer(System.fetch_env!("POOL_SIZE") || "10")
end
```

Rules applied:

- ✅ `System.fetch_env!` — fail fast at boot with a named error, never silently `nil`.
- ✅ Everything environment-specific or secret goes through `runtime.exs`.
- ⚠️ `System.get_env` + default is fine for *tuning* knobs (`POOL_SIZE`), not for identifiers.
- ⚠️ `String.to_integer(System.get_env("PORT") || "4000")` style fails with an inscrutable `ArgumentError` — parse explicit, or use `Integer.parse/1` with a fallback message.

## Step 2 — vm.args: cookie and schedulers

`rel/vm.args.eex`:

```erlang
## Distribution
-name ${RELEASE_NODE}
-cookie ${RELEASE_COOKIE}          # ⚠️ see below

## Schedulers: match the container, not the host
+sbtu
+S 4:4
```

- ⚠️ **Cookie**: a committed or default-distributed cookie lets any node that knows it join the cluster and `rpc` into yours. In containers prefer `RELEASE_DISTRIBUTION=name` + a generated cookie injected via secret; if the app is single-node per deployment, set `RELEASE_DISTRIBUTION=none` and the cookie is moot for clustering (still keep one for tooling).
- ⚠️ **`+S` vs container CPU**: BEAM reads *host* CPU counts, not cgroup quotas. On a 32-core host with a 4-core limit, unscheduled schedulers spin-wait and poison latency. Pin with `+S min:max` to the container's CPU limit (or set it via env templating in `env.sh`), and `+sbwt none`-family flags only after measuring.

## Step 3 — Build the release

```console
$ MIX_ENV=prod mix release
* assembling reportly 0.1.0 on MIX_ENV=prod
* using config/runtime.exs for existing (instead of copied) config/runtime.exs
* skipping runtime configuration (config/providers already used)  # not shown if none
Release created at _build/prod/rel/reportly
```

Annotated tree of `_build/prod/rel/reportly/`:

```
reportly/
├── bin/reportly                  # the entrypoint: start, daemon, remote, rpc, eval, version...
├── erts-15.2/                    # bundled Erlang runtime — host needs no OTP installed
├── lib/
│   ├── phoenix-1.8.13/           # every dep, own versioned dir (exact versions)
│   ├── ...
│   └── reportly-0.1.0/
│       └── consolidated/         # protocol consolidation output (faster protocol dispatch)
└── releases/
    ├── COOKIE                    # ⚠️ generated at build — do not ship to untrusted hosts as-is
    ├── RELEASES                  # index of releases in this bundle (for upgrades)
    ├── start                     # OS-level start script (exec's bin/reportly)
    └── 0.1.0/
        ├── env.sh                # hook: export/override RELEASE_* vars before boot
        ├── reportly.rel          # manifest: app list + versions (diff this across builds)
        ├── sys.config            # compile-time config baked by the boot script
        └── vm.args               # rendered from rel/vm.args.eex at first boot
```

Key mental model: `runtime.exs` is *not* in the tree as a config file — it ships as code inside `lib/reportly-0.1.0` and is evaluated by the boot script on every start, after which `sys.config` receives the merged result.

## Step 4 — Multi-stage Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# Builder: hexpm image pairing exact Elixir/OTP versions (must match your toolchain)
FROM hexpm/elixir:1.20.1-erlang-29.0.1-alpine-3.21.0 AS build
RUN apk add --no-cache build-base git
WORKDIR /app
ENV MIX_ENV=prod
# Deps layer first: mix.exs + mix.lock change far less often than lib/
COPY mix.exs mix.lock ./
RUN mix do local.rebar --force, local.hex --force, deps.get
# Source layer
COPY config config
COPY lib lib
COPY priv priv
RUN mix compile && mix release

# Runtime: plain alpine, non-root, no Elixir toolchain
FROM alpine:3.21.0 AS app
RUN apk add --no-cache openssl libstdc++ ncurses-libs && \
    addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=build --chown=app:app /app/_build/prod/rel/reportly ./
USER app
ENV PORT=4000 \
    RELEASE_DISTRIBUTION=name \
    RELEASE_NODE=reportly@127.0.0.1
EXPOSE 4000
HEALTHCHECK --interval=15s --timeout=3s --start-period=20s --retries=3 \
  CMD wget -qO- http://127.0.0.1:4000/healthz || exit 1
ENTRYPOINT ["/app/bin/reportly"]
CMD ["start"]
```

Notes:

- ✅ `erts-15.2/` ships inside the image, so the runtime stage needs only OS libs (openssl, libstdc++, ncurses) — no Erlang install.
- ✅ Non-root user; `--chown` on the COPY so the release is owned by `app`.
- ✅ Dep-layer caching: touching one `lib/*.ex` does not re-fetch/re-compile deps.
- ⚠️ Builder and runtime must agree on libssl ABI (hexpm alpine tag vs `alpine` version) — mismatch surfaces as `ssl` app failing to start.
- ⚠️ Pin exact versions of everything; `:latest` tags make builds irreproducible.

## Step 5 — Migrations as a pre-deploy job

Running migrations from inside app boot breaks the moment you have >1 replica or do rolling deploys: two replicas migrate simultaneously, or a new replica boots mid-migration.

Pattern: migrate in a **separate, single-instance job** that runs before the new rollout proceeds, then app containers never touch migrations.

```yaml
# k8s pre-deploy job (runs once per deploy, not per replica)
apiVersion: batch/v1
kind: Job
metadata:
  name: reportly-migrate
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: registry.example.com/reportly:GIT_SHA   # same image as the rollout
          command: ["/app/bin/reportly", "eval", "Reportly.Release.migrate/0"]
```

```elixir
# lib/reportly/release.ex
defmodule Reportly.Release do
  @app :reportly

  def migrate do
    load_app()
    for repo <- repos() do
      {:ok, _, _} = Ecto.Migrator.with_repo(repo, &Ecto.Migrator.run(&1, :up, all: true))
    end
  end

  defp repos, do: Application.fetch_env!(@app, :ecto_repos)
  defp load_app, do: Application.load(@app)
end
```

- ⚠️ **Multi-replica race**: even with the job, a paranoid extra guard helps — wrap migration execution in a Postgres advisory lock (`pg_advisory_lock(hashtext('reportly_migrations'))`) so a stray duplicate job serializes instead of corrupting.
- ⚠️ **Long index builds**: use `create index(..., concurrently: true)` (Ecto `create_index(concurrent: true)`) for big tables — non-concurrent builds take `ACCESS EXCLUSIVE` locks and stall the old fleet mid-deploy. Note: concurrent index builds can't run inside a transaction; mark the migration `@disable_ddl_transaction true`.
- ✅ Release builds must be **backward-compatible for one version**: old app code keeps running against the new schema during rollout (expand → migrate → contract, never contract in the same release).

## Step 6 — Deploy & rollback via image tags

Images are tagged with the git SHA (`GIT_SHA`), never `:latest`:

```console
$ docker build -t registry.example.com/reportly:$(git rev-parse --short HEAD) .
$ docker push registry.example.com/reportly:$(git rev-parse --short HEAD)
# orchestrator starts the migrate Job, then rolls replicas to the new tag
```

Rollback = redeploy the previous SHA tag:

1. Previous image still exists in the registry (retain last N SHAs).
2. Old replicas come up against a schema that is one expansion ahead — which Step 5's compatibility rule guarantees works.
3. Re-run nothing manually; the orchestrator re-runs the (idempotent) migrate job if your pipeline gates on it.

❌ Rollback by `git revert` + rebuild: slower, and the rebuilt image is not the artifact you validated.

## Step 7 — Troubleshooting a boot crash-loop

The pod restarts endlessly. Read the logs:

```console
$ kubectl logs -c reportly reportly-7d9f8 --previous
Running init...
ERROR! Config provider :runtime_config failed with:
** (RuntimeError) environment variable DATABASE_URL is missing.
    (reportly 0.1.0) config/runtime.exs:18: (file)
    (elixir 1.20.1) lib/system.ex:1448: System.fetch_env!/1

{"init terminating in do_boot",
 {#{'Elixir.RuntimeError': => <<"environment variable DATABASE_URL is missing.">>},
  [{'Elixir.Config.Provider',boot,2,[...]}]}}
init terminating in do_boot (RuntimeError)
```

Decoding it:

- `Config provider :runtime_config failed` — the failure happened in `runtime.exs` evaluation, **before the supervision tree starts**. The BEAM's boot process (`init terminating in do_boot`) exited, and the container restarts into the same failure: a clean crash-loop.
- `runtime.exs:18` + `System.fetch_env!/1` — the exact failing line and variable. The fix is not code: `DATABASE_URL` is absent from the pod spec/secret wiring.
- Contrast with a *late* failure: if the app boots then dies, the log shows supervisor restart cascades (`:shutdown failed to start child ...`) — that is app code, not config.

Triage ladder: confirm the exact variable → check the deployment's `envFrom`/secret exists in that namespace → check the secret has the key (secret-name typos pass silently until boot) → rerun locally with `DATABASE_URL=... bin/reportly start` to confirm the loop is gone.

## Why hot upgrades are deliberately not used here

This pipeline deliberately uses stop-and-replace deploys. Hot code upgrades (appups, release handlers, `.app` version choreography) buy zero-downtime at a steep maintenance cost and interact badly with containers-as-cattle, where a restart is a normal unit of work. Downtime here is handled by orchestrator rolling updates, not in-place code swaps. The mechanics and trade-offs live in the hot-code-loading reference; read it before ever considering `RELEASE_MODE` upgrade flows.

## Closing checklist

- [ ] No secret or env-specific value in `config.exs`/`prod.exs` (grep audit of `compile_env`/`fetch_env` clean)
- [ ] `runtime.exs` uses `System.fetch_env!` for required values; defaults only for tuning knobs
- [ ] vm.args cookie from secret (or `RELEASE_DISTRIBUTION=none`); `+S` matches container CPU limit
- [ ] Release tree inspected: `erts-*/` present, versions in `releases/<vsn>/<app>.rel` as expected
- [ ] Dockerfile: pinned hexpm builder + alpine runtime, non-root, HEALTHCHECK hits `/healthz`
- [ ] Migrations run by a single pre-deploy job with advisory lock; concurrent indexes where needed
- [ ] Schema changes backward-compatible with the previous app version
- [ ] Image tagged with git SHA; previous N SHAs retained for rollback
- [ ] Boot crash-loop triaged via `logs --previous` before touching code
