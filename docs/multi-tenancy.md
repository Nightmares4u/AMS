# Multi-Tenancy ADR — Treemate AMS

***Treemate** — People-Powered. Tech-Enabled.
Website: https://treemate.us · Brand colours: Navy `#0A1628`, Teal `#0D9488`, White `#FFFFFF`, Light grey `#F4F6F8` · Headings: Plus Jakarta Sans · Body: Inter*

Status: **Proposed / to be Accepted by the architecture owner.**

## Context

`Treemate AMS` forks **Easy!Appointments** (`alextselegidis/easyappointments`), which is a **single-business / single-installation** application with **no tenant primitive**. Treemate needs a true multi-tenant SaaS where many independent businesses share one deployment with strict data isolation.

## Decision

App-level **row-level tenancy**: a `tenants` table, `tenant_id` on every business table, a tenant-aware settings helper (replacing global settings), and tenant resolution from `/book/{businessname}` or custom host. Difficulty: medium.

### Tenant model (shared Treemate convention)
`slug`, `display_name`, `legal_name`, `logo`, `timezone`, `locale`, `currency`, `country`, `tax_ids`, `whatsapp_sender`, `billing_status`.

### Tenant resolution
Resolve the active tenant from host / subdomain / path early in the request lifecycle and bind it to a request-scoped context used by all downstream queries.

### Global vs tenant-scoped data
Reference/system data (currency codes, system setting templates, plugin definitions, base permissions) stays global. All **business** data is tenant-scoped.

## Consequences

- Every business model carries a tenant; every query filters by tenant.
- Unique constraints become tenant-scoped (e.g. names/numbers unique *per tenant*).
- Background jobs, imports/exports, reports, webhooks, and notifications must carry tenant context.
- A tenant-isolation test suite gates all later work.

## Phase 1 scope

This decision is implemented across the **Phase 1 — Multi-Tenant MVP** milestone. See `docs/roadmap.md` and the Phase 1 epic in GitHub Issues.
