## Summary

<!-- What does this PR do? Link the issue: Closes #___ -->

## Changes

-

## Tenant-safety checklist
- [ ] All new/changed queries filter by the active tenant
- [ ] No cross-tenant foreign-key / reference assignment is possible
- [ ] Unique constraints are scoped per tenant (if applicable)
- [ ] Background jobs / reports / imports / exports carry tenant context (if applicable)
- [ ] Tenant-isolation tests added/updated and passing
- [ ] No change misrepresents the GPL-3.0 license or enables non-compliant distribution

## License compliance
- [ ] Upstream Easy!Appointments license notices preserved

## QA / Testing
<!-- How was this verified? -->

## Phase
<!-- Phase 0 / 1 / 2 / 3 / Future -->
