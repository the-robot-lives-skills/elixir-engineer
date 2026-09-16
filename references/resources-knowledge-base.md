# Knowledge Base: Links, Books, Papers, Blogs

> Curated external resources for the Elixir/OTP engineer: canonical docs, books, papers, blogs, communities, and AI-agent tooling — leveled and purpose-tagged so you can pick fast.

> Read when: recommending learning material, citing a canonical spec or paper, picking a book for a knowledge gap, choosing a community/podcast/conference pointer, or wiring AI-agent tooling for an Elixir project. Also read before adding a new external link to any skill artifact.

Level codes used throughout: **1** = beginner, **2** = intermediate, **3** = advanced, **all** = everyone.

## Using this page

| Need | Where to look here |
| :--- | :--- |
| "What should I read first?" | Learning paths (bottom table) |
| Citing ground truth for language/runtime behavior | Official documentation |
| Answering "which doc covers X?" mid-task | Which doc answers which question |
| Deep runtime internals or debugging philosophy | Free books, theses & papers |
| Structured book-length treatment of a topic | Paid books |
| Keeping current / niche deep dives | Blogs & sites, Video, Communities & news |
| Looking up a package or source definition | Package & source tools |
| Checking what changed between versions | Changelogs & version trackers |
| Setting up AI-agent assist in a new Elixir repo | AI-agent tooling |

## Official documentation — Elixir

