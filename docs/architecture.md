# Architecture — Treemate AMS

***Treemate** — People-Powered. Tech-Enabled.
Website: https://treemate.us · Brand colours: Navy `#0A1628`, Teal `#0D9488`, White `#FFFFFF`, Light grey `#F4F6F8` · Headings: Plus Jakarta Sans · Body: Inter*

`Treemate AMS` (Appointment Management System) is a Treemate fork of **Easy!Appointments** (`alextselegidis/easyappointments`).

## Stack

PHP 8.2+ · CodeIgniter 3 · MySQL · Bootstrap 5 / jQuery · FullCalendar

## Upstream structure

This document summarizes how Treemate builds on the upstream codebase. For full upstream documentation, see the original project docs (links preserved in `README.md`). Treemate-specific additions live behind the multi-tenancy layer described in `docs/multi-tenancy.md`.

- **Backend** — business domain modules/models, the API surface, and background processing.
- **Frontend** — the booking/admin/register/dashboard UI, to be made mobile-first for the salons, clinics, tutoring centres, and service businesses market.
- **Deployment** — Docker-based; see `docs/` and `.env.example`.

## Treemate layers (added across the roadmap)

1. **Multi-tenancy** (Phase 1) — tenant model, resolution, and per-table scoping. See `docs/multi-tenancy.md`.
2. **Pakistan market fit** (Phase 2) — Urdu, PKR, WhatsApp, FBR, local payments, mobile-first UX.
3. **AI layer** (Phase 3) — automation, forecasting/insights, natural-language workflows, with tenant-scoped audit logging.

## Single-business assumptions to remove

The upstream assumes one business per installation (global settings/config, global identifiers). These assumptions are catalogued and removed during Phase 1. See the Phase 1 epic and child issues in GitHub.
