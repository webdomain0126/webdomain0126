<img src="banner.svg" alt="Tisa Akhter, Full-Stack Engineer: Rust, Go, Next.js" width="100%">

## Hi, I'm Tisa 👋

**Full-stack engineer with a backend focus: I build reliable webhook and job systems in Rust and Go, and ship them tested. I also created my own programming language, Zuno.**

Every project below is released, runs with one command, and has been publicly code-reviewed by experienced engineers on the Rust and Go forums. I care about software that is tested, measured, and honest about its trade-offs.

## 📌 At a glance

- **Zuno (Rust):** my own programming language, **published on crates.io** (v0.1.0): exact numbers (0.1 + 0.2 = 0.3), friendly errors, 107 tests; runs on Windows, macOS and Linux ([crates.io](https://crates.io/crates/zuno) · [repo](https://github.com/webdomain0126/zuno-lang))
- **HookForge (Rust):** webhook delivery service. Signed payloads, retries, crash recovery, API keys, SSRF protection. [v0.1.0 released](https://github.com/webdomain0126/hookforge/releases) · Docker image · tested in CI against PostgreSQL 18 · [public code review on the Rust forum](https://users.rust-lang.org/t/feedback-wanted-hookforge-a-webhook-delivery-service-tokio-axum-sqlx-postgres/143990)
- **GoFlow (Go):** distributed job engine. **120+ tests** with the race detector, **~2,900 jobs/sec** benchmarked. [v0.1.0 released](https://github.com/webdomain0126/goflow/releases) · [public code review on the Go forum](https://forum.golangbridge.org/t/feedback-wanted-goflow-a-distributed-job-engine-postgresql-skip-locked-redis-worker-pool/43019)
- **ratewise (Rust):** polite HTTP client, **published on crates.io** (v0.1.0): per-host rate limits, Retry-After aware retries and adaptive speed ([crates.io](https://crates.io/crates/ratewise) · [repo](https://github.com/webdomain0126/ratewise))
- **Open source:** contributor to [XERJ](https://github.com/xerj-org/xerj), a Rust AI search engine: [merged field report, PR #3821](https://github.com/xerj-org/xerj/pull/3821); GoFlow is listed in the [XERJ Corpus Hub](https://hub.xerj.org/corpus/webdomain0126--goflow)
- **Client work:** backend for an AI restaurant growth platform used by UK restaurants ([hungrin.com](https://hungrin.com))
- **Stack:** Rust · Go · PostgreSQL · Redis · Docker · Next.js · TypeScript · GitHub Actions

## ⭐ Flagship work

| Project | What it is |
|---|---|
| [**Zuno**](https://github.com/webdomain0126/zuno-lang) | My own small, friendly programming language, built from scratch: a lexer, a parser and an interpreter. Variables (`let` fixed, `var` changeable), if/else, loops, functions and text. Numbers are exact with no size limit, so 0.1 + 0.2 is exactly 0.3. Errors point to the line and column and suggest fixes ("Did you mean 'price'?"). Safety limits stop runaway programs; every design decision is explained in [DESIGN.md](https://github.com/webdomain0126/zuno-lang/blob/main/DESIGN.md). **Run it:** `cargo install zuno` or [download for Windows, macOS or Linux](https://github.com/webdomain0126/zuno-lang/releases). *Rust · 107 tests · CI on 3 systems* |
| [**HookForge**](https://github.com/webdomain0126/hookforge) | Your app sends an event; HookForge signs it (HMAC-SHA256), delivers it, and retries with exponential backoff until it succeeds or is marked dead after 5 attempts. Workers share one queue with `FOR UPDATE SKIP LOCKED`; leases and a reaper recover jobs from crashed workers. Security: API keys stored as SHA-256 hashes with per-customer endpoint ownership, and SSRF protection (public addresses only, checked at connect time). Per-endpoint rate limits, request size limits, graceful shutdown, automatic migrations. **Run it:** `docker compose up` or [download for Windows](https://github.com/webdomain0126/hookforge/releases). *Rust · Tokio · Axum · SQLx · PostgreSQL* |
| [**GoFlow**](https://github.com/webdomain0126/goflow) | Background jobs through a REST API: stored in PostgreSQL, run by worker pools across many machines. Priorities, scheduled jobs, retries with jitter, heartbeats and crash recovery. Redis for instant wake-ups and rate limiting, and it keeps working when Redis is down. Prometheus metrics. **Run it:** `docker compose up` or [download for Windows](https://github.com/webdomain0126/goflow/releases). *Go · PostgreSQL · Redis · Docker* |
| [**ratewise**](https://github.com/webdomain0126/ratewise) | A Rust library for calling APIs politely, **published on [crates.io](https://crates.io/crates/ratewise)** (`cargo add ratewise`): each host gets a token bucket and a concurrency limit, so requests wait instead of failing. On 429/503 it honours `Retry-After` (or backs off with jitter) and retries; adaptive mode finds a good speed by itself (AIMD). 49 tests. *Rust · Tokio · reqwest* |
| **Hungrin** (client work) | Backend for an AI restaurant growth platform: REST API, MongoDB to PostgreSQL migration, authentication, a live dashboard, and an AI chat grounded in each restaurant's own data. **Live:** [hungrin.com](https://hungrin.com) |
| [**Suomen Polku**](https://github.com/webdomain0126/suomen-polku) | Finnish course for Bangladeshi learners, with lessons in Finnish, Bangla and English. Custom JWT auth and progress tracking. **Live:** [suomen-polku-app.vercel.app](https://suomen-polku-app.vercel.app). *Next.js · TypeScript · Prisma · PostgreSQL* |

**Also here:** [snowflake-data-engineering-pipeline](https://github.com/webdomain0126/snowflake-data-engineering-pipeline) (Python ETL), [crypto-ai-dashboard](https://github.com/webdomain0126/crypto-ai-dashboard) (AI crypto analytics), [fastapi-flask-crud-journey](https://github.com/webdomain0126/fastapi-flask-crud-journey) (REST CRUD APIs).

## 🎯 What makes my work different

Integrations fail in boring ways: the other side is slow, down, or sends the same thing twice. I design for those cases first: retries with backoff, idempotency, signed messages, size limits, and a clear record of every attempt. Then I ask for public review and fix what reviewers find.

## 🛠️ How I work

- Small, finished and tested beats big and unfinished
- I don't trust a test until I've seen it fail
- Every project gets a real README and an honest list of what it can't do yet

## 🧰 Toolbox

**Backend:** Rust · Go · Node.js · Express · FastAPI · Flask · REST APIs · webhooks

**Data:** PostgreSQL · Redis · Prisma · SQL · MongoDB · Snowflake · pandas

**Frontend:** React · Next.js · TypeScript · Tailwind CSS

**DevOps:** Docker · GitHub Actions · Linux/VPS · Vercel · Neon · Git

## 🤝 Work with me

Open to remote backend roles and freelance work. Need reliable webhooks or background jobs in your product? I set up and integrate them, tested and documented.

[LinkedIn](https://linkedin.com/in/freelancertisa) · [Fiverr](https://www.fiverr.com/tisa0126) · webdomain0126@gmail.com
