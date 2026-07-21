<div align="center">

# João Matheus Amorim

### Full-Stack Software Engineer · SaaS · AI Agents · Operational Systems

I design and build software for real workflows: multi-tenant platforms, CRM, financial systems,
lead engines, WhatsApp integrations, durable background operations and governed AI products.

<p>
  <a href="https://www.linkedin.com/in/jo%C3%A3o-matheus-70b61196/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:joaomatheus.lab@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/Joao-Matheus-Amorim?tab=repositories">
    <img src="https://img.shields.io/badge/GitHub-Repositories-181717?style=flat-square&logo=github&logoColor=white" alt="Repositories" />
  </a>
</p>

`Magé, Rio de Janeiro, Brazil` · `Product engineering` · `Architecture` · `Automation`

</div>

---

## Start here

<table>
<tr>
<td width="33%" valign="top">

### [Engineering depth](case-studies/expansao-de-dominio.md)

**Expansão de Domínio**

Governed mastery platform with durable jobs, leases, outbox, idempotency, tenant-scoped operations, human review and a documented gate of 993 Pytest tests.

[Read the case study →](case-studies/expansao-de-dominio.md)

</td>
<td width="33%" valign="top">

### [Public product](https://github.com/Joao-Matheus-Amorim/SnapQuest)

**SnapQuest**

Mobile-first card game where real photos become fighters. React Native, Expo, Supabase, private storage, RLS, local-first synchronization and an isolated battle engine.

