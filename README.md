# Suraj Phirke

**Full-Stack Engineer — AI products.** Mumbai, open to remote.

I build full-stack products with AI in them — the retrieval layer underneath and the interface on top. Most of my work is a Next.js app with a real backend behind it: auth, multi-tenancy, payments, retrieval, and the operational pieces that keep it running in production.

Currently a **Web Developer Intern at [DialPhone](https://surajphirke.in)** (remote) and founder of **[Dimensity Labs](https://www.dimensitylabs.dev/)**, a small studio shipping client products and AI integrations. Finishing a **BE in AI & Data Science at VCET, Mumbai** — graduating May 2027.

---

## Selected work

### [Chronos](https://github.com/Surajphirke3/Chronos) — multi-tenant SaaS workspace
**[chronosworkflow.vercel.app](https://chronosworkflow.vercel.app/)** · Next.js 16 · React 19 · TypeScript · MongoDB · NextAuth · Groq

An all-in-one workspace for startup teams — projects, docs, automation and AI. The most complete system I've built, and the one I'd most want to be judged on.

The engineering decisions worth discussing:

- **Tenancy shipped without a migration outage.** Multi-tenancy went in behind a dual-read path and a `MULTI_TENANT_ENFORCE` flag, so existing single-tenant data kept working while the new model was validated in parallel.
- **Secrets encrypted at rest** with AES-256-GCM, API keys stored with a pepper rather than bare hashes, webhooks signed, audit logs redacted at write time.
- **The permission model is tested, not assumed.** 18 test suites cover tenancy isolation, RBAC evaluation, invitation flows, key crypto, webhook signing, rate limiting and the billing and automation state machines — the boundaries where bugs are expensive, not the places that are easy to cover.
- **CI gates every PR** — typecheck, unit tests, lint, production build.
- **Phased rollout behind flags.** Governance, billing, integrations and the AI platform each default off, so unfinished subsystems ship without being reachable.
- **Cost control built in** — per-user daily AI request quotas, because an LLM feature without a quota is an unbounded bill.

### [BankingwithAI](https://github.com/Surajphirke3/BankingwithAI) — fintech platform
Next.js · TypeScript · Appwrite · Plaid · Dwolla · Gemini

Multi-bank account aggregation with transaction tracking and AI spend analytics. **Plaid** for bank connectivity and **Dwolla** for ACH payments — most of the real work was token lifecycle and webhook reconciliation rather than UI. **Sentry** across client, edge and server for production observability.

### [Aperio / TraceFlow](https://github.com/Surajphirke3/Aperio) — supply-chain traceability
Next.js · FastAPI · LangGraph · D3.js

Traceability for recycled-material supply chains, manufacturer through recycler. **LangGraph** drives the stateful chain reasoning; D3 Sankey diagrams render material flow. Built at Hackniche 4.0.

### Also
- [CoughLock](https://github.com/Surajphirke3/cough-based-tuberclosis-diagnostic-system) — early TB screening from cough audio, for low-cost pre-diagnostic use
- [AI Voice Detection API](https://github.com/Surajphirke3/AI-voice-detection-API-system-design) — deepfake voice detection service

---

## Experience

**Web Developer Intern**, DialPhone · Nov 2026 – present · remote

**Founder & Technical Lead**, Dimensity Labs · Oct 2025 – present
Lead engineering across client web products and AI integration work. Set the technical standards, repo structure and review process the team builds inside.

**Full Stack Developer Intern**, SurfBoard Ventures · Jun – Sep 2025
Shipped three production products: **OatMeet** (scheduling with availability suggestions and calendar integrations), **KarmaBoard** (community engagement with activity-tied karma), **EdQuest** (gamified learning with XP, leaderboards and analytics).

**Team Lead / Full Stack Developer**, Suraj Automation · Apr 2021 – Dec 2024
Owned the lifecycle of client web platforms — architecture, deployment, iteration. Led sprint planning and technical decisions across concurrent projects, and set the frontend patterns used across all of them.

**Freelance Full Stack Developer** · Nov 2023 – present
5+ production projects end to end, including BankingwithAI. SSR for dashboards, SSG for marketing pages, OpenAI and Gemini integrations tuned for prompt reliability and API cost.

---

## Stack

**Languages** TypeScript · Python · JavaScript · C++
**Frontend** Next.js · React · Tailwind · Framer Motion
**Backend** Node.js · FastAPI · Express · REST · GraphQL
**Data** MongoDB · PostgreSQL · Prisma · Appwrite · Supabase
**Infra** Vercel · AWS · Docker · GitHub Actions
**AI** Anthropic · OpenAI · Gemini · Groq APIs · LangChain · LangGraph · RAG pipelines · MCP

On coding agents: I use Claude Code, Cursor and v0 daily, and I review everything they produce. The interesting part of the job is deciding where the agent is wrong — the architecture and the failure modes are still mine to own.

---

## Other

**Leadership** — Head of Training & Internship, VCET PAT Cell · Head of Social Media & Website, VCET NSDC · web team at GDG on Campus VCET. Previously Technical Head and Technical Co-Head of the Student Council at VIVA College.

**Hackathons** — 15+ national competitions as participant and tech lead, including Nirman '25 (Amity Panvel × Odoo), Hackniche 4.0 and a Google hackathon where we shipped an AI financial-literacy platform on the Gemini API in 48 hours.

---

**[surajphirke.in](https://surajphirke.in)** · [LinkedIn](https://www.linkedin.com/in/suraj-phirke/) · [work@surajphirke.in](mailto:work@surajphirke.in)

Open to full-time and internship roles in full-stack and AI engineering.
