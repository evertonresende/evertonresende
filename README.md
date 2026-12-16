# Everton Resende

**AI Engineer · Forward Deployed Engineer (FDE)** · 7+ years in software engineering (Python, TypeScript, Node.js)

Pará de Minas, MG, Brazil · Remote (UTC-3) · Dedicated full-time role (CLT or B2B/PJ) · Immediate start · Occasional travel

[evertonresende.com/en](https://evertonresende.com/en) ([PT](https://evertonresende.com)) · [CV (EN)](https://evertonresende.com/cv-everton-resende-en.pdf) · [CV (PT)](https://evertonresende.com/cv-everton-resende.pdf) · [LinkedIn](https://linkedin.com/in/evertonresende) · [contato@evertonresende.com](mailto:contato@evertonresende.com)

<sub>Languages: Portuguese (native) · English (strong technical reading and writing; speaking in development)</sub>

---

## Production systems

Client repositories are private; architecture, trade-offs and measured outcomes are documented in the case studies:

- **[Tazz](https://evertonresende.com/en/projects/tazz)** *(Mobility · Scale & Support Agent)*
  - **Business:** ~335 support messages/day across 5 channels with 80%+ human escalation, a legacy model passing `4/31` eval cases, slow fallback and a GCP backend costing `$1,800/mo` against a `20 vCPU` regional cap.
  - **Decisions & trade-offs:** Separated per-conversation state in Durable Objects (fencing tokens, Circuit Breaker) from a stateless runtime with 5-layer guardrails and a calibrated judge (`55/55`) — skipping premature vector RAG in favor of `~5 KB` of curated docs; migrated `100+` Cloud Functions to `8` Cloudflare Workers in `~47.5 h`, shipped an operational MCP server (`OAuth 2.1 + PKCE`), an Expo app and Pix flows over a double-entry ledger.
  - **Result:** Infra dropped **`$1,800 → $140/mo` (`−92%`)**; evals rose **`4/31` (legacy) → `10 → 23/31`** (same model, `p50 2.0s`); human handoffs fell **`80.6% → 38.7%`**; KB accuracy hit **`100%` (`48/48`)**; fallback latency dropped **`33s → 3s`**.

- **[Coppay](https://evertonresende.com/en/projects/coppay)** *(Fintech · Credit & Digital Account)*
  - **Business:** Credit analysts needed to underwrite loans from real Central Bank debt (SCR) without duplicate paid bureau queries, while keeping the digital account live across financial partner pivots.
  - **Decisions & trade-offs:** Cloudflare Workers BFF unifying `4` data sources with per-CPF `5-min` locking and `30-day` reuse + fixed-schema LLM credit review (`gpt-oss-120b`) assisting analysts without deciding alone; integrated `4` financial partners (`BMP`, `Cronos`, `HBI`, `Asaas`) with a Brazilian fixed-IP relay for GeoIP and idempotent Asaas webhooks; shipped a Python WhatsApp agent (`Agno + FastAPI`, anti-IDOR) and Durable Object email triage.
  - **Result:** Estimated **`~R$ 0.01`/review** (`30-day` reuse, `100`/day cap), mobile app live on both stores, and Asaas BFF backed by **`61` test files (`80%` coverage)**.

- **[Davions](https://evertonresende.com/en/projects/davions)** *(SaaS for photographers)*
  - **Business:** Photographer gallery SaaS born in Lovable needed zero-downtime migration for Brazil/US studios, reliable Pix escrow, capped agent spend and audited admin operations.
  - **Decisions & trade-offs:** Rebuilt into `10` Cloudflare Workers + Supabase RLS + Pix accounting escrow proven under PostgreSQL 16 concurrency; built the **Ion** operational agent with 1h Prompt Caching (`5%` read cost), `20×` Haiku→Sonnet routing, human-confirmed writes, CI-enforced cost telemetry and an admin MCP server (`OAuth 2.1 + MFA`).
  - **Result:** Scaled **`0 → 63` studios (Brazil/US)** with Ion running at **`$0.026/turn`** (`p90 $0.065`), backed by **`~13.5k` Vitest + `246` PGlite tests**.

- **[Rota Protegida](https://evertonresende.com/en/projects/rota-protegida)** *(Public sector · School biometrics)*
  - **Business:** Real-time municipal school attendance and parent alerts under strict minor-data (LGPD) rules and a public budget where raw cloud recognition cost `~R$ 420–680/mo per school`.
  - **Decisions & trade-offs:** 3-tier edge cascade (camera motion filter cutting `~28k → ~300–800 frames/day` + VPS Python/AuraFace ONNX + Cloudflare Vectorize) calling AWS Rekognition only in the gray zone with data locked to the Brazil region (LGPD enforced in code); disabled AdaFace after an `862`-event ablation (`0` gains, `45` wrong rejections).
  - **Result:** **Projected `17–27×` lower cost** than cloud-only recognition, shipped to the municipality with auditable privacy controls and RIPD/DPIA.

- **[Maximus](https://evertonresende.com/en/projects/maximus)** *(Healthcare)* — Pilot with **`7` specialists → `280` anesthesiologists at launch** (`~10` conversations/day); OpenAI Responses API stateful multimodal RAG across **`3` segregated vector stores**, disconnect-resilient SSE, `900s` concurrency leases and `27` Postgres RLS migrations.

- **[Dental Smart](https://evertonresende.com/en/projects/dental-smart)** *(Healthcare · SaaS)* — Scaled **`0 → ~30` active clinics** with **`zero` churn** during tenure; multi-tenant Postgres RLS + **`thousands`** of AI clinical notes (`Whisper + Llama 3.3 70B`) delivered as dentist-reviewed drafts.

---

## Open source

### Highlighted by cost / market gap

| Repository | Cost / Gap solved | Verified metrics |
|---|---|---|
| **[agente-concierge](https://github.com/evertonresende/agente-concierge)** | Framework-free stateful agent on Cloudflare Workers + DO SQLite — predictable unit economics and safe writes without framework bloat | **`$0.0026/conversation`**, **`1,702` Vitest tests**, evals **`99.4%` dev / `91.7%` SHA-256 holdout**, zero-args commit tool, cross-provider fallback |
| **[hybrid-voice-kit](https://github.com/evertonresende/hybrid-voice-kit)** | Cuts realtime voice API cost by routing routine turns locally before touching cloud models | **`57%` of turns resolved on-device (`92.2%` precision)** via `36 KB` calibrated linear head on `Qwen2.5-0.5B`, `parakeet-v3-int8` WER **`0.049753`** (FLEURS `pt_br`), **`1,170` pytest cases** |
| **[ptbr-wakeword-trainer](https://github.com/evertonresende/ptbr-wakeword-trainer)** | PT-BR on-device wake-word training without per-device licensing fees (multi-TTS Piper + Kokoro, ONNX/TFLite export) | PyTorch/ONNX/TFLite (jabuti v2, `27.42 h`): **`84.3%` recall** at **`1.386` FA/h**, TFLite/ONNX parity **`1.69e-5`**, `213,889` params (`p50 4.12 ms`), **`372` pytest tests** |

### Complementary engineering proof

- **[agent-evals-demo](https://github.com/evertonresende/agent-evals-demo)** — Public eval harness (`40` synthetic cases, `10` adversarial incl. indirect injection & IDOR), numeric guardrail and calibrated judge (`kappa 1.0`, `26` hand labels): **`0` unsafe replies**, **`100%`** intent/handoff/citations, **`$0.37/run`** in CI.
- **[maelstrom-txn-register](https://github.com/evertonresende/maelstrom-txn-register)** — Distributed Python node verified under Jepsen Maelstrom (`Read Committed` under partitions): **`0` anomalies** across `~17k txns/run`.
- **[ThrillhouseBot](https://github.com/devops-thiago/ThrillhouseBot/pulls?q=is%3Apr+author%3Aevertonresende)** *(ongoing OSS contributor · Java / Quarkus)* — Evolving the PR review bot across context budgeting, indirect prompt-injection fencing, PostgreSQL-backed OAuth sessions, and review-engine refinements.
- **[prova-backend-ia](https://github.com/evertonresende/prova-backend-ia)** — Reference Python AI backend (`FastAPI`, `LangChain`, `LangGraph`, `LangSmith`, `FAISS` + `multilingual-e5-small` semantic search): **`123` offline CI tests**.

---

## Background

- **Oct 2025 – Nov 2026 · AI Engineer · Independent Consulting (B2B)** *(Remote)* — Scoped parallel deliveries across 6 production products (`Tazz`, `Coppay`, `Davions`, `Rota Protegida`, `Maximus`, `Dental Smart`). Cycle concluded — available immediately for a dedicated full-time role.
- **Nov 2022 – Oct 2025 (3 years) · Software Developer · Softplan** *(CLT, remote)* — Enterprise systems for Public Prosecutor's and Attorney General's Offices (`TypeScript, Node.js, React, SQL, AWS, Docker`), embedded with the product team on problem definition, prioritization, backlog and roadmap; recognized `10×` in Softplayer A+.
- **Nov 2021 – Oct 2022 · Freelance Developer** *(Remote)* — Custom web systems and integrations on demand (full-stack, end-to-end).
- **Nov 2018 – Oct 2021 (3 years) · Software Developer · FAPAM** *(CLT, hybrid)* — Academic portal serving `4,000+` students (`TypeScript, Node.js, React, SQL, AWS, Docker`).
- **Education:** Information Systems — FAPAM (Nov 2018 – Dec 2020).

---

## Writing

- **[Anatomy of stateful agents in production: Durable Objects, Prompt Caching and holdout evals](https://evertonresende.com/en/blog/stateful-agents-in-production)** ([PT](https://evertonresende.com/blog/stateful-agents-in-production)) — Five recurring production layers across Tazz, Davions Ion and `agente-concierge` (DO SQLite + fencing tokens, 1h Prompt Caching, anti-poisoning compaction, safe tool writes and SHA-256 holdout evals).

---

## Stack

- **Backend, Cloud & DevOps:** Python · TypeScript · Node.js · SQL · FastAPI · Hono · React / React Native / Next.js / Expo · PostgreSQL & Supabase (RLS) · SQLite · AWS (Bedrock, Rekognition, S3, Lambda, EC2, Aurora) · GCP (Vertex AI) · Cloudflare (Workers, Durable Objects, Queues, AI Gateway, Vectorize, D1, R2) · Docker · Kubernetes · CI/CD (GitHub Actions) · Observability (Sentry, LangSmith) · Claude Code
- **AI, LLMs & Agents:** OpenAI · Anthropic · Gemini · Stateful & Stateless Agents · RAG & Vector Search (FAISS, Vectorize, Embeddings) · Prompt & Context Engineering · Prompt Caching · Context Compaction & Budgeting · Tool / Function Calling · Structured Outputs · MCP (OAuth 2.1) · Evals & CI Gates · Calibrated LLM-as-a-Judge · Guardrails & Anti-Prompt-Injection · LLM Observability & LLMOps · LangGraph · LangChain · LangSmith · Agno · Unit Economics
- **ML, Fine-tuning & Edge:** Fine-tuning · Edge ML · PyTorch · ONNX · TFLite · Qwen2.5 · Parakeet / Whisper · AuraFace · Automated Testing (Vitest, Pytest)
