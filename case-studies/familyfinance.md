# FamilyFinance

## Multi-tenant household finance SaaS

FamilyFinance is a private SaaS project for shared financial management between couples and families. It combines collaborative visibility with privacy boundaries, organization-aware permissions and auditable operations.

The source code remains private. This document exposes the engineering decisions and verified capabilities without publishing credentials, private data or proprietary implementation details.

## The problem

Household finance is collaborative, but not every record should automatically be visible or editable by every person. A useful product must support shared goals and reporting while preserving ownership, privacy and organizational boundaries.

The core challenge was not building another expense form. It was defining who can see, create, edit and approve financial data in a shared organization.

## Product model

The system is built around:

- organizations
- memberships
- active-organization context
- organization-scoped routes
- private and shared financial records
- recurring transactions
- financial categories and accounts
- dashboards and operational reporting

Routes use an `orgSlug` context so that the current organization is explicit in the interface and server-side behavior.

## Architecture

- Next.js
- React
- TypeScript
- Tailwind CSS
- Supabase Auth
- PostgreSQL
- Supabase Row Level Security
- Vercel delivery

The application uses transactional onboarding flows so that organization creation, membership creation and initial state are not left half-complete when a request fails.

## Authorization and privacy

Authorization is layered rather than reduced to a single role check.

The model includes:

- organization membership
- module access
- feature permissions
- action permissions
- active organization validation
- organization-aware RLS
- protected server operations

Legacy owner-based fallbacks were removed so that organization scope became the canonical security boundary.

This matters because a UI hiding a button is not authorization. The database and server boundaries must reject cross-organization access even when requests are crafted outside the interface.

## Data and migration discipline

The project uses a long-running migration history to evolve the data model without pretending the first schema was final.

Representative areas include:

- organization isolation
- membership and role evolution
- audit schema
- recurring transactions
- retirement of legacy ownership paths
- permission model expansion
- onboarding RPCs

The database is treated as an enforcement layer, not only persistence.

## Quality strategy

The repository combines several forms of verification:

- unit tests
- MSW-backed integration tests
- architecture guards
- RLS integration tests
- Playwright end-to-end flows
- TypeScript checks
- production builds
- CI delivery gates

RLS validation is tested against disposable remote Supabase environments where required, because mocked authorization cannot prove database policies.

## Representative engineering decisions

1. **Organization scope is explicit**  
   The active organization is carried through routes, server operations and database policies.

2. **RLS is part of the application architecture**  
   Policies are validated as executable security behavior, not treated as deployment decoration.

3. **Permissions are granular**  
   Membership alone does not imply access to every module or action.

4. **Onboarding is transactional**  
   Partial account and organization creation is avoided through database-side operations.

5. **Legacy authorization is removed deliberately**  
   Old owner-based compatibility paths were retired instead of being allowed to become permanent ambiguity.

## My role

I designed and implemented the product architecture, organization model, permission boundaries, RLS strategy, transactional onboarding, testing approach and delivery documentation.

## Current boundary

- Private source code
- Product in beta-stage engineering development
- Automated delivery after green validation
- Not presented as commercially validated

## What this demonstrates

- multi-tenant SaaS architecture
- PostgreSQL and RLS security design
- granular permissions
- transactional onboarding
- schema migration discipline
- full-stack testing
- safe incremental modernization

[Back to profile](../README.md)
