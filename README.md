# Everton Resende

**AI Engineer · Forward Deployed Engineer (FDE)** · 7+ years in software engineering (Python, TypeScript, Node.js)

Pará de Minas, MG, Brazil · Remote (UTC-3) · Focused on a dedicated full-time role (CLT or B2B/PJ)

[evertonresende.com/en](https://evertonresende.com/en) ([PT](https://evertonresende.com)) · [CV (EN)](https://evertonresende.com/cv-everton-resende-en.pdf) · [CV (PT)](https://evertonresende.com/cv-everton-resende.pdf) · [LinkedIn](https://linkedin.com/in/evertonresende) · [contato@evertonresende.com](mailto:contato@evertonresende.com)

<sub>Languages: Portuguese (native) · English (strong technical reading and writing; speaking in development)</sub>

---

## Production systems

Client repositories are private; architecture, trade-offs and measured outcomes are documented in the case studies:

- **[Coppay](https://evertonresende.com/en/projects/coppay)** *(Fintech · Credit & BaaS)*
  - **Business:** Credit analysts needed to underwrite loans from real Central Bank debt (SCR) without paying for duplicate bureau queries, while keeping a digital account compliant in production.
  - **Decisions & trade-offs:** Cloudflare Workers BFF with per-CPF locking and 30-day reuse + fixed-schema LLM credit review (`gpt-oss-120b`) assisting analysts without deciding alone; Cronos→Asaas BaaS migration with idempotent webhooks blocking duplicate charges/retries and immutable audit logs.
  - **Result:** Estimated `~R$ 0.01`/review (30-day reuse, `100`/day cap), mobile app live on both stores, and Asaas BFF backed by `61` test files (`80%` coverage).

- **[Tazz](https://evertonresende.com/en/projects/tazz)** *(Mobility · Scale & Support Agent)*
  - **Business:** ~335 support messages/day across 5 channels with 80%+ human escalation, slow fallback and a GCP backend hitting its 20 vCPU regional quota.
  - **Decisions & trade-offs:** Separated per-conversation state in Durable Objects (fencing tokens, Circuit Breaker) from a stateless runtime with 5-layer guardrails and a calibrated judge (`55/55`) — intentionally skipping vector RAG in favor of ~5 KB of curated docs; migrated `100+` Cloud Functions to `8` Cloudflare Workers in `~47.5 h` and shipped Pix flows over a double-entry ledger.
  - **Result:** Evals rose **`10 → 23/31`** (same model), human handoffs fell **`80.6% → 38.7%`**, KB accuracy reached **`100%` (`48/48`)**, and fallback latency dropped **`33s → 3s`**.

- **[Davions](https://evertonresende.com/en/projects/davions)** *(SaaS for photographers)*
  - **Business:** No-code product (Lovable) hitting multi-tenant reliability, Pix escrow and LLM unit-economics limits.
  - **Decisions & trade-offs:** Rebuilt into `10` Cloudflare Workers + Supabase RLS + Pix accounting escrow proven under PostgreSQL 16 concurrency; built the **Ion** operational agent with 1h Prompt Caching (`5%` read cost), `20×` Haiku→Sonnet routing, writes gated behind explicit human confirmation, per-request cost telemetry enforced in CI, and `admin-mcp` (OAuth 2.1 + MFA).
  - **Result:** Ion running at **`$0.026/turn`** (`p90 $0.065`) backed by **`~13.5k` Vitest + `246` PGlite tests**.

- **[Rota Protegida](https://evertonresende.com/en/projects/rota-protegida)** *(Public sector · School biometrics)*
  - **Business:** Real-time school attendance with parent alerts under strict minor-data (LGPD) rules and a tight public budget where cloud-only facial recognition broke unit economics.
  - **Decisions & trade-offs:** 3-tier cascade filtering on the edge (camera motion filtering + VPS Python/AuraFace ONNX + Cloudflare Vectorize) and calling AWS Rekognition only in the gray zone with data locked to the Brazil region (LGPD enforced in code); disabled AdaFace after an `862`-event ablation showed zero gain.
  - **Result:** **`17–27×` cheaper** than direct cloud facial recognition, shipped to the municipality with auditable privacy controls and RIPD.

**Additional production systems:** **[Maximus](https://evertonresende.com/en/projects/maximus)** *(healthcare)* — OpenAI Responses API stateful RAG across 3 segregated vector stores, disconnect-resilient SSE and `900s` concurrency leases · **[Dental Smart](https://evertonresende.com/en/projects/dental-smart)** *(healthtech)* — multi-tenant Postgres RLS + thousands of clinical notes transcribed and structured via Whisper + Llama 3.3 70B as dentist-reviewed drafts.

---

## Open source

### Highlighted by cost / market gap

| Repository | Cost / Gap solved | Verified metrics |
|---|---|---|
| **[agente-concierge](https://github.com/evertonresende/agente-concierge)** | Framework-free stateful agent on Cloudflare Workers + DO SQLite — predictable unit economics and safe writes without framework bloat | **`$0.0026/conversation`**, **`1,702` Vitest tests**, evals **`99.4%` dev / `91.7%` SHA-256 holdout**, zero-args commit tool, cross-provider fallback |
| **[hybrid-voice-kit](https://github.com/evertonresende/hybrid-voice-kit)** | Cuts realtime voice API cost by routing routine turns locally before touching cloud models | **`57%` of turns resolved on-device (`92.2%` precision)** via `36 KB` calibrated linear head on `Qwen2.5-0.5B`, `parakeet-v3-int8` WER **`0.049753`** (FLEURS `pt_br`), **`1,170` pytest cases** |
| **[ptbr-wakeword-trainer](https://github.com/evertonresende/ptbr-wakeword-trainer)** | Fills the PT-BR on-device wake-word gap (commercial engines charge per device; OSS ecosystems are English-first) | PyTorch/ONNX/TFLite (jabuti v2, `27.42 h`): **`84.3%` recall** at **`1.386` FA/h**, TFLite/ONNX parity **`1.69e-5`**, `213,889` params (`p50 4.12 ms`), **`372` pytest tests** |

### Complementary engineering proof

- **[agent-evals-demo](https://github.com/evertonresende/agent-evals-demo)** — Eval harness (`40` synthetic cases, `10` adversarial incl. indirect injection & IDOR), numeric guardrail and calibrated judge (`kappa 1.0`, `26` hand labels): **`0` unsafe replies**, **`100%`** intent/handoff/citations, **`$0.37/run`** (`gemini-3.8-flash` + `gemini-4-hydrogen`).
- **[maelstrom-txn-register](https://github.com/evertonresende/maelstrom-txn-register)** — Jepsen Maelstrom `txn-rw-register` in stdlib Python (Lamport LWW + gossip, Read Committed): **`0` anomalies** across `~17k txns/run`.
- **[prova-backend-ia](https://github.com/evertonresende/prova-backend-ia)** — Reference Python AI backend (`FastAPI`, `LangChain`, `LangGraph`, `LangSmith`, `FAISS` + `multilingual-e5-small` semantic search): **`123` offline CI tests**.
- **[devops-thiago/ThrillhouseBot#1429](https://github.com/devops-thiago/ThrillhouseBot/pull/1429)** *(merged OSS PR)* — `+1,377/-61` across `23` Java/Quarkus files adding a context budget planner and indirect prompt-injection fencing for AI PR reviews.

---

## Background

- **Oct 2025 – Nov 2026 · AI Engineer / Forward Deployed Engineer (FDE) · Independent Consulting (B2B)** — Scoped parallel engagements across 6 production products (`Coppay`, `Tazz`, `Davions`, `Rota Protegida`, `Maximus`, `Dental Smart`). Cycle concluded — currently focused on a dedicated full-time role.
- **Nov 2022 – Oct 2025 (3 years) · Software Developer · Softplan** *(CLT, remote)* — Enterprise systems for Public Prosecutor's and Attorney General's Offices (`TypeScript, Node.js, React, SQL, AWS, Docker`), embedded with the product team on problem definition, prioritization, backlog and roadmap; recognized `10×` in Softplayer A+.
- **Nov 2021 – Oct 2022 · Freelance Developer** — Custom web systems and integrations on demand.
- **Nov 2018 – Oct 2021 (3 years) · Software Developer · FAPAM** *(CLT, hybrid)* — Academic portal serving `4,000+` students.

---

## Writing

- **[Anatomy of stateful agents in production: Durable Objects, Prompt Caching and holdout evals](https://evertonresende.com/en/blog/stateful-agents-in-production)** ([PT](https://evertonresende.com/blog/stateful-agents-in-production)) — Five recurring production layers across Tazz, Davions Ion and `agente-concierge` (DO SQLite + fencing tokens, 1h Prompt Caching, anti-poisoning compaction, safe tool writes and SHA-256 holdout evals).

---

## Stack

- **AI, LLMs & Agents:** OpenAI · Anthropic · Gemini · AWS Bedrock · GCP Vertex AI · Workers AI · Stateful & Stateless Agents · RAG & Vector Search (FAISS, Vectorize, Embeddings) · Prompt & Context Engineering · Tool / Function Calling · MCP (OAuth 2.1) · Evals, Guardrails, LLM Observability & LLMOps · LangGraph · LangChain · LangSmith · Agno · Prompt Caching
- **ML, Fine-tuning & Edge:** Fine-tuning · PyTorch · ONNX Runtime · TFLite · Qwen2.5 · Parakeet / Whisper · AuraFace · Wake-word & VAD pipelines
- **Backend, Cloud & DevOps:** Python · TypeScript · Node.js · SQL · FastAPI · Hono · React / Next.js · PostgreSQL / Supabase (RLS) · AWS (Bedrock, Rekognition, S3, Lambda, EC2, Aurora) · GCP (Vertex AI) · Cloudflare (Workers, Durable Objects, Vectorize, AI Gateway) · Docker · Kubernetes · CI/CD (GitHub Actions) · Observability (Sentry, LangSmith) · Claude Code
