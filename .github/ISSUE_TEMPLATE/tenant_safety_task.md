---
name: "Tenant-safety task (Treemate AMS)"
about: Multi-tenancy / data-isolation work
labels: ["area:multi-tenancy", "area:security"]
---

## Summary

<!-- The tenant-isolation change. -->

## Context

<!-- Which models/queries/endpoints/jobs are affected and the leakage risk. -->

## Scope

<!-- Tables, managers, serializers, reports, jobs in scope. -->

## Acceptance Criteria

- [ ] All affected queries filter by the active tenant
- [ ] No cross-tenant foreign-key / reference assignment is possible
- [ ] Unique constraints are scoped per tenant
- [ ] Two-tenant isolation tests added and passing
- [ ] Background jobs / reports / exports carry tenant context

## Implementation Notes

<!-- Reference docs/multi-tenancy.md. -->
> For distribution-related work, confirm GPL-3.0 implications (`docs/license-compliance.md`).

## Dependencies

<!-- e.g. Tenant model, resolution middleware. -->

## QA Notes

<!-- Attempt cross-tenant access for every path; expect denial. -->

## Phase

Phase 1
