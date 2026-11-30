---
name: elixir-engineer
description: >-
  Production Elixir engineering: idiomatic language & FP patterns, OTP
  (GenServer, supervisors, tasks, Registry), ETS & persistent_term, Ecto &
  databases, Mix dependency management, releases & packaging, hot code
  loading, monkey patching, metaprogramming (macros/AST/compile hooks),
  Dialyzer & typespecs, ExDoc, debugging & troubleshooting, concurrency &
  scalability, testing, and version compatibility. Use for writing,
  reviewing, refactoring, or debugging any .ex/.exs code, mix project,
  Ecto/Phoenix app, or BEAM runtime question — even if they don't say
  "elixir-engineer". Also trigger on: GenServer, Supervisor, OTP behaviours,
  Ecto, dialyzer, mix release, hot code reload, macro/quote/unquote,
  persistent_term, ETS, crash reports, .appup, iex, BEAM.
extended_description: >
  Use this skill when the user works in Elixir or on the BEAM: implementing
  features, designing process architectures, writing/debugging GenServers or
  supervision trees, working with Ecto schemas/changesets/queries/migrations,
  managing Mix dependencies, building releases, reasoning about hot code
  loading or module patching, writing macros or attribute-driven DSLs, wiring
  Dialyzer/typespecs/ExDoc, tuning BEAM for scale, decoding crash reports,
  or reviewing Elixir code against a style guide. It resolves a house-style
  chain (repo `.npl/house-style` → user config → built-in fallback) before
  touching code. Not for Hologram UI work (hologram-engineer), deep Noizu
  library internals (noizu-frameworks — distilled coverage lives here),
  or schema design depth (dba-db-designer-and-tuning).
---

# Elixir Engineer

Production-grade Elixir & OTP: write it, debug it, ship it, review it.

## Overview

- **Idiomatic implementation** — language core, FP design patterns, and a task-oriented cookbook so code reads like the community's, not a port from another language
- **OTP mastery** — GenServer/supervision trees, ETS & `persistent_term`, backpressure, partitioning, distribution, BEAM tuning for scale
- **Ship machinery** — Mix dependency management, release anatomy (every manifest file explained), packaging to Docker/systemd, hot code loading, and the honest take on monkey patching
- **Quality gates** — Dialyzer & typespecs, ExDoc, testing (ExUnit/Mox/StreamData), and the full anti-pattern & gotcha compendium
- **Runtime fluency** — crash-report decoding, IEx/recon introspection, memory/CPU/hang playbooks, and version compatibility across OTP/Elixir releases
- **House-style aware** — resolves a style-guide fallback chain (repo → user config → built-in) before writing a line

## Core Philosophy

1. **Idiomatic or nothing** — Elixir's conventions are load-bearing; code that fights them costs every future reader.
2. **Let it crash — deliberately** — every process has an owner, a restart story, and a reason to exist; supervision is design, not ceremony.
3. **Data transforms down, processes across** — pure functions for computation, processes for state and concurrency, and never the two confused.
4. **Style is resolved, not assumed** — the house-style chain decides whose conventions apply; findings cite their source.
5. **Verify at the boundary** — changesets and typespecs at the edges, property tests for parsers, telemetry in production; claims need evidence.

## When to Use This Skill

- **Implementing Elixir features** — modules, pipelines, GenServers, workers, caches in any mix project
- **Designing process architecture** — supervision trees, restart semantics, backpressure, partitioning, pooling
- **Data-layer work** — Ecto schemas, changesets, queries, migrations, multi-tenancy, Oban jobs
- **Debugging production** — crash reports, timeouts, mailbox buildup, memory leaks, hangs, remote-shell investigation
- **Dependency management** — adding/upgrading deps, version conflicts, lockfile review, Elixir/OTP upgrades
- **Shipping** — `mix release` anatomy, Docker/systemd packaging, migrations gating, rollback strategy
- **Metaprogramming** — macros, AST manipulation, `@before_compile`-style hooks, attribute-driven DSLs
- **Runtime questions** — ETS vs `persistent_term`, hot code loading, module patching, VM flags, scheduler behavior
- **Quality tooling** — Dialyzer/typespecs, ExDoc, test strategy, Credo/Dialyzer CI wiring
- **Reviewing Elixir code** — against `assets/elixir-code-review-checklist.md` and the resolved house style

## Anti-Scope

- **Hologram UI work** (pages, components, `~HOLO` templates, Elixir-to-JS) → the **hologram-engineer** skill owns it; general Elixir beneath it is still ours
- **Deep Noizu library internals** → the **noizu-frameworks** skill is authoritative; this skill carries a working distillation (`references/noizu-frameworks-integration.md`) for fluency in Noizu-based repos
- **Database schema & query tuning depth** (index strategy, EXPLAIN analysis, server tuning) → **dba-db-designer-and-tuning**; Ecto-side usage stays here
- **React/Next.js/TUI/other-language work** in polyglot repos → their own skills
- **Kubernetes/Helm operations** → **kubernetes-engineer**; this skill covers the release artifact, not the cluster