[Explore the repository →](https://github.com/Joao-Matheus-Amorim/SnapQuest)

</td>
<td width="33%" valign="top">

### [Commercial workflow](https://github.com/Joao-Matheus-Amorim/valentim)

**Valentim**

WhatsApp-first CRM for accounting offices with multi-tenancy, asynchronous document processing, Cloudflare R2, OCR and swappable AI providers.

[Explore the repository →](https://github.com/Joao-Matheus-Amorim/valentim)

</td>
</tr>
</table>

> **Engineering principle:** implemented, tested, operational and commercially validated are different states. I document those boundaries instead of presenting prototypes as finished products.

## What I build

<table>
<tr>
<td width="33%" valign="top">

### SaaS platforms

- Multi-tenant architecture
- Organization isolation
- PostgreSQL RLS
- RBAC and scoped permissions
- Transactional onboarding
- Audit trails

</td>
<td width="33%" valign="top">

### Reliable operations

- Queues and workers
- Retries and backoff
- Leases and idempotency
- Transactional outbox
- Dead-letter handling
- Recovery workflows

</td>
<td width="33%" valign="top">

### Applied AI

- Tool-calling agents
- Persistent memory
- Local and cloud models
- Voice and vision
- Human confirmation
- Governed write actions

</td>
</tr>
</table>

## Public engineering case studies

The source repositories below remain private. These public documents expose architecture, decisions, quality evidence and project boundaries without publishing source code, credentials or business data.

| Case study | What it proves |
|---|---|
| [Expansão de Domínio](case-studies/expansao-de-dominio.md) | Governed AI, domain architecture, durable operations, idempotent commands and high-coverage verification |
| [FamilyFinance](case-studies/familyfinance.md) | Multi-tenant SaaS, organization-aware RLS, granular permissions and transactional onboarding |
| [ImobOps](case-studies/imobops.md) | Complex operational workflows, data scopes, WhatsApp adapters and user-scoped AI tools |

## Selected public projects

<table>
<tr>
<td width="50%" valign="top">

### [SnapQuest](https://github.com/Joao-Matheus-Amorim/SnapQuest)

Mobile-first card game where real photos become fighters and effect cards.

`React Native` `Expo Router` `TypeScript` `Supabase` `RLS`

- Battle engine isolated from UI and persistence
- Supabase Auth and private image storage
- Local-first inventory with authenticated cloud synchronization
- Optional Gemini transformation with deterministic fallback
- Core tests and real RLS validation

</td>
<td width="50%" valign="top">

### [Valentim](https://github.com/Joao-Matheus-Amorim/valentim)

WhatsApp-first CRM for accounting offices and document workflows.

`Fastify` `React` `Prisma` `PostgreSQL` `BullMQ` `R2`

- Multi-tenancy enforced through `officeId`
- ADMIN, STAFF and CLIENT authorization
- Asynchronous media-processing pipeline
- Cloudflare R2 document storage
- Mock, local OCR/PDF and Gemini providers

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Pepê AI](https://github.com/Joao-Matheus-Amorim/pepe-ai)

Personal AI agent with tools, persistent sessions and long-term memory.

`Python` `FastAPI` `Ollama` `ChromaDB` `Voice` `Vision`

- Local and optional cloud model providers
- Persistent profile and conversational memory
- Web search, weather, filesystem and command tools
- API-key-protected REST interface
- Automated tests and provider abstractions

</td>
<td width="50%" valign="top">

### [Pepê Desktop](https://github.com/Joao-Matheus-Amorim/pepe-desktop)

Native desktop client for the Pepê AI backend.

`Tauri` `Rust` `React` `TypeScript` `Vite`

- Native Windows, macOS and Linux shell
- Typed integration with the FastAPI agent backend
- Interface for AI tools, sessions and commands
- Lightweight native packaging through Tauri

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [DL Operational System](https://github.com/Joao-Matheus-Amorim/dl-operational-system)

Internal operating system for lead-generation teams.

`Next.js` `TypeScript` `Supabase` `PostgreSQL` `RLS`

- Dashboard, clients, campaigns, boards, calendar and files
- Typed mock mode for credential-free demonstrations
- Incremental persistence with Supabase Auth and RLS
- Server-side Trello integration boundary
- ADRs, roadmap and technical-debt register

</td>
<td width="50%" valign="top">

### [Health-plan lead platform](https://github.com/Joao-Matheus-Amorim/blog-plano-saude)

Commercial website and lead-conversion platform for a health-plan consultant.

`React` `Vite` `Vercel` `Neon` `Serverless API`

- Quote simulation and structured lead capture
- SEO-oriented content and carrier pages
- Administration and operational lead workflows
- Analytics and conversion-oriented calls to action
- Automated commercial-flow tests

</td>
</tr>
</table>

## Additional private work

<details>
<summary><strong>HS Beauty · Production booking system</strong></summary>
<br/>

A booking and management platform built for a beauty studio in Piabetá, Magé, Rio de Janeiro.

- Public scheduling and dynamic availability
- Protected administration for appointments and services
- React, Express, Prisma and PostgreSQL on Neon
- Rotating JWT refresh flow
- Transactional email fallback chain
- Vercel and Render deployment boundaries

</details>

<details>
<summary><strong>RadarPlan · Zero-cost commercial intelligence</strong></summary>
<br/>

A local lead-intelligence engine for small-business health-plan prospecting.

- Python CLI with public search-provider fallbacks
- Hiring, growth, local-niche and referral-partner signals
- Explainable opportunity scoring
- Optional local Ollama enrichment
- Deterministic fallback rules
- Commercial feedback loop for status and next action

</details>

## Engineering evidence

| Capability | Evidence across the portfolio |
|---|---|
| Multi-tenancy | Organization and office isolation, tenant-scoped routes, RLS and scoped permissions |
| Authorization | RBAC, explicit permission overrides, action permissions and protected administration |
| Durable workflows | Queue workers, retries, leases, idempotency, outbox and dead-letter paths |
| AI governance | Tool allowlists, user-scoped access, confirmation before writes and audit records |
| Testing | Pytest, Vitest, Playwright, RLS integration tests, accessibility and static checks |
| Real operations | CRM, scheduling, finance, lead management and document processing |
| Delivery discipline | Migrations, CI gates, runbooks, ADRs, risk tracking and recovery documentation |

## Technology stack

### Languages and applications

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111111)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white)

### Backend, data and operations

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=111111)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### AI and quality

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

## How I approach a system

```text
Understand the real workflow
        ↓
Define contracts, invariants and security boundaries
        ↓
Deliver one complete vertical slice
        ↓
Validate behavior with tests and operational evidence
        ↓
Document decisions, limitations, risks and recovery paths
        ↓
Iterate without hiding technical debt
```

## Current focus

Building reliable AI-native products whose permissions, evidence, background operations and failure paths are designed as carefully as their interfaces.

<div align="center">

### Software should survive contact with real users, real permissions and real failure paths.

</div>
