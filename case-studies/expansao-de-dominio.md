# Expansão de Domínio

## Governed Personal Mastery Operating System

Expansão de Domínio is a private engineering project focused on turning source material into traceable learning, practice, assessment, remediation and long-term retention decisions.

The source code remains private. This case study documents the architecture and verified engineering work without exposing credentials, private data or proprietary implementation details.

## The problem

Most learning applications stop at content delivery, quizzes or spaced-repetition reminders. The harder problem is maintaining an evidence trail from the original source to a durable mastery decision:

```text
source material
→ traceable knowledge
→ competencies
→ instruction and practice
→ assessment attempts
→ feedback and retry
→ human review
→ remediation and temporal scheduling
→ retained mastery
```

The system was designed to make every transition inspectable instead of allowing an AI model or background worker to silently mutate learning state.

## Architecture

### Application surfaces

- FastAPI and Python domain cores
- Next.js and strict TypeScript operational interfaces
- PostgreSQL with pgvector
- Docker Compose for local infrastructure
- pnpm workspaces and Turborepo for the web workspace

### Domain boundaries

The application separates knowledge modeling, pedagogy, assessment, retention and operational control. Contracts are explicit so that generation, review, scheduling and promotion do not collapse into one opaque pipeline.

### Durable background operations

Long-running and recoverable work is modeled with:

- scheduled jobs
- leases
- retries and backoff
- notification outbox
- dead-letter paths
- idempotent commands
- expected-revision checks

This prevents duplicate execution, unsafe replay and silent loss when a worker or external dependency fails.

## Human control plane

The operational layer includes:

- identities and organizations
- tenant-scoped operations
- role-based access control
- claims and work leases
- human review decisions
- immutable audit events
- authenticated operations console
- keyset pagination for operational queues

Human review and temporal recovery are governed commands rather than direct table edits. The command layer validates organization scope, roles, write controls, idempotency and revision expectations before state changes are accepted.

## AI governance

AI-assisted outputs are treated as proposals with evidence and lifecycle state. The architecture distinguishes:

- generated from approved
- implemented from operational
- retryable failure from terminal failure
- automated decision from human override
- current evidence from retained mastery

This is the central design rule of the project: intelligence is useful only when its authority and evidence are explicit.

## Quality evidence

The latest documented full repository gate included:

- 993 Pytest tests passing
- 77 web unit tests passing
- mypy across 249 files with zero errors
- Ruff across 367 files
- TypeScript checks passing
- Next.js production build passing
- smoke validation passing

These numbers represent a documented repository state, not a claim that the product is commercially validated.

## Representative engineering decisions

1. **Idempotency before convenience**  
   Retryable commands use a stable payload hash. Reusing an idempotency key with different input is rejected instead of guessed.

2. **Tenant scope at the command boundary**  
   Organization context is validated before a store mutation is attempted.

3. **Failure paths are domain behavior**  
   Retries, cancellation, replay, backoff and dead-letter handling are designed parts of the product.

4. **Human actions are auditable**  
   Review and recovery decisions are recorded with actor, scope, revision and outcome.

5. **Operational state is paginated and queryable**  
   The control plane is designed for queues that can grow, not just demonstration datasets.

## My role

I designed and implemented the architecture, domain contracts, API surfaces, operational control plane, recovery workflows, test gates and technical documentation.

## Current boundary

- Private source code
- Engineering system under active development
- Strong automated verification
- Not presented as commercially validated

## What this demonstrates

- domain-driven backend design
- governed AI workflows
- durable asynchronous operations
- multi-tenant authorization
- idempotency and concurrency controls
- high-coverage automated verification
- architecture documentation and delivery discipline

[Back to profile](../README.md)