Start here for anything the language or stdlib can settle without inference.

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [elixir-lang.org](https://elixir-lang.org) | Language home: news, install guides, feature announcements, community links | all |
| [Elixir Getting Started guide](https://elixir-lang.org/getting-started/introduction.html) | The canonical tutorial track: basics → mix → collections → IO → modules → protocols | 1 |
| [Mix and OTP tutorial track](https://elixir-lang.org/getting-started/mix-otp/introduction-to-mix.html) (verify link) | Guided build of a real OTP app: GenServer, Supervisor, Registry, Task, ETS — the bridge from scripts to systems | 2 |
| [hexdocs.pm](https://hexdocs.pm) | Documentation for every Hex package, generated from `@doc`s; the search box covers all packages at once | all |
| Elixir language + stdlib docs (`hexdocs.pm/elixir`) | The reference set: every module, typespecs, guides. Deep links 301-redirect to `elixir.hexdocs.pm` — expect the redirect in programmatic checks | all |
| [Kernel module docs](https://hexdocs.pm/elixir/Kernel.html) | Special forms, guards, sigils, operator semantics — where "what does `<~>` actually do" questions end | 2 |
| [Enum](https://hexdocs.pm/elixir/Enum.html) / [Stream](https://hexdocs.pm/elixir/Stream.html) | Eager vs lazy collection contracts; complexity and eager-check notes are stated here, not in blog posts | all |
| Elixir library guides (`hexdocs.pm/elixir`) | Thematic pages: Typespecs, Behaviours, Protocols, Macros, DSLs, Erlang interop, Writing documentation — the official answer to "how do I structure X" | 2 |
| [Elixir compatibility & deprecations](https://hexdocs.pm/elixir/compatibility-and-deprecations.html) | Authoritative record of deprecations and removals per Elixir version — cite this in version-gating discussions | 2 |
| [Gradual set-theoretic types](https://hexdocs.pm/elixir/gradual-set-theoretic-types.html) | Official doc for Elixir 1.17+ gradual typing: type syntax, inference limits, what the checker can and cannot prove | 3 |
| [The Design Principles of the Elixir Type System (arXiv 2306.06391)](https://arxiv.org/abs/2306.06391) | The paper behind the gradual type system: set-theoretic types, reasoning limits, design trade-offs | 3 |

⚠️ HexDocs deep links under `hexdocs.pm/elixir/...` 301-redirect to `elixir.hexdocs.pm`. Either form works in a browser, but when writing files/tests that fetch links programmatically, expect the redirect.

## Official documentation — Erlang/OTP

Elixir runs on the BEAM; these are the documents for the layer underneath.

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [Erlang/OTP Reference Documentation](https://www.erlang.org/doc) | Root for all OTP guides and module docs (`:gen_server`, `:supervisor`, `:ets`, `:ssl`, ...) | 2 |
| [Efficiency Guide](https://www.erlang.org/doc/efficiency_guide.html) | BEAM performance ground truth: sub-binaries, per-process heaps, selective receive cost, literal pools. Cite it, don't guess | 3 |
| OTP Design Principles | Supervision trees, behaviours, error kernels & error handlers — the conceptual base under `use GenServer` (verify link: https://www.erlang.org/doc/design_principles.html) | 2 |
| Erlang Reference Manual | Types, pattern matching semantics, the process dictionary, ports — fine-grained answers the Elixir docs inherit | 3 (verify deep link via erlang.org/doc) |
| Programming Examples guide | Ports, drivers, interoperability recipes — canonical when weighing NIF vs port vs external node | 3 (verify deep link via erlang.org/doc) |
| System Principles | Boot process, releases, target systems — the Erlang-side source for release anatomy | 3 (verify deep link via erlang.org/doc) |
| ERTS User's Guide | Runtime internals: schedulers, memory allocation, crash dumps, dirty schedulers | 3 (verify deep link via erlang.org/doc) |
| Debugging guide | `dbg`, `etop`, crash dump viewer, tracing — the standard-tool layer under recon | 3 (verify deep link via erlang.org/doc) |
| Logging guide (kernel logger) | The logger behaviour, formatters, handlers — what `Logger` in Elixir delegates to | 3 (verify deep link via erlang.org/doc) |
| [Erlang Ecosystem Foundation (EEF)](https://erlef.org) | Steward of BEAM ecosystem infrastructure: security working group, fellowships, WG reports | 2 |

## Official documentation — Phoenix & ecosystem frameworks

The frameworks an Elixir engineer actually touches daily; each has canonical docs on HexDocs.

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [Phoenix guides & docs](https://hexdocs.pm/phoenix) | Request lifecycle, contexts, routing, channels, deployment guides — Phoenix 1.8.x current line | 2 |
| [LiveView docs](https://hexdocs.pm/liveview) | Assigns, components, streams, JS commands — LiveView 1.2.x current line | 2 |
| [Ecto docs](https://hexdocs.pm/ecto) | Schema, changesets, query DSL, migrations; [ecto_sql](https://hexdocs.pm/ecto_sql) for Repo/adapter behavior | 2 |
| [`mix release` docs](https://hexdocs.pm/mix/Mix.Tasks.Release.html) | The authoritative release anatomy: env vars, config providers, script hooks | 3 |
| [Oban docs](https://oban.pro) | Job processing guide + docs; the ecosystem default for background work | 2 |
| Broadway docs — hexdocs.pm/broadway | Data-ingestion pipelines with built-in backpressure (verify link) | 3 |
| Absinthe docs — hexdocs.pm/absinthe | GraphQL schemas, subscriptions, batching (verify link) | 3 |
| Plug docs — hexdocs.pm/plug | The conn abstraction under Phoenix: plugs, routers, adapters | 3 |

## Free books, theses & papers

Three free documents carry most of the deep weight; read the annotations before downloading.

**Making reliable distributed systems in the presence of software errors (Joe Armstrong, 2003)** — [erlang.org/download/armstrong_thesis_2003.pdf](https://erlang.org/download/armstrong_thesis_2003.pdf)
✅ THE canonical reference for *why* OTP exists: supervision, let-it-crash, error kernels, fault isolation.
✅ Cite it whenever a design argument turns on restart semantics or process isolation — it outranks any blog post.

**The BEAM Book (Erik Stenman)** — [github.com/happi/theBeamBook](https://github.com/happi/theBeamBook)
✅ Internals reference: scheduler loop, process and memory layout, GC, opcodes; mirror at blog.stenmans.org/theBeamBook/.
✅ Open it when profiling results need a mechanism-level explanation (why did that binary copy? where did the heap go?).

**Stuff Goes Bad: Erlang in Anger (Fred Hébert)** — [github.com/ferd/erlang-in-anger](https://github.com/ferd/erlang-in-anger)
✅ Free PDF production-debugging manual: recon, etop, crash dumps, scheduler collapse, memory leaks.
✅ The one to open at 2 AM; pair with the debugging-troubleshooting reference's recon walkthrough.

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [Adopting Erlang](https://adoptingerlang.org) | Free online book on running BEAM in production: ops, releases, upgrades, monitoring — applies directly to Elixir shops | 3 |
| Concurrent Programming in ERLANG, 2nd ed. (Armstrong, Virding, Wikström, Williams) | Free via erlang.org: pre-OTP language core, message passing, fault tolerance from first principles (verify link: erlang.org/download/erlang-book-part1.pdf) | 3 |
| [Learn You Some Erlang for Great Good! (Hébert)](https://learnyousomeerlang.com) | Free, funny, deep Erlang tutorial — OTP behaviours, supervisors, and design patterns explained better than anywhere else free | 2 |
| It's About the Guarantees (Hébert) | The essay on what message passing does (and does not) guarantee — ends most "is this race possible" arguments (verify link: ferd.ca/its-about-the-guarantees.html) | 3 |
| A Universal Modular ACTOR Formalism for Artificial Intelligence (Hewitt, Bishop, Steiger, 1973) | Origin of the actor model Elixir/OTP descends from — cite when contrasting actor vs shared-memory models (verify link: dspace.mit.edu, MIT AI Memo) | 3 |
| Communicating Sequential Processes (Hoare, 1978) | The other message-passing lineage; useful when explaining why shared memory + locks was rejected on BEAM (verify link: doi.org/10.1145/359576.359585) | 3 |
| Quviq QuickCheck papers (John Hughes, ~2007) | The property-based-testing origin story from telecom QA — pairs with the PropEr book below (verify link) | 3 |

## Paid books

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| Programming Elixir ≥1.6 (Dave Thomas) — pragprog.com/titles/elixir16/ (verify link) | The language itself: pattern matching, streams, macro intro. Best first Elixir book for experienced programmers | 1 |
| Programming Phoenix ≥1.4 — pragprog.com/titles/phoenix14/ | Web apps the Phoenix way: contexts, plugs, channels, auth. The framework's own pedagogy | 2 |
| [Programming Ecto (Wilson & Meadows-Jönsson)](https://pragprog.com/titles/wmecto/programming-ecto/) | Schema/migration/repo patterns done right; the Ecto book | 2 |
| [Elixir in Action, 3rd ed. (Saša Jurić)](https://manning.com/books/elixir-in-action) | Best single book on production Elixir: OTP in the large, layered architecture, supervision design | 2 |
| Testing Elixir (Leopardi & Matthias) — pragprog.com/titles/lgtest/ (verify link) | ExUnit beyond basics: property tests, integration tests, CI ergonomics | 2 |
| Property-Based Testing with PropEr, Erlang and Elixir (Hébert) — pragprog.com/titles/fhproper/ (verify link) | Generators, shrinking, and how to find properties worth testing | 3 |
| Designing Elixir Systems with OTP (Gray & Tate) — pragprog.com/titles/jgotp/ (verify link) | Opinionated patterns for data layers, boundaries, and testable OTP design | 3 |
| Metaprogramming Elixir (McCord) — pragprog.com/titles/wmmeta/ (verify link) | Macros from quote/unquote to DSL construction. Short, dense | 3 |
| Real-Time Phoenix (Slack) — pragprog.com/titles/srtphoenix/ (verify link) | Channels, PubSub, and pushing state to many clients at once | 2 |
| [Programming Phoenix LiveView (DeBenedetto)](https://pragprog.com/titles/liveview/programming-phoenix-liveview/) | LiveView end to end: assigns, components, stateful/stateless split | 2 |
| Phoenix in Action, 2nd ed. (Lessel) — manning.com (verify link) | Phoenix from zero through production patterns; gentler than Programming Phoenix | 1 |
| Functional Web Development with Elixir, OTP, and Phoenix (Halvorsen) — pragprog.com (verify link) | Processes-first web modeling: GenServers as domain objects | 2 |
| Concurrent Data Processing in Elixir (Gospodinov) — pragprog.com (verify link) | GenStage, Broadway-style pipelines, backpressure done concretely | 2 |
| Elixir Patterns (de la Cruz & Miller) — elixirpatterns.dev (verify link) | Modern, pragmatic patterns from two production Elixir leads | 3 |
| The Little Elixir & OTP Guidebook (Haidar) — manning.com (verify link) | Compact OTP walkthrough: supervisors, tasks, GenServer patterns | 1 |
| Programming Erlang, 2nd ed. (Armstrong) — pragprog.com/titles/jaerlang2/ (verify link) | The creator's Erlang book — read to understand idioms Elixir inherited | 3 |
| Designing for Scalability with Erlang/OTP (Cesarini & Vinoski) — O'Reilly (verify link) | Graduate-level OTP: behaviours from the Erlang side, distributed design | 3 |
| Erlang/OTP in Action (Logan, Merritt, Carlsson) — manning.com (verify link) | Building an OTP application skeleton step by step; aging but structurally excellent | 2 |

⚠️ PragProg title slugs change across editions (`phoenix14` may point at a newer edition landing page). Verify the slug resolves to the edition you mean before citing in user-facing docs.

## Blogs & sites

Long-form signal; the first four are the core reading set.

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [ferd.ca](https://ferd.ca) | Fred Hébert: BEAM internals, operations, language design essays. "It's About the Guarantees" is required reading on concurrency | 3 |
| [The Erlangelist (Saša Jurić)](https://theerlangelist.com) | Long-form Elixir/OTP engineering; process-oriented design series | 2 |
| [Dashbit blog](https://dashbit.co/blog) | Core-team posts: Elixir releases, types, Nx/Livebook, upgrade guides | 2 |
| [Fly.io Phoenix Files](https://fly.io/phoenix-files/) | Practical Phoenix/LiveView/OTP how-tos, deployment-focused | 2 |
| Underjord (Lars Wikman) — underjord.io | Production Elixir, community essays, tooling critiques; strong "how real projects think" voice | 2 |
| AppSignal blog — appsignal.com/blog (verify link) | Wide ecosystem coverage: observability, pattern matching, periodic deep dives | 1 |
| DockYard blog — dockyard.com/blog (verify link) | Phoenix/LiveView consulting posts; strong component-pattern pieces | 2 |
| Erlang/OTP team blog — blog.erlang.org (verify link) | Release notes and OTP feature announcements straight from the OTP team | 2 |

## Video

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| ElixirConf talks on YouTube | The fastest survey of current ecosystem practice; search the year + topic (verify channel link) | all |
| Code BEAM talks on YouTube | Pan-BEAM internals and distributed-systems talks (verify channel link) | 2 |
| Elixir Streams (Velasco) — elixirstreams.com (verify link) | Short practical LiveView/Phoenix screencasts | 1 |

## Communities & news

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [Elixir Forum](https://elixirforum.com) | The community hub: Q&A, announcements (every release has an official thread), library showcases. Search it before debugging novel errors | all |
| [ElixirWeekly](https://elixirweekly.net) | Weekly email digest of blog posts, releases, jobs | all |
| Elixir Slack | Real-time help; invite/links via elixir-lang.org community page (verify link) | all |
| Elixir Status — elixirstatus.com (verify link) | Community link aggregator for posts and experiments | 1 |
| [Elixir School](https://elixirschool.com) | Free multilingual lesson track: basics → advanced → OTP | 1 |
| r/elixir — reddit.com/r/elixir | Reddit feed: news, showcase threads, occasional deep discussions | 1 |
| Stack Overflow — stackoverflow.com/questions/tagged/elixir | Indexed Q&A archive; strongest for older, settled questions | all |

## Podcasts

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| Thinking Elixir — thinkingelixir.com (verify link) | News + interviews; release specials with core team members | 1 |
| Elixir Outlaws — elixiroutlaws.com (verify link) | Community veterans, opinionated design talk | 2 |
| BEAM Radio — beamradio.community (verify link) | Pan-BEAM (Erlang, Gleam, Elixir) internals and ecosystem | 2 |
| Elixir Mix — devchat.tv (verify link) | Long-running interview show; good historical survey of library authors | 1 |

## Conferences

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [ElixirConf](https://elixirconf.com) | The flagship Elixir conference; talks are the fastest survey of current ecosystem practice | all |
| Code BEAM (Europe/America) — codesync.global (verify link) | Pan-BEAM: Erlang/Elixir/Gleam internals, distributed systems | 2 |
| Gig City Erlang — gigcityerlang.com (verify link) | Chattanooga Erlang/Elixir conference; deep technical single-track format | 2 |
| EmpEx (Elixir conference series) — empex.co (verify link) | Regional Elixir conferences; solid mid-size talk recordings | 2 |

## GitHub orgs & repos

Read source here when docs run out; the listed orgs hold the core stack.

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [github.com/elixir-lang](https://github.com/elixir-lang) | The language, mix, registry, iex, and official docs site source | 2 |
| [github.com/erlang/otp](https://github.com/erlang/otp) | OTP itself: `lib/kernel`, `lib/stdlib`, ERTS. Reading `gen_server.erl` clarifies every behaviour | 3 |
| [github.com/phoenixframework](https://github.com/phoenixframework) | Phoenix, LiveView, Phoenix Ecto helpers, plug | 2 |
| [github.com/elixir-ecto](https://github.com/elixir-ecto) | Ecto core, postgres/MySQL adapters, migration machinery | 2 |
| [github.com/dashbitco](https://github.com/dashbitco) | nimble* libs (pool, subscriber), broadway, mox, ecto conveniences | 2 |
| [github.com/elixir-nx](https://github.com/elixir-nx) | Nx, EXLA, Scholar, Livebook — numerical/ML side of the ecosystem | 2 |
| [github.com/absinthe-graphql](https://github.com/absinthe-graphql) | The Elixir GraphQL stack (absinthe, plug, phoenix integration) | 2 |
| [github.com/commanded](https://github.com/commanded) | Commanded CQRS/ES framework built on Ecto + PubSub | 3 |
| [github.com/hexpm](https://github.com/hexpm) | Hex package registry, hexpm server, hex client | 2 |
| [github.com/elixir-lsp](https://github.com/elixir-lsp) | ElixirLS — the long-standing language server | 2 |
| [github.com/erlef](https://github.com/erlef) | EEF working-group repos: security, ecosystem tooling | 2 |
| [github.com/elixir-school](https://github.com/elixir-school) | Elixir School lesson sources and community projects | 1 |
| [github.com/h4cc/awesome-elixir](https://github.com/h4cc/awesome-elixir) | The classic curated list: find libraries by category before reinventing | 1 |

## Core ecosystem libraries

Know these before writing custom infrastructure; each is the de facto standard in its slot.

| Library | What/Why | Level |
| :--- | :--- | :--- |
| Oban — github.com/sorentwo/oban | Postgres-backed job queue; replaces Redis-backed queues in most stacks | 2 |
| GenStage / Flow — hexdocs.pm/genstage | Backpressured producer-consumer pipelines; Flow for windowed parallel collection | 3 |
| Telemetry — github.com/beam-telemetry/telemetry | The instrumentation contract for the whole ecosystem — emit/handle events | 2 |
| Req — github.com/wojtekmach/req | Modern HTTP client with retries, plugins; successor of choice over HTTPoison | 2 |
| Finch — github.com/sneako/finch | High-throughput HTTP pool (under Req); pool sizing matters here | 3 |
| Mox — github.com/dashbitco/mox | Concurrent, explicit dependency mocks — the testing standard | 2 |
| Bypass — github.com/PSPDFKit-labs/bypass (verify link) | Spin up a real local HTTP endpoint for external-call tests | 2 |
| Credo — github.com/rrrene/credo | Static analysis / style linting; gate on majors | 2 |
| Dialyxir — github.com/jeremyjh/dialyxir | Dialyzer wrapped for mix; success typing checks | 3 |
| Sobelow — github.com/nccgroup/sobelow | Phoenix-specific security static analysis (XSS, SQLi, config) | 3 |
| Livebook — github.com/livebook-dev/livebook | Interactive notebooks on the BEAM — prototyping, docs, teaching | 1 |
| Swoosh / Bamboo — github.com/swoosh/swoosh, github.com/thoughtbot/bamboo | The two email stacks; pick one per app, adapter-based | 2 |
| Redix — github.com/whatyouhide/redix | Redis client; usage implies a caching/queue design review | 2 |

## AI-agent tooling

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [Tidewave](https://tidewave.ai) | MCP server for Phoenix/LiveView projects: an agent can inspect logs, run code, and drive the running app during development | 2 |
| HexDocs MCP semantic search (verify link: github.com/elixir-lang/hexdocs-mcp) | Gives an agent semantic search over HexDocs so it cites real signatures instead of hallucinating them | 2 |
| Phoenix 1.8 ships `AGENTS.md` | `mix phx.new` since 1.8 emits an `AGENTS.md` with app-specific guidance — read it before assuming anything about the generated app; see phoenixframework.org (verify link) | all |
| [Expert](https://expert-lsp.org) | The official Elixir language server (RC as of mid-2026): compile diagnostics, go-to-definition — the substrate editors and agents read through. Absorbed Lexical and Next LS | 2 |
| [ElixirLS](https://github.com/elixir-lsp/elixir-ls) | Maintained fallback LSP: dialyzer integration, debugger; the safe default until Expert stabilizes | 2 |

✅ When dropped into an unfamiliar Phoenix repo, check for a generated `AGENTS.md` and `.mcp.json` before writing tooling of your own — the project may already be agent-instrumented.

## Package & source tools

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| [hex.pm](https://hex.pm) | Package registry: versions, downloads, deps graph, docs links — the first stop for "is this library maintained?" | all |
| HexDocs full-text search | hexdocs.pm search covers every package's docs at once — faster than grep across vendored deps | all |
| HexDiff — hexdiff.pm (verify link) | Side-by-side diff of two package versions — review dependency upgrades in seconds | 2 |
| Bootlin Elixir cross-reference — elixir.bootlin.com/elixir/latest/source (verify link) | Hyperlinked stdlib source with click-through definitions, no clone needed | 3 |

## Changelogs & version trackers

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| Elixir CHANGELOG — github.com/elixir-lang/elixir/blob/main/CHANGELOG.md | Per-version changes; the source of truth for upgrade notes | 2 |
| Phoenix CHANGELOG — github.com/phoenixframework/phoenix/blob/main/CHANGELOG.md | Framework changes incl. generator behavior (AGENTS.md emission, layout changes) | 2 |
| OTP release notes — linked from erlang.org/downloads | Per-OTP-version features/removals (verify deep link) | 3 |

## Cheatsheets

| Resource | What/Why | Level |
| :--- | :--- | :--- |
| HexDocs cheat-sheet pages | Packages may ship a "Cheat sheet" page rendered on HexDocs (check a package's docs sidebar; Ecto has a good one) — fastest ref for a library you already know (verify link) | 2 |
| [devhints.io/elixir](https://devhints.io/elixir) | One-page Elixir syntax cheatsheet — best for sigil/argument syntax reminders mid-task | 1 |
| Etudes for Elixir (Eisenberg) — free online | Exercise-driven practice book; good for deliberate syntax drilling (verify link) | 1 |

## Which doc answers which question

Route questions to the canonical source instead of inferring.

| Question shape | Open this |
| :--- | :--- |
| "Why is my process slow / memory ballooning?" | Efficiency Guide + Erlang in Anger |
| "How should this supervision tree be shaped?" | OTP Design Principles + Elixir in Action ch. on supervision |
| "What exactly changed/deprecated in Elixir 1.x?" | compatibility-and-deprecations page |
| "Can this float hold money?" | Efficiency Guide (arithmetic) → no; Decimal, always |
| "What can the new type checker prove about this function?" | Gradual set-theoretic types doc + arXiv paper |
| "Why did the scheduler stall / why is GC eating CPU?" | The BEAM Book (scheduler & GC chapters) |
| "How do I debug a leak in prod?" | Erlang in Anger (recon workflow) |
| "NIF vs port vs external node?" | Erlang Programming Examples (Interoperability) |
| "What property should this serializer satisfy?" | PropEr book (property-finding chapters) |
| "How does the release directory work?" | Erlang System Principles + `mix release` docs (hexdocs.pm/mix) |
| "Is this race actually possible?" | It's About the Guarantees + Elixir Forum thread on message ordering |
| "Where do I ask a human?" | Elixir Forum (searchable), then Elixir Slack |

## Learning paths

| Level | Resource 1 | Resource 2 | Resource 3 |
| :--- | :--- | :--- | :--- |
| Beginner | Elixir Getting Started guide | Elixir School | Programming Elixir ≥1.6 |
| Intermediate | Elixir in Action, 3rd ed. | Programming Phoenix ≥1.4 | OTP Design Principles |
| Advanced | Armstrong 2003 thesis | The BEAM Book | Erlang in Anger |

If you only read one per level:

- **Beginner:** Elixir in Action (parts 1-2) — fastest honest path from syntax to OTP thinking.
- **Intermediate:** Elixir in Action (part 3) + the Mix/OTP tutorial track — architecture and supervision in practice.
- **Advanced:** Armstrong's thesis — everything later is footnotes on it.

## Citing & maintenance

✅ Cite the canonical doc when one exists: "per the OTP Design Principles, error kernels..." — not "a blog post said...". External deliverables should carry a working link; in-repo references may use bare names (self-containment rule).

❌ Do not cite an unverified URL in user-facing output. "(verify link)" above means the URL was written from memory and unconfirmed — check it before it leaves the repo.

- Links rot: pragprog slugs change with editions, HexDocs re-hosts language docs, conference sites move. **Verify a link before citing it in external or user-facing deliverables.**
- Unmarked links above were verified 2026-09-02; links marked "(verify link)" were written from memory and not confirmed.
- When a verified replacement is found, update the row here rather than patching the consuming document.
