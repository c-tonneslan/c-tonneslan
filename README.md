I'm Charlie, a software engineer in Philadelphia. I build LLM applications (RAG, tool-calling agents, evals) and data-heavy web apps, mostly around civic and urban data: housing, zoning, transit, and city council records. I work mainly in TypeScript, Go, and Python, with some Rust.

Open to remote software engineering roles. Reach me at cst0520@gmail.com.

## AI / LLM work

- **[transit-agent](https://github.com/c-tonneslan/transit-agent)**: a SEPTA rider assistant that combines hybrid RAG over schedule data with tool calls to live SEPTA APIs. It runs on Claude or free on a local model through Ollama. A 25-question eval measures tool choice, retrieval, and answer correctness: qwen3:8b scores 88% correct answers, against 64% for a keyword baseline.
- **[septa-mcp](https://github.com/c-tonneslan/septa-mcp)**: an MCP server that gives AI assistants six SEPTA tools: live next trains, departure boards, train status, alerts, a deterministic station resolver, and keyword search over the GTFS knowledge base. It uses zod-validated schemas, short-lived caching with stale-on-error fallback, and stdio plus Streamable HTTP transports. 65 tests run against both the 2025 and 2026 protocol handshakes.
- **[civic-rag](https://github.com/c-tonneslan/civic-rag)**: hybrid RAG (BM25 plus dense embeddings in SQLite) over Philadelphia City Council records from Legistar. Answers cite their sources and are generated with Claude.
- **[rageval](https://github.com/c-tonneslan/rageval)**: a RAG evaluation harness. Point it at your pipeline and a JSONL gold set, and it reports hit@k, MRR, faithfulness, citation precision, correctness, latency, and cost.
- **[agent-eval](https://github.com/c-tonneslan/agent-eval)**: an agent evaluation framework built from scratch. A plain ReAct loop on the Anthropic SDK (no LangChain) runs 28 tool-use tasks scored by LLM-as-judge (21 of 28 pass). It logs every trajectory, classifies failure modes, and checks the judge against human scores.
- **[asknfl](https://github.com/c-tonneslan/asknfl)**: ask a question in plain English, Llama 3.3 (via Groq) writes DuckDB SQL, and DuckDB-WASM runs it in the browser over about 295,000 NFL plays from 2020–2025. The server never runs a query.
- **[vouch](https://github.com/c-tonneslan/vouch)**: a code reviewer for the mistakes AI-generated code tends to make, such as calls to functions that don't exist and calls with the wrong number of arguments.

## Selected projects

- **[hookshot](https://github.com/c-tonneslan/hookshot)**: a reliable webhook delivery service in Go. It uses a Postgres `SKIP LOCKED` queue with leases, retries with jittered backoff, a circuit breaker, HMAC signatures, and Prometheus/Grafana. A chaos test kills worker processes mid-delivery and loses nothing (2,000 of 2,000 events delivered exactly once, 3 runs out of 3). Load testing found and fixed three Postgres bottlenecks.
- **[merge-odds](https://github.com/c-tonneslan/merge-odds)**: a Chrome extension that shows on GitHub pages whether a repo really merges outside contributors' PRs, which beginner issues are unclaimed, and whether an issue already has a PR. It corrects GitHub's own contributor labels, which make company repos look open to outsiders: VS Code goes from 91% to just 3 of its last 100 PRs coming from outsiders.
- **[civic-philly](https://github.com/c-tonneslan/civic-philly)**: a map of every active housing development, zoning permit, transit project, and capital investment in Philadelphia, joined to census tracts, council districts, property owners, and displacement signals. It also has a public JSON API, RSS feeds for each district, and weekly email digests. Next.js, MapLibre, and PostGIS.
- **[septa-live](https://github.com/c-tonneslan/septa-live)**: a live map of every SEPTA train, with delays, next arrivals, and system alerts.
- **[fourth-down-audit](https://github.com/c-tonneslan/fourth-down-audit)**: grades every NFL 4th-down call from 2018 to 2024. An XGBoost win-probability model trained on 300k plays comes within 0.3% of nflfastR's own model on log-loss, and each coach's score has a bootstrap confidence interval.
- **[littledb](https://github.com/c-tonneslan/littledb)**: an embedded key/value store in Go (~1.5k lines) with a copy-on-write B+tree and crash-safe commits. Write speed is within 5% of bbolt.
- **[airwaves](https://github.com/c-tonneslan/airwaves)**: 5,000 internet radio stations on a 3D globe. "Vibe search" runs MiniLM embeddings in the browser with transformers.js.

## Open source

Bugs and features I shipped into widely-used Go libraries:

- **[jackc/pgx](https://github.com/jackc/pgx)** ([#2554](https://github.com/jackc/pgx/pull/2554), [#2556](https://github.com/jackc/pgx/pull/2556), [#2559](https://github.com/jackc/pgx/pull/2559)). Postgres driver for Go. Fixed a context leak where `connectPreferred`'s fallback dial inherited the already-expired deadline. Preserved the full error chain across `normalizeTimeoutError` so callers can `errors.Unwrap` to the real cause. Added an `ErrConnClosed` sentinel so callers can `errors.Is` the closed-pool case. Three PRs, three merges, all reviewed by jackc.
- **[wailsapp/wails](https://github.com/wailsapp/wails)** ([#5468](https://github.com/wailsapp/wails/pull/5468)). Go + WebView desktop framework. Nil-guarded `Application.Quit` so calling it before `Run()` no longer panics the host app on early shutdown.
- **[nats-io/nats.go](https://github.com/nats-io/nats.go)** ([#2076](https://github.com/nats-io/nats.go/pull/2076)). NATS client for Go. Tightened the JetStream KV key validator so consecutive dots stop sneaking past `keyValid` and `searchKeyValid`, which had been quietly producing unreadable keys.
- **[urfave/cli](https://github.com/urfave/cli)** ([#2328](https://github.com/urfave/cli/pull/2328)). Most-used CLI framework in Go. Pinned down the empty-positional-after-flag case with a regression test I ran into writing a different tool.
- **[gocolly/colly](https://github.com/gocolly/colly)** ([#873](https://github.com/gocolly/colly/pull/873)). Web scraping framework. Dropped a deprecated `rand.Seed` call from `httpBackend.Init` that started warning under Go 1.20+.

**150+ merged PRs across 100+ repos**, including openstates-scrapers, pgx, uutils/coreutils, urfave/cli, kong, sqlglot, and simonw/llm-anthropic. [Full list](https://github.com/search?q=author%3Ac-tonneslan+is%3Apr+is%3Amerged&type=pullrequests).

## Links

- [Portfolio](https://c-tonneslan-portfolio.vercel.app)
- cst0520@gmail.com
