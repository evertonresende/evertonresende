# Everton Resende

**AI Engineer** — production AI systems (stateful agents, Prompt Caching, CI-gated evals, MCP servers and compact edge models). 7+ years in software engineering across TypeScript, Python, Cloudflare and AWS.

Open to remote work: international B2B contracts or full-time in Brazil (CLT).

[evertonresende.com](https://evertonresende.com) ([EN](https://evertonresende.com/en)) · [CV (EN)](https://evertonresende.com/cv-everton-resende-en.pdf) · [CV (PT)](https://evertonresende.com/cv-everton-resende.pdf) · [LinkedIn](https://www.linkedin.com/in/evertonresende) · [contato@evertonresende.com](mailto:contato@evertonresende.com)

## Production systems

Client repositories are private; architecture, trade-offs and measured results are documented in the case studies:

- **[Coppay](https://evertonresende.com/projects/coppay)** *(Fintech)* — Credit analysis pipeline (`gpt-oss-120b`) crossing CPF bureau data, Central Bank SCR and simulations into a fixed-schema analyst review at ~R$0.01/review (30-day reuse, 100 lookups/operator/day cap), plus Durable Object email triage and an anti-IDOR WhatsApp agent.
- **[Tazz](https://evertonresende.com/projects/tazz)** *(Mobility)* — Stateful multi-channel support agent (Durable Objects + fencing tokens, 9 tools, 5-layer guardrail, calibrated judge 55/55, curated KB) and `tazz-mcp`. Same model, same 31 eval cases: passing cases went from **10 → 23** and handoffs dropped **80.6% → 38.7%**. Also ported 100+ Cloud Functions to 8 Cloudflare Workers (~47.5 h) and shipped the Pix double-entry ledger.
- **[Davions](https://evertonresende.com/projects/davions)** *(SaaS)* — Production **Ion** agent with 1h Prompt Caching, 20× cheaper Haiku → Sonnet routing ($0.026/turn), history/tool-result compaction, human-confirmed writes, CI-enforced `ia_uso` cost metering and an OAuth 2.1 + MFA `admin-mcp` server (`dry_run` → HMAC `confirm_token`).
- **[Rota Protegida](https://evertonresende.com/projects/rota-protegida)** *(Public education)* — 3-tier facial recognition cascade (IP camera SMD → Python/ONNX AuraFace + anti-bias quality gate → Cloudflare Vectorize → AWS Rekognition strictly in the gray zone → human review), cutting estimated cost **17–27×** vs raw Rekognition, with an 862-event AdaFace ablation and LGPD enforced in code.
- **[Maximus](https://evertonresende.com/projects/maximus)** *(Healthcare)* — Clinical multimodal RAG chat (text, image, `gpt-4o-transcribe` voice) for anesthesiologists on the stateful OpenAI Responses API (`gpt-5.4`, 3 segregated `file_search` vector stores, disconnect-resilient SSE, 900s thread lease, `FOR UPDATE SKIP LOCKED` sweeper) plus structured-output TSA practice questions.

## Public code & open-source proof

| Project | Focus | Verified metrics & highlights |
|---|---|---|
| [agente-concierge](https://github.com/evertonresende/agente-concierge) | Stateful agent (Cloudflare Workers + DO SQLite) | Framework-free tool loop, **$0.0026/conversation**, Prompt Caching (`cache_control: ephemeral`), **1,702** Vitest tests, 3-layer evals (**99.4%** dev / **91.7%** SHA-256-sealed holdout), zero-LLM-argument commit tool |
| [hybrid-voice-kit](https://github.com/evertonresende/hybrid-voice-kit) | Hybrid edge voice pipeline (Python, ONNX) | Local wake word/VAD/STT/TTS; frozen 0.5B linear head routes **57.0%** (102/179) locally at **92.2%** precision; `parakeet-v3-int8` WER **0.049753** on 200 FLEURS `pt_br`; **677** tests |
| [ptbr-wakeword-trainer](https://github.com/evertonresende/ptbr-wakeword-trainer) | PyTorch wake-word training (pt-BR) | Speaker-disjoint Piper + Kokoro-82M synthesis, **84.2% recall** at 1.41 FA/h on unseen voices (`jabuti`), streaming TFLite vs ONNX parity **1.14e-5** |
| [agent-evals-demo](https://github.com/evertonresende/agent-evals-demo) | Agent eval harness & CI gate (TypeScript) | 40 synthetic cases (10 adversarial: prompt injection, indirect tool injection, IDOR), numeric grounding guardrail, calibrated judge (26 hand labels) and CI gate — live run (`gemini-3.8-flash` + `gemini-4-hydrogen` judge): **0 unsafe replies**, **100%** intent/handoff/citations, **kappa 1.0**, **$0.37/run** |
| [maelstrom-txn-register](https://github.com/evertonresende/maelstrom-txn-register) | Distributed systems (Python stdlib) | Jepsen Maelstrom `txn-rw-register` node: LWW with per-tx Lamport timestamps + gossip, totally available under partitions with Read Committed (**0 anomalies** across ~17k txns/run) |
| [prova-backend-ia](https://github.com/evertonresende/prova-backend-ia) | FastAPI + LangChain/LangGraph + FAISS | Stateful LangGraph checkpointer + LangSmith tracing + `intfloat/multilingual-e5-small` asymmetric semantic search (`IndexFlatIP`), atomic disk cache, **123** offline CI tests |

### Open-source contribution

- **[devops-thiago/ThrillhouseBot#1429](https://github.com/devops-thiago/ThrillhouseBot/pull/1429)** *(merged PR)* — `+1,377 / -61` lines across 23 Java/Quarkus files: context budgeting (`DiffBudgetPlanner`) and indirect prompt-injection fencing for static analysis alerts in AI pull-request reviews.

## Writing

- **[When not to use an LLM: 1,458 benchmark calls in financial reconciliation](https://evertonresende.com/en/blog/when-not-to-use-llm)** ([PT](https://evertonresende.com/blog/when-not-to-use-llm)) — 1,458 calls (1.1M tokens) across 10 model configs vs deterministic Python `Decimal` rules, plus the same lens on Tazz ADR-08 and Coppay email triage.
- **[Anatomy of stateful agents in production: Durable Objects, Prompt Caching and holdout evals](https://evertonresende.com/en/blog/stateful-agents-in-production)** ([PT](https://evertonresende.com/blog/stateful-agents-in-production)) — 5 production layers across Tazz, Davions Ion and `agente-concierge` (Durable Object + fencing tokens, 1h Prompt Caching, anti-poisoning compaction, safe tool writes, SHA-256 holdout evals).

## How I work

- **Deterministic code first:** when an LLM does not beat deterministic logic, I don't ship one (1,458 benchmark calls across 10 models on financial reconciliation proved deterministic `Decimal` code matched results at $0 and 0 ms).
- **Eval-gated delivery:** verifiable specs before code, isolated git worktrees for parallel execution, cross-model review and green tests/evals before merge.

## Stack

- **AI & Agents:** Anthropic, OpenAI (Responses API), Workers AI · stateful tool loops · Prompt Caching · context compaction · MCP servers (stdio / Streamable HTTP, OAuth 2.1) · guardrails & evals · RAG & FAISS
- **Edge ML:** PyTorch · ONNX Runtime · TFLite · Silero VAD · Parakeet / Whisper · Piper / Kokoro · AuraFace
- **Backend & Infra:** TypeScript · Python · SQL · Cloudflare (Workers, Durable Objects, Queues, D1, R2, Vectorize, AI Gateway) · Postgres / Supabase (RLS) · AWS · Hono · FastAPI · GitHub Actions
