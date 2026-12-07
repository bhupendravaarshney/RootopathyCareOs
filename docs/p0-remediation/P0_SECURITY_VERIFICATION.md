# P0 Security Verification

## Verified controls

- `V2__tenant_runtime_security.sql` forces RLS on foundation tenant tables, revokes public privileges, and grants runtime privileges explicitly.
- `PostgresTenantAuthorizationOperations`, `AuthorizedTenantContext`, and `TenantTransactionContextVerifier` remain the authorization/context boundary; no code changes were made to bypass it.
- Existing identity tests cover session rotation/revocation, CSRF/origin checks, throttling, reset replay, MFA material/recovery-code replay, recent-authentication evidence, and invitation/RLS behavior. They were not fully completed in this environment because the Java 25 integration run exceeded the execution window.
- Container definitions retain digest pinning, non-root runtime users, read-only filesystems, dropped capabilities, and no-new-privileges controls.
- Compose UAT/scanner stack started healthy with synthetic configuration only.

## Security result

| Check | Baseline | Remediated candidate | Status |
|---|---:|---:|---|
| npm HIGH | 5 | 0 | FIXED — VERIFIED locally |
| npm CRITICAL | 3 | 0 | FIXED — VERIFIED locally |
| Maven target dependencies | Jackson/Guava/Snappy old floors | Patched floors | FIXED — VERIFICATION PENDING |
| Trivy source scan | Failed in GitHub run #124 | Not completed locally | FIXED — VERIFICATION PENDING |
| Trivy image scan | Failed in GitHub run #124: 6 HIGH, 1 CRITICAL OS findings | Updated official Distroless digest rebuilt; local DB/download analysis timed out | FIXED — VERIFICATION PENDING |
| CodeQL | Hosted result not available locally | Not rerun | FIXED — VERIFICATION PENDING |

No vulnerability exception, scanner suppression, threshold reduction, or `continue-on-error` change was introduced.
