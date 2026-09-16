# House Style Resolution Protocol

> Defines the fallback chain for the Elixir style guide this skill applies, and the rules for honoring repo-local overrides.
> Read when: starting any task in an Elixir repo, switching repos mid-session, or before writing, reviewing, or refactoring code.

## The Chain

Check in order. **First file that exists wins** — it becomes the session's style authority. Never merge multiple sources.

| Order | Candidate | Scope |
|---|---|---|
| 1 | `<repo-root>/.npl/house-style/elixir-style-guide.md` | This repo's style law |
| 2 | `~/.config/npl/house-style/elixir-style-guide.md` | User-level NPL house style (XDG path) |
| 3 | `~/config/npl/house-style/elixir-style-guide.md` | Legacy user-level path (no dot) |
| 4 | This skill's `references/style-guide.md` | Built-in fallback |

Resolution rules:

- **repo root** = nearest ancestor of the file being edited that contains `.git` (walk up from the working file, not blindly from CWD). In nested repos (submodules, umbrella workspaces), the root nearest the edited file wins.
- Check both user paths — `~/.config/npl/...` (canonical XDG) before `~/config/npl/...` (legacy spelling).
- A candidate that exists but is unreadable → warn once, fall through to the next candidate.
- `.npl/` exists but has no `elixir-style-guide.md` → fall through. Do not improvise rules from unrelated files under `.npl/`.
- A style file may reference a secondary file (e.g. a test-conventions doc) — read it; the chain hit is still reported as the primary source.

## Operating Rules

1. **Resolve once per repo**, at the first code action. State the outcome in one line: `Style: <resolved path>` or `Style: built-in fallback`.
2. **House style overrides this skill's defaults** wherever the two conflict. The built-in `references/style-guide.md` exists only to fill the gap, never to argue with a resolved house style.
3. **Re-resolve when the git root changes** — multi-repo sessions, submodule switches, worktree hops.
4. **Cite, don't imply**: when flagging style findings in review, attribute them — `per <style source> §Section`. "The style guide says" without a source is not a finding.
5. **Style never waives correctness**: security issues, missing supervision, unsafe `:binary_to_term`, SQL injection via fragments, and dialyzer-signaled contract breaks are flagged regardless of what any style file says. If house style and correctness conflict, do both: follow style for form, raise the conflict explicitly for the human.
6. **Bootstrapping a repo's style**: when asked to create `.npl/house-style/elixir-style-guide.md` for a repo, copy this skill's built-in `references/style-guide.md` as the starting point and let the team edit down.

## Edge Cases

| Situation | Rule |
|---|---|
| Monorepo with nested `.git` dirs (submodules) | Nearest root to the edited file wins |
| Symlinked repo root | Resolve symlinks before the walk-up |
| Per-app overrides inside one repo (`apps/*/.npl/house-style/`) | Nearest ancestor chain hit wins |
| Style file contradicts itself | Treat the later, more specific rule as intent; note the contradiction |
| No candidate readable anywhere | Proceed on built-in fallback + `mix format`; say so in output |
| User names a style file explicitly | Explicit user choice outranks the whole chain |

## Integration Points

- **Code generation**: apply resolved style to all new/edited `.ex`/`.exs` — layout order, naming, `with`/pipeline conventions.
- **Code review**: run the review against resolved style; style findings cite their source (rule 4).
- **Refactors**: a style-only change is still gated by tests + formatter; never mix behavioral and style-only edits in one commit when a repo has a strict review gate.
- **CI**: recommend repos enforce `mix format --check-formatted` + Credo so the chain and CI agree; divergence between house style and CI lint is a finding, not a choice.

```mermaid
flowchart TD
    A[Task starts in Elixir repo] --> B{repo .npl/house-style/elixir-style-guide.md exists?}
    B -- yes --> W[Use it — style law for this repo]
    B -- no --> C{~/.config/npl/house-style/elixir-style-guide.md exists?}
    C -- yes --> W
    C -- no --> D{~/config/npl/house-style/elixir-style-guide.md exists?}
    D -- yes --> W
    D -- no --> F[Built-in references/style-guide.md]
    W --> X[Apply + cite source in reviews]
    F --> X
```
