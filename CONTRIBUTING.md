# Contributing to Treemate AMS

***Treemate** — People-Powered. Tech-Enabled.
Website: https://treemate.us · Brand colours: Navy `#0A1628`, Teal `#0D9488`, White `#FFFFFF`, Light grey `#F4F6F8` · Headings: Plus Jakarta Sans · Body: Inter*

Welcome — this guide covers Treemate conventions. Upstream Easy!Appointments contribution notes (if any) are preserved below.

## Workflow
1. Pick an issue (each has Summary / Context / Scope / Acceptance Criteria / Implementation Notes / Dependencies / QA Notes / Phase).
2. Branch from the default branch using `treemate/<short-description>`.
3. Keep PRs focused; fill in the PR template (including the **tenant-safety checklist**).
4. Link the issue and ensure CI / tests pass.

## Labels & milestones
Issues use `phase:*`, `priority:*`, `area:*`, `type:*`, and developer labels (`backend-ready`, `frontend-ready`, `needs-architecture`, `needs-legal-review`, `blocked`). Milestones map to Phase 0–3 + Future.

## Tenant safety (required for all data-touching work)
Multi-tenancy is the core of Treemate. Any change to models, queries, endpoints, jobs, reports, or imports/exports **must** demonstrate tenant scoping:
- Queries filtered by the active tenant.
- No cross-tenant foreign-key/reference assignment.
- Unique constraints scoped per tenant.
- Isolation tests added/updated.

## License
- **Do not remove upstream GPL-3.0 license notices.** Until the GPL strategy is resolved (see `docs/license-compliance.md`), do not represent this code as MIT and do not distribute modified on-prem builds.

## Local setup
See `README.md`, `docs/architecture.md`, and `.env.example`. Junior contributors: start with `good first issue` labelled tickets.
