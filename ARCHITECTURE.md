# Architecture

High-level, public-safe view of how Invoiceje is built.

```mermaid
flowchart LR
  Browser --> FE[Next.js app]
  FE -->|session cookie| API[NestJS API]
  Customer[Customer / vendor] -->|token links| FE
  Browser -->|signed upload| S3[(Object storage)]
  API --> PG[(Postgres with RLS)]
  API --> R[(Redis)]
  API --> S3
  API -->|scan| AV[ClamAV]
  API --> Mail[SMTP]
  W[Worker: BullMQ jobs] --> PG
  W --> R
  API -.-> LHDN[MyInvois]
  API -.-> Pay[Payment gateways]
  API -.-> AI[AI provider]
```

## Two packages, three processes

- **API** (NestJS): one module per resource, class-validator DTOs, a permission decorator on each route, and renders document PDFs server-side.
- **Worker** (BullMQ): recurring invoices and journals, dunning, webhook delivery, MyInvois polling, e-mandate collection, scheduled reports, retention pruning.
- **Frontend** (Next.js App Router): the signed-in app, the platform-admin area, a customer portal, public invoice and supplier pages, and marketing pages. Data is fetched through TanStack Query.

## Multi-tenancy: Postgres row-level security

Every business is an organisation, and every tenant table has row-level security enabled and forced. The API connects as a role with no bypass privilege. The tenant is set once per transaction; a code path that forgets it gets zero rows, not another tenant's rows.

## Authentication

Opaque, database-backed sessions (better-auth) with instant revocation, two-factor, passkeys and optional social or OIDC sign-in. API integrators use scoped, hashed API keys. Customer and supplier portals have their own token realms. The frontend only redirects; the API is the authorization boundary.

## Money

Never a floating-point number: fixed-precision in the database, a string on the wire, decimal arithmetic with banker's rounding in code, and rounding to each currency's minor unit. Issued documents are immutable; changes happen by void or credit note.

## Deployment model

Postgres, Redis, S3-compatible storage and SMTP are the only infrastructure, all runnable as containers. Any can be swapped for a managed equivalent without code changes.
