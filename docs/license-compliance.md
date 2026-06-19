# License Compliance — Treemate AMS

***Treemate** — People-Powered. Tech-Enabled.
Website: https://treemate.us · Brand colours: Navy `#0A1628`, Teal `#0D9488`, White `#FFFFFF`, Light grey `#F4F6F8` · Headings: Plus Jakarta Sans · Body: Inter*

`Treemate AMS` is a fork of **Easy!Appointments** (`alextselegidis/easyappointments`). Upstream license: **GPL-3.0**.

## ⚠️ GPL-3.0 BLOCKER — resolve before proprietary / on-prem distribution

Easy!Appointments is **GPL-3.0**, confirmed in upstream `composer.json`, `package.json`, and `LICENSE`. This contradicts the original brief's MIT assumption. **Treemate AMS must not be represented as MIT** unless a separate license grant is obtained.

### SaaS hosting implications
Running a modified version purely as a hosted web service (without distributing the software) does **not**, by itself, trigger GPL-3.0's source-distribution obligation. (Note: this is GPL-3.0, not AGPL — there is no network-use clause.)

### On-prem / client distribution implications
If Treemate **ships** a modified AMS to clients (self-host / on-prem), GPL-3.0 **does** require offering the corresponding source of the modified version to those recipients under GPL-compatible terms. This is a hard blocker for a closed-source on-prem product.

### Options (a decision must be recorded here, dated)
1. **Accept GPL obligations** — ship source with on-prem builds, keep AMS modifications GPL-3.0.
2. **Seek a commercial license** from the upstream author/copyright holders.
3. **Choose an alternative base** with a permissive license.
4. **Rebuild the core scheduling service internally** under Treemate's own license.

> **Until this is resolved, proprietary/on-prem distribution of Treemate AMS is BLOCKED.** Legal must review before any client distribution. See issue: *BLOCKER: Resolve Easy!Appointments GPL-3.0 licensing strategy*.

### Decision log
- _YYYY-MM-DD_ — decision pending.