## House Style Resolution

Before any code action, resolve the style authority — first hit wins, house style overrides skill defaults:

| Order | Source | Notes |
|---|---|---|
| 1 | `<repo-root>/.npl/house-style/elixir-style-guide.md` | Repo style law |
| 2 | `~/.config/npl/house-style/elixir-style-guide.md` | User-level (XDG) |
| 3 | `~/config/npl/house-style/elixir-style-guide.md` | User-level (legacy path) |
| 4 | This skill's `references/style-guide.md` | Built-in fallback |

Full rules (nearest-root wins in nested repos, conflict handling, citation requirements): `references/house-style-protocol.md`.

## Elixir Engineering at a Glance

| Layer | What it is | Go deeper |
|---|---|---|
| Language | Pattern matching, immutability, pipelines, protocols/behaviours | `language-core`, `idioms-cookbook` |
| Style | Formatter law, naming, layout — per resolved house style | `style-guide`, `house-style-protocol` |
| OTP | Processes, GenServer, supervisors, tasks, registries | `otp-behaviours` |
| Shared state | ETS tables, `persistent_term`, counters/atomics | `ets-and-persistent-term` |
| Scale | Backpressure (GenStage/Broadway), distribution, VM flags | `concurrency-and-scalability` |
| Data | Ecto repos/schemas/changesets/migrations, Oban, Mnesia decisions | `ecto-and-databases` |
| Meta | quote/unquote AST, macros, compile hooks, DSLs | `metaprogramming` |
| Runtime surgery | Hot code loading, `.appup/.relup`, monkey patching | `hot-code-loading`, `monkey-patching` |
| Build | Mix deps, lockfiles, config layering | `mix-and-dependencies` |
| Ship | Release dir anatomy, `.app` manifest, Docker/systemd | `releases-packaging` |
| Verify | Dialyzer success typing, typespecs, ExUnit/Mox/StreamData | `dialyzer-and-typespecs`, `testing` |
| Docs | @doc/@moduledoc, doctests, ExDoc config | `documentation` |
| Debug | Crash reports, IEx/recon, memory/CPU/hang playbooks | `debugging-troubleshooting` |
| Pitfalls | Anti-patterns, 50+ gotchas with fixes | `anti-patterns`, `bugs-and-oddities` |
| Versions | OTP 26–29 / Elixir 1.17–1.20 changes & compat | `version-compat` |
| Ecosystem | Phoenix/LiveView/Broadway/Oban/Nx + library map | `frameworks-and-libraries` |
| Alternatives | JSON/servers/HTTP clients, Ash, Gleam, Nerves, QuickBeam, frontier | `ecosystem-alternatives` |
| Noizu repos | def_entity, Noizu.Repo, services — working fluency | `noizu-frameworks-integration` |

## Working Method

```mermaid
flowchart LR
    A[Bootstrap: style chain + stack fingerprint] --> B[Design shape: state, supervision, failure semantics]
    B --> C[Implement per style + idioms]
    C --> D[Data layer: constraints, migrations, zero-downtime]
    D --> E[Test: ExUnit/Mox/StreamData, async-safe]
    E --> F[Gates: format, credo, dialyzer, tests]
    F --> G[Review vs checklist, cite style source]
```

Compact here; executable detail lives in `references/agent-playbook.claude-code.md` (5 workflows: bootstrap, implementation, production debugging, review, dependency/release ops).

## Quick Start Guides

