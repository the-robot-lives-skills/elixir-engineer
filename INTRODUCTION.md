# INTRODUCTION — elixir-engineer

Read this before SKILL.md. It declares this skill's inputs, outputs, conventions, and reading order.

## Purpose

Production Elixir & OTP engineering for AI agents: idiomatic implementation, process architecture, data layers, releases, debugging, and review — with a resolved house-style chain (repo `.npl/house-style` → user config → built-in fallback) applied to everything it writes. Works standalone in any mix project; recognizes and stays fluent in Noizu-framework repos without depending on the dedicated Noizu skill.

Version: 1.0 (2026-09-02). Works in Claude Code, Codex, and Grok harnesses — plain Markdown, no harness-specific syntax.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Elixir/mix project (or intent to create one) | Yes | App, umbrella, library, Nerves, or script |
| Task description (feature/bug/review/release) | Yes | Freeform |
| `.npl/house-style/elixir-style-guide.md` at repo root | No | Chain position 1 — repo style law when present |
| `~/.config/npl/house-style/elixir-style-guide.md` (or `~/config/npl/...`) | No | Chain positions 2–3 — user-level style |
| User-named style file | No | Outranks the whole chain |
| Crash reports / logs / telemetry output | No | Sharply improves debugging workflows |

## Outputs

| Output | When |
|---|---|
| Idiomatic Elixir code + tests, styled per resolved house style | Implementation tasks |
| Quality-gate report (format, compile, Credo, Dialyzer, tests) | After implementation |
| Ranked review findings citing style source + merge verdict | Review tasks |
| Root-cause analysis with evidence + fix + prevention step | Debugging tasks |
| Release artifacts config (Dockerfile/systemd/vm.args) + verification | Shipping tasks |
| Migration files with zero-downtime analysis | Schema changes |
| One-line style resolution announcement (`Style: <path>`) | Every session, first code action |

## Conventions

- **Style chain is mandatory** — resolve before the first code action; house style overrides skill defaults; findings cite their source (`references/house-style-protocol.md`).
- **Version-sensitive claims are flagged** — "(as of 2026-09)" or "verify" markers; nothing invented.
- **Every process gets a supervision story** — no naked `spawn` in shipped code.
- **No silent fixes and no silent obedience** — conflicts between house style and correctness are surfaced, not smoothed.
- **Hand-offs are explicit** — Hologram UI → hologram-engineer; deep Noizu internals → noizu-frameworks; DB tuning depth → dba-db-designer-and-tuning.
- **Self-contained** — no other skill is required for any workflow here.

## Reading Order

| Priority | File | When to Read |
|---|---|---|
| 1 (always) | `INTRODUCTION.md` | Now — you're here |
| 2 (always) | `SKILL.md` | Entry point: scope, method, reference map |
| 3 (first code action) | `references/house-style-protocol.md` | Resolve style authority |
| 4 (per task) | `references/agent-playbook.claude-code.md` | The 5 execution workflows |
| 5 (as needed) | SKILL.md → Reference Guide | Task → file mapping |
