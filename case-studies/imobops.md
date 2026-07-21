# ImobOps

## Multi-tenant real-estate operations platform

ImobOps is a private operating system for rental, sales and condominium workflows. It was designed around the reality that real-estate operations combine financial events, documents, communication, permissions and long-running processes.

The source code remains private. This case study documents the architecture and verified engineering work without exposing credentials, customer data or proprietary implementation details.

## The problem

Real-estate teams often operate through disconnected spreadsheets, messaging apps, documents and manual reminders. The result is duplicated work, weak traceability and unclear responsibility.

ImobOps brings the main operational flows into one tenant-scoped system:

- rentals
- property sales
- condominium administration
- financial events
- commissions
- documents
- WhatsApp communication
- AI-assisted operations

## Architecture

- Next.js
- React
- strict TypeScript
- Supabase
- PostgreSQL
- Prisma
- Tailwind CSS
- shadcn/ui and Radix primitives
- Vitest
- Playwright
- Vercel

The application can run in a typed mock mode without external credentials, which makes demonstrations and interface development possible without pretending mocked behavior is production persistence.

## Multi-tenancy and permissions

The authorization model combines:

- tenant isolation
- roles
- explicit permission overrides
- `own`, `team` and `all` data scopes
- server-side scope enforcement
- interface capability checks

The rule is deliberate: a role provides an initial permission set, explicit permissions can refine it, and the most specific scope determines which records are accessible.

The interface may hide unavailable actions, but server-side enforcement remains the authority.

## Operational modules

Representative workflows include:

- rental billing and installments
- transfers and settlements
- sales pipeline
- commissions
- condominium operations
- document handling
- task and activity tracking
- dashboards and exports

These modules share common identity, tenancy, permission and audit boundaries rather than behaving as unrelated mini-applications.

## WhatsApp integration

The integration layer supports adapters for:

- Evolution API
- Meta Cloud API

Provider boundaries keep the product workflow independent from a single WhatsApp implementation. This reduces coupling and supports local or staged development.

## Governed AI

AI features are designed as tools operating inside the user's existing permission scope.

The model includes:

- OpenAI, Anthropic, OpenRouter and mock providers
- tool calling
- user-scoped data access
- allowlisted operations
- dry-run or confirmation before writes
- append-only `ai_actions` audit

The AI layer does not receive a parallel superuser path. It inherits the authority of the authenticated user and records consequential operations.

## Quality strategy

The repository includes:

- Vitest unit and integration coverage
- multi-role Playwright scenarios
- Chromium and WebKit validation
- accessibility checks with axe
- export validation
- WhatsApp workflow coverage
- authorization scenarios
- complete creation flows

The test strategy focuses on the boundaries where operational systems usually fracture: role differences, browser behavior, external providers and state-changing workflows.

## Representative engineering decisions

1. **Permission wins over role defaults**  
   Roles simplify onboarding, but explicit authorization remains the source of truth.

2. **Data scope is separate from action permission**  
   Being allowed to edit a rental does not imply access to every rental in the tenant.

3. **AI inherits user authority**  
   AI tools cannot bypass tenancy or permission rules.

4. **Writes require confirmation and audit**  
   Consequential AI operations have a reviewable path and append-only evidence.

5. **External providers sit behind adapters**  
   WhatsApp and model providers can change without rewriting the domain workflow.

## My role

I designed and implemented the multi-tenant architecture, permission model, operational modules, provider boundaries, governed AI layer, testing strategy and technical documentation.

## Current boundary

- Private source code
- Advanced product engineering project
- Extensive automated workflow coverage
- Not presented as commercially validated

## What this demonstrates

- complex SaaS product architecture
- tenant and permission modeling
- operational finance workflows
- provider abstraction
- governed AI integration
- cross-browser end-to-end validation
- accessibility-aware delivery

[Back to profile](../README.md)