### Implement a feature in an unfamiliar Elixir repo
Run the bootstrap (style chain + mix.exs fingerprint) → read `style-guide` (or the repo's resolved house style) + `idioms-cookbook` for the task shape → design the OTP/data shape → implement → gates → review. Follow `references/agent-playbook.claude-code.md` Workflow 2.

### Debug a production incident
`debugging-troubleshooting` triage flowchart → decode the crash report / pick the area playbook (memory, CPU, hang, Ecto) → ranked hypotheses with discriminating checks → fix root cause + regression test + the alarm that would have caught it. Playbook Workflow 3.

### Ship a release
`mix-and-dependencies` (config layering audit) → `releases-packaging` (dir anatomy, Docker/systemd, migration gating) → `version-compat` if bumping Elixir/OTP → pre-ship verification. Worked end-to-end in `worked-example-release-pipeline`.

### Review or refactor legacy Elixir
`anti-patterns` + `bugs-and-oddities` sweep → `assets/elixir-code-review-checklist.md` → rank findings, cite style source, verdict with conditions. Behavior-preserving refactors keep the test suite green at every step.

## Reference Guide

| Task | Read |
|---|---|
| Resolve style authority | `references/house-style-protocol.md` |
| Style rules (fallback law) | `references/style-guide.md` |
| Language mechanics & FP patterns | `references/language-core.md` |
| Task recipes / "how do I X" | `references/idioms-cookbook.md` |
| GenServer, supervisors, tasks, registry | `references/otp-behaviours.md` |
| ETS, persistent_term, counters, atomics | `references/ets-and-persistent-term.md` |
| Backpressure, distribution, VM tuning, scale | `references/concurrency-and-scalability.md` |
| Macros, AST, compile hooks, attributes | `references/metaprogramming.md` |
| Patching modules, test-time mocks | `references/monkey-patching.md` |
| Hot code loading, .appup/.relup | `references/hot-code-loading.md` |
| Deps, constraints, lockfiles, config | `references/mix-and-dependencies.md` |
| Release anatomy, Docker/systemd packaging | `references/releases-packaging.md` |
| Typespecs, Dialyzer workflow, warnings | `references/dialyzer-and-typespecs.md` |
| @doc, doctests, ExDoc | `references/documentation.md` |
| Crash reports, IEx/recon, prod debugging | `references/debugging-troubleshooting.md` |
| Don'ts with fixes | `references/anti-patterns.md` |
| Gotcha compendium | `references/bugs-and-oddities.md` |
| Ecto, migrations, tenancy, Oban, Mnesia | `references/ecto-and-databases.md` |
| ExUnit, Mox, StreamData, CI | `references/testing.md` |
| OTP/Elixir version changes & compat | `references/version-compat.md` |
| Phoenix/LiveView/Broadway/Nx library map | `references/frameworks-and-libraries.md` |
| Competing solutions (JSON/servers/HTTP clients), Ash vs Ecto, Gleam, Nerves, QuickBeam, 2025-26 frontier | `references/ecosystem-alternatives.md` |
| Noizu frameworks (V1/V2/core/entities/services) | `references/noizu-frameworks-integration.md` |
| Books, papers, blogs, communities | `references/resources-knowledge-base.md` |
| Worked example: GenServer bottleneck | `references/worked-example-genserver-bottleneck.md` |
| Worked example: release pipeline | `references/worked-example-release-pipeline.md` |
| Execution workflows (agent) | `references/agent-playbook.claude-code.md` |
| Review sweep | `assets/elixir-code-review-checklist.md` |

## Related Skills

- **hologram-engineer** — Hologram isomorphic Elixir UIs; hand off for `~HOLO` templates/components, keep general Elixir here
- **noizu-frameworks** — authoritative deep source for Noizu libraries; this skill's `noizu-frameworks-integration` is the in-flight distillation
- **dba-db-designer-and-tuning** — database-level schema/query/server tuning; Ecto-side usage stays here
- **sdet-engineer** — test strategy, ExUnit patterns, and Cypress/Playwright E2E; complements this skill's Elixir authoring with deeper test-design coverage
- **threat-modeler** — security threat modeling; this skill covers Elixir-specific security footguns
- **kubernetes-engineer** — cluster operations for the artifacts this skill produces
- **devops-engineer** — CI/CD pipeline design around the release engineering done here

> **Trigger boundary:** Hologram UI → hologram-engineer. Noizu library internals → noizu-frameworks. Generic Elixir implementation, OTP, Ecto, releases, debugging, review → this skill.

## Bundled Resources

### Root
- `references/INTRODUCTION.md` — consumer I/O contract, read before SKILL.md

### References
Foundation: `references/agent-playbook.claude-code.md` · `references/house-style-protocol.md` · `references/style-guide.md` · `references/language-core.md` · `references/idioms-cookbook.md`
OTP & runtime: `references/otp-behaviours.md` · `references/ets-and-persistent-term.md` · `references/concurrency-and-scalability.md` · `references/hot-code-loading.md` · `references/monkey-patching.md` · `references/metaprogramming.md`
Data & quality: `references/ecto-and-databases.md` · `references/testing.md` · `references/dialyzer-and-typespecs.md` · `references/documentation.md` · `references/mix-and-dependencies.md` · `references/releases-packaging.md`
Operate: `references/debugging-troubleshooting.md` · `references/anti-patterns.md` · `references/bugs-and-oddities.md` · `references/version-compat.md`
Context: `references/frameworks-and-libraries.md` · `references/ecosystem-alternatives.md` · `references/noizu-frameworks-integration.md` · `references/resources-knowledge-base.md`
Proof: `references/worked-example-genserver-bottleneck.md` · `references/worked-example-release-pipeline.md`

### Assets
- `assets/project-tracker.md` — fillable tracker for multi-step Elixir work
- `assets/elixir-code-review-checklist.md` — the review sweep, checkbox form

### Scripts
- `scripts/` — reserved for future automation
