# Versions

User-visible changes, newest first.

## 2026-12-08
- Quotations: staff can capture a customer's e-signature on a sent quotation; the list shows cards below the xl breakpoint so row actions never scroll off-screen.
- PDFs for invoices, quotations, statements, receipt advices, sales and delivery orders and credit notes are now rendered by the server.
- Amounts round to each currency's minor unit across bills, purchase orders, recurring invoices and the cash forecast; money requests are idempotent.
- Customer and product lists page by cursor.
- Customer-portal passwords use argon2id.
- Accessibility pass: skip link, breadcrumbs, unsaved-changes guard, field labels, route loading states.
- Metrics endpoint for operators.

## 2026-12-04
- Invoice list filters, search and paging run on the server; payment feed pages by cursor.
- Public invoice links can be regenerated, disabled or given an expiry.
- Redis-backed rate limits that fail closed in production.
- Audit rows for payments and voids are written in the same transaction as the change.
- Currency-aware rounding (JPY 0, MYR 2, KWD 3 decimals) and ISO codes for ambiguous symbols.
- Styled dialogs replace browser confirm and prompt; 401 sends you back to sign-in; reduced-motion support.

## 2026-11-25
- Banking: one bank line matches many payments, lines can be split, rules can ignore or split, bills can be paid from a bank debit, reconciliation exports to CSV.
- MyInvois: pull received e-invoices on a schedule, draft bills and vendor credits from them, reject within 72 hours, TIN check, self-billed debit and refund notes.
- Batch receive across invoices with customer credit, deposits and cheque details; receipt advice per payment.

## 2026-11-24
- Personal mode: monthly spend and Form BE tax-relief tracking, receipt snap.
- Single sign-in through an optional OIDC provider.
- Malware scan for uploads, including vendor-portal and expense-claim files.
- Content-Security-Policy enforced with a per-request nonce.
- Payroll: Form E counts and CP8D fields.

## 2026-11-14
- Migration concierge requests, in-app support chat, multi-book accounting, shared template library, Peppol BIS 3.0 export.

## 2026-09
- First version: invoices, payments, quotations, recurring invoices, credit notes, expenses with receipts, dunning, bank reconciliation, audit log, announcements and AI-drafted invoices.
