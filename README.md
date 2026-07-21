# João Matheus Amorim

**Full-stack software engineer building SaaS platforms, operational systems and AI-native products.**

I turn real business workflows into software: multi-tenant applications, CRM and internal operations, financial systems, queues and background processing, WhatsApp integrations, governed AI assistants, dashboards, permissions, audit trails and automated quality gates.

My work is centered on a practical rule: **implemented, tested, operational and commercially validated are different states**. I document those boundaries instead of presenting prototypes as finished products.

## What I can build

- Multi-tenant SaaS with organization isolation, RLS, RBAC and scoped permissions
- Full-stack products with Next.js, React, TypeScript, Python and Node.js
- APIs with FastAPI, Fastify and Express, backed by PostgreSQL, Supabase, Neon or Prisma
- Durable workflows with queues, retries, leases, outbox, idempotency and auditability
- AI agents with tool calling, memory, local or cloud LLM providers, voice and vision
- CRM, lead-generation, WhatsApp-first and document-processing workflows
- Automated testing with Pytest, Vitest, Playwright, RLS integration suites and CI gates
- Product documentation with ADRs, roadmaps, risk registers, technical-debt tracking and runbooks

## Selected public projects

### [SnapQuest](https://github.com/Joao-Matheus-Amorim/SnapQuest)

Mobile-first card game where real photos become fighters and effect cards.

- React Native, Expo Router, TypeScript and a Vite web MVP
- Reusable battle engine isolated from UI and persistence
- Supabase Auth, PostgreSQL RLS and private image storage
- Local-first inventory with authenticated cloud synchronization
- Optional Gemini transformation with deterministic fallback
- Static checks, core tests, real RLS validation and CI

### [Valentim](https://github.com/Joao-Matheus-Amorim/valentim)

WhatsApp-first CRM for accounting offices. Clients send documents through WhatsApp while the office operates through a web dashboard.

- Fastify, Prisma, PostgreSQL, React and TypeScript monorepo
- Multi-tenancy enforced through `officeId`
- JWT authentication with ADMIN, STAFF and CLIENT roles
- BullMQ and Redis pipeline for asynchronous media processing
- Cloudflare R2 document storage
- Mock, local OCR/PDF and Gemini AI providers behind one abstraction

### [Pepê AI](https://github.com/Joao-Matheus-Amorim/pepe-ai) + [Pepê Desktop](https://github.com/Joao-Matheus-Amorim/pepe-desktop)

Personal AI agent and native desktop client.

- Python and FastAPI agent backend with persistent sessions
- Local Ollama and optional cloud model providers
- ChromaDB long-term memory and persistent user profile
- Web search, weather, filesystem, vision, voice and command tools
- API-key-protected REST surface and automated tests
- Tauri, Rust, React and TypeScript desktop client for Windows, macOS and Linux

### [DL Operational System](https://github.com/Joao-Matheus-Amorim/dl-operational-system)

Internal operating system for lead-generation teams.

- Next.js App Router, TypeScript, Supabase and PostgreSQL
- Dashboard, clients, campaigns, boards, calendar, briefings and files
- Typed mock mode for demos without external credentials
- Supabase Auth, schema, RLS and incremental real persistence
- Server-side Trello integration boundary and documented migration roadmap

### [Health-plan lead platform](https://github.com/Joao-Matheus-Amorim/blog-plano-saude)

Commercial website and lead-conversion platform for a health-plan consultant in Rio de Janeiro.

- React and Vite frontend deployed on Vercel
- Quote simulation and lead capture
- SEO-oriented content and carrier pages
- Serverless API, Neon database and admin workflows
- Analytics, conversion CTAs and operational lead management

## Private engineering case studies

The repositories below remain private. Their descriptions expose architecture and verified capabilities without publishing source code, credentials or business data.

### Expansão de Domínio · Personal Mastery OS

A governed learning system that converts source material into traceable knowledge, instruction, practice, assessment, attempts, remediation, temporal review and sustained-mastery decisions.

- FastAPI and Python domain cores with Next.js and strict TypeScript web surfaces
- PostgreSQL and pgvector, Docker Compose, pnpm workspaces and Turborepo
- Durable scheduler, jobs, leases, notification outbox, retries, backoff and dead letters
- Human control plane with organizations, RBAC, tenant-scoped operations and immutable audit
- Governed, idempotent commands for human review and temporal recovery
- Keyset pagination, authenticated operations console and same-origin BFF
- Latest documented full gate: **993 Pytest tests, 77 web unit tests, mypy with zero errors, TypeScript and Next.js build passing**

### FamilyFinance · Multi-tenant household finance SaaS

A shared, privacy-aware financial system for couples and families.

- Next.js, React, TypeScript, Tailwind and Supabase
- Organization memberships, active-organization context and `orgSlug` routes
- Organization-aware RLS with legacy owner-based fallbacks removed
- Module, feature and action permissions enforced at runtime
- Transactional onboarding RPCs, audit events and controlled Stripe boundaries
- Unit, MSW integration, architectural guard, RLS and Playwright E2E suites
- Automated Supabase and Vercel delivery after green CI

### ImobOps · Real-estate operations platform

A multi-tenant operating system for rentals, sales and condominium administration.

- Next.js, TypeScript, Supabase, Prisma and PostgreSQL
- Permission model combining roles, explicit overrides and `own`, `team`, `all` data scopes
- Rental billing, installments, transfers, sales pipeline, commissions and condominium operations
- WhatsApp adapters for Evolution API and Meta Cloud API
- Governed AI tools with user-scoped access, dry-run confirmation and append-only audit
- Vitest plus multi-role, multi-browser Playwright and WCAG accessibility coverage

### HS Beauty · Production booking system

A real booking and management platform built for a beauty studio in Piabetá, Magé, Rio de Janeiro.

- React client and Node.js/Express API
- Prisma with PostgreSQL on Neon
- Public scheduling, dynamic availability and configurable working hours
- Protected administration for appointments, services, categories, packages and blocked periods
- Rotating JWT refresh flow and secure CLI-only administrator creation
- Transactional email provider chain, Cloudinary media and Vercel/Render deployment
- Unit tests, CI governance, visual-regression contracts and operational runbooks

### RadarPlan · Zero-cost commercial intelligence

A local lead-intelligence engine for small-business health-plan prospecting.

- Python CLI with multiple public search-provider fallbacks
- Signals for hiring, growth, local business niches and referral partners
- Explainable opportunity scoring and daily prospecting queues
- Optional local Ollama enrichment with deterministic rules as fallback
- Commercial feedback loop for status, renewal month and next action

## Engineering approach

```text
Understand the workflow
→ define contracts and security boundaries
→ ship one vertical slice
→ validate with tests and operational evidence
→ document decisions, risks and limitations
→ iterate without hiding technical debt
```

## Main stack

`Python` · `FastAPI` · `Node.js` · `Fastify` · `Express` · `Next.js` · `React` · `React Native` · `Expo` · `TypeScript` · `PostgreSQL` · `Supabase` · `Prisma` · `Redis` · `BullMQ` · `Tailwind CSS` · `Playwright` · `Vitest` · `Pytest` · `Docker` · `Tauri` · `Rust` · `OpenAI` · `Gemini` · `Ollama` · `ChromaDB`

## Current focus

Building reliable AI-native products whose permissions, evidence, background operations and failure paths are designed as carefully as their interfaces.

## Contact

- [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-matheus-70b61196/)
- [GitHub](https://github.com/Joao-Matheus-Amorim)
