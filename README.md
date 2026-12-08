# Invoiceje

**Multi-tenant invoicing and light accounting for small Malaysian businesses and their accountants.**

Invoices with gap-free numbering and LHDN MyInvois e-invoicing, quotations with e-signature, purchases, a double-entry ledger with financial statements, payroll, inventory, bank reconciliation, and a personal mode for receipts and tax relief. Signup is closed: a platform admin creates businesses or approves access requests.

```
Multi-tenant  |  RLS-clamped  |  MyInvois-ready  |  Money as decimals
NestJS 12     |  Next.js 16   |  Postgres 16     |  better-auth 1.7
```

## Screenshots

Seeded demo data only.

| | |
|---|---|
| ![Dashboard](assets/screenshots/dashboard.png) | ![Invoices](assets/screenshots/invoices.png) |
| ![Invoice detail](assets/screenshots/invoice-detail.png) | ![Customers](assets/screenshots/customers.png) |
| ![AR aging](assets/screenshots/ar-aging.png) | ![Profit and loss](assets/screenshots/profit-and-loss.png) |

## Who it is for

- Owners of small businesses who invoice customers, pay vendors and need books an accountant can trust.
- Accountants running several client workspaces (practice mode).
- Individuals who snap receipts into expenses and track tax relief (personal mode).
- Developers who integrate through API keys, signed webhooks and a versioned `/api/v1`.

## Features

### Sales
- Invoices and debit notes with gap-free numbering, tax lines, discounts, discount codes and multi-currency (amounts rounded to each currency's minor unit)
- Cash sales printed as receipts, and a point of sale with barcode entry
- Quotations that convert to invoices, with a staff-side e-signature capture
- Sales orders, delivery orders and progress billing
- Recurring invoices on a schedule, and subscriptions
- Credit notes, customer credit and customer deposits, refunds, bad debts and doubtful debts
- Payments, batch receive across many invoices, receipt advice, cheques (deposit, clear, bounce)
- Dunning reminders and a collections view, invoice disputes
- Server-rendered PDFs for invoices, quotations, statements, orders and credit notes
- Public invoice link per invoice (revocable, optional expiry), email-open tracking, customer statements
- Customer portal: invoices, statements and e-mandate sign-up
- Loyalty, referrals, sales agents with commissions and targets

### Purchases and expenses
- Vendors, bills, vendor credits, purchase requests, RFQs, purchase orders, goods receipts and landed cost
- Payment approvals, bank payment files, remittance advice and vendor contracts, subcontracts
- Supplier portal pages for vendors
- Expenses, expense claims, petty cash, and receipt capture with AI-assisted reading (never creates a record on its own)
- Upload malware scanning

### Accounting
- Chart of accounts, manual and recurring journals, opening balances, year-end close
- Trial balance, profit and loss (accrual or cash), balance sheet, cash flow, financial statements and year-end packs
- Fixed assets, leases, loans, amortization, deferred tax, funds, budgets and budget versus actual
- Multi-currency revaluation, consolidation across a group of workspaces, multi-book accounting
- Withholding tax, SST, stamp duty, transfer pricing, tax computation and tax-jurisdiction reports
- Audit tools: audit pack, working papers, confirmation letters, queries and document requests, statistical sampling

### Banking
- CSV bank statement import, auto-match, split lines, rules (match, ignore, split), many-to-many matching and reconciliation export

### E-invoicing
- LHDN MyInvois submission, validation link and cancellation, consolidated e-invoices, self-billed notes, and pulling received e-invoices into bills
- Public MyInvois readiness and e-invoice tools

### Inventory and projects
- Items and stock, warehouses and transfers, stock takes, serial numbers and expiry, assemblies and work orders
- Reorder and stock-aging reports, inventory valuation
- Time tracking and projects

### Payroll
- Employees, pay items, payroll runs and payslips, attendance, leave, bonus
- Malaysian statutory outputs (EA, Form E, CP58) and an employee self-service payslip page

### Reports and insight
- AR and AP aging, revenue, top customers, ratios, variance, what-if, cash forecast, KPI dashboard, anomaly detection, benchmarks
- Custom reports and scheduled report emails, natural-language "ask" over reports
- Dashboard with revenue chart, coming-due and recent invoices

### AI assistance
- Draft an invoice from a plain-English prompt or a forwarded customer email (optional provider)
- Receipt reading with a recorded evaluation set

### Practice mode
- Accountants manage client workspaces, document requests and working papers, and invite clients

### Personal mode
- Snap receipts into expenses, monthly spend, and Form BE tax-relief tracking

### Platform admin
- Create and manage businesses, members and invitations, request-access and migration requests, announcements, support chat, partners, pricing experiments, churn, an audit log and a status page

### Integrations and developer tools
- API keys with scopes and a versioned `/api/v1` with an OpenAPI spec, idempotency keys, keyset paging
- Signed outbound webhooks with retries, replay and test events
- Stripe and Curlec payment gateways, e-mandate collection, inbound email, web push, WhatsApp, marketplace import
- Single sign-in through an optional OIDC provider, passkeys and two-factor sign-in

### Security and operations
- Postgres row-level security on every tenant table, immutable issued documents, an audit log per organisation
- Strict CSP, rate limits backed by Redis, argon2id portal passwords
- Health and metrics endpoints, error log, daily retention pruning, installable PWA with offline fallback
- Role-based permissions with custom roles

## How it is built

A NestJS API and a separate BullMQ worker process share one Postgres database; a Next.js app talks to the API with a session cookie. Money is `numeric(19,4)` in the database, strings on the wire, and decimal arithmetic with banker's rounding in code. See [`ARCHITECTURE.md`](./ARCHITECTURE.md) and [`VERSIONS.md`](./VERSIONS.md).

## What this repository is

The public half of Invoiceje: an architecture and product showcase. The application code lives in a private repository. This repo holds no keys, tokens, credentials, internal URLs or customer data. Interested in running it for your business? Reach out via the contact on this GitHub profile.
