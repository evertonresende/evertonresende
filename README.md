# Everton Resende

**AI Engineer** · 7+ years in software engineering (TypeScript, Node.js, Python)

Pará de Minas, MG, Brazil · Remote (UTC-3) · **100% available for a full-time dedicated role** (CLT or PJ/B2B in Brazil, remote; teams interviewing in Portuguese)

[evertonresende.com/en](https://evertonresende.com/en) ([PT](https://evertonresende.com)) · [CV (EN)](https://evertonresende.com/cv-everton-resende-en.pdf) · [CV (PT)](https://evertonresende.com/cv-everton-resende.pdf) · [LinkedIn](https://linkedin.com/in/evertonresende) · [contato@evertonresende.com](mailto:contato@evertonresende.com)

<sub>Languages: Portuguese (native) · English (strong technical reading and writing; speaking in development)</sub>

---

## Production systems

Client repositories are private; architecture, trade-offs and measured outcomes are documented in the case studies:

- **[Coppay](https://evertonresende.com/en/projects/coppay)** *(Credit & BaaS digital account)*
  - **Business:** Manual credit underwriting across multiple bureaus and mobile/BaaS onboarding with strict financial compliance.
  - **Decisions & trade-offs:** Fixed-schema LLM credit review (`gpt-oss-120b`) combining 4 sources (payroll, credit bureau, Central Bank SCR, and simulations) with 30-day reuse; Expo mobile app shipped to both stores; Asaas BaaS BFF built with `webhooks-as-hint`, `AES-GCM`, `safeToRetry` and an immutable audit log; Python WhatsApp agent (Agno + FastAPI) with server-side anti-IDOR.
  - **Result:** Estimated `~R$ 0.01`/review (validated Jun–Jul 2026), BFF backed by `61` test files (`80%` coverage), and anti-IDOR tools validated across `6` live scenarios with simulated tools (including prompt injection; built, not deployed to end users).

- **[Tazz](https://evertonresende.com/en/projects/tazz)** *(Mobility)*
  - **Business:** High human-support escalation rate, slow fallback and legacy Firebase sprawl alongside Pix payment flows.
  - **Decisions & trade-offs:** Stateful agent on Durable Objects SQLite + Postgres fencing token + Circuit Breaker; intentionally skipped RAG in the MVP in favor of a curated knowledge base (ADR-08); 5-layer guardrail + calibrated judge (`55/55`); `tazz-mcp` (OAuth 2.1); migrated `100+` Cloud Functions to `8` Cloudflare Workers in `~47.5 h`; Pix flows with a zero-deps PCI vault.
  - **Result:** Evals rose **`10 → 23/31`**, human handoffs fell **`80.6% → 38.7%`**, KB accuracy reached **`60% → 100%` (`48/48`)**, and fallback latency dropped **`33s → 3s`**.

- **[Davions](https://evertonresende.com/en/projects/davions)** *(SaaS for photographers)*
  - **Business:** No-code (Lovable) product hitting reliability, financial-escrow and LLM unit-economics limits.
  - **Decisions & trade-offs:** Rebuilt into `10` Cloudflare Workers + Supabase RLS + Pix accounting escrow proven under PostgreSQL 16 concurrency; built the **Ion** operational agent with 1h Prompt Caching (`5%` cache-read cost), Haiku → Sonnet routing (`20×` input gap), writes gated behind explicit human confirmation, and AST guards in CI; shipped `admin-mcp` (OAuth 2.1 + MFA + HMAC).
  - **Result:** **`~13.5k` Vitest + `246` PGlite tests**; Ion running at **`$0.026/turn`** (`p90 $0.065`).

- **[Rota Protegida](https://evertonresende.com/en/projects/rota-protegida)** *(School biometrics — municipal government)*
  - **Business:** Cloud facial recognition on raw camera feeds was cost-prohibitive and carried strict minor-data (LGPD) requirements.
  - **Decisions & trade-offs:** Built solo (`637` commits) as a 3-tier cascade — camera motion filtering (`~28k → ~300–800 frames/day`), AuraFace ONNX on VPS + Cloudflare Vectorize, and AWS Rekognition strictly in the gray zone + human review; disabled AdaFace after an `862`-event ablation (`0` rescues, `45` false rejections); `P5/P95` quality gate, closed-loop anti-lookalike and LGPD enforced in code.
  - **Result:** **`17–27×` cheaper** than direct cloud facial recognition with auditable privacy controls.

**Additional production systems:** **[Maximus](https://evertonresende.com/en/projects/maximus)** *(healthcare)* — OpenAI Responses API / `file_search` + disconnect-resilient SSE with `900s` thread lease · **[Dental Smart](https://evertonresende.com/en/projects/dental-smart)** *(healthtech)* — multi-tenant Supabase RLS + thousands of clinical notes transcribed and structured via Whisper + Llama 3.3 70B.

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
- **[devops-thiago/ThrillhouseBot#1429](https://github.com/devops-thiago/ThrillhouseBot/pull/1429)** *(merged OSS PR)* — `+1,377/-61` across `23` Java/Quarkus files adding a context budget planner and indirect prompt-injection fencing for AI PR reviews.

---

## Background

- **Oct 2025 – Nov 2026 · AI Engineer · Independent Consulting (B2B)** — Scoped parallel engagements across 6 production products (`Coppay`, `Tazz`, `Davions`, `Rota Protegida`, `Maximus`, `Dental Smart`). Engagements concluded; now 100% available for a full-time dedicated role in one company.
- **Nov 2022 – Oct 2025 (3 years) · Software Developer · Softplan** *(CLT, remote)* — Enterprise systems for Public Prosecutor's and Attorney General's Offices (`TypeScript, Node.js, React, SQL, AWS, Docker`), embedded with the product team on problem definition, prioritization, backlog and roadmap; recognized `10×` in Softplayer A+.
- **Nov 2021 – Oct 2022 · Freelance Developer** — Custom web systems and integrations on demand.
- **Nov 2018 – Oct 2021 (3 years) · Software Developer · FAPAM** *(CLT, hybrid)* — Academic portal serving `4,000+` students.

---

## Writing

- **[Anatomy of stateful agents in production: Durable Objects, Prompt Caching and holdout evals](https://evertonresende.com/en/blog/stateful-agents-in-production)** ([PT](https://evertonresende.com/blog/stateful-agents-in-production)) — Five recurring production layers across Tazz, Davions Ion and `agente-concierge` (DO SQLite + fencing tokens, 1h Prompt Caching, anti-poisoning compaction, safe tool writes and SHA-256 holdout evals).

---

## Stack

- **AI & Agents:** Anthropic · OpenAI (Responses API) · Workers AI · stateful tool loops · Prompt Caching · context compaction · MCP servers (OAuth 2.1) · guardrails & evals · RAG / FAISS
- **Edge ML & Voice:** PyTorch · ONNX Runtime · TFLite · Qwen2.5 · Parakeet / Whisper · AuraFace · wake-word & VAD pipelines
- **Backend & Infra:** TypeScript · Node.js · Python · SQL · Cloudflare (Workers, Durable Objects, Vectorize, AI Gateway) · Postgres / Supabase (RLS) · AWS · FastAPI · React · Docker
