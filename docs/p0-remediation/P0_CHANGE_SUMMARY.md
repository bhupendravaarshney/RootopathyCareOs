# P0 Change Summary

## Code changes

- `backend/pom.xml`: raised both Jackson generations and the Guava/Snappy managed versions to patched floors without changing application architecture.
- `frontend/package.json`: raised Vite, ESLint, TypeScript ESLint, and Vitest; pinned patched transitive security floors.
- `frontend/package-lock.json`: regenerated with npm and validated by clean installation.
- `frontend/tests/e2e/prototypes.spec.ts`: scoped the duplicate-name heading assertion to the page-level `h1`, fixing the tablet strict-mode failure.
- `backend/Dockerfile`: refreshed the pinned official Distroless Java 25 Debian 13 runtime digest after Trivy reported fixed OS vulnerabilities in the previous digest.
- `frontend/Dockerfile`: refreshed the pinned official Nginx Alpine runtime to 1.30.8 and added a final-stage `apk upgrade --no-cache` so the image consumes the fixed Alpine BusyBox, OpenSSL, and zlib packages.
- `.github/workflows/quality.yml` and `.github/workflows/security.yml`: added bounded Maven Resolver/Wagon retry settings for transient Maven Central throttling, preserving fail-closed workflow behavior and existing contract checks.
- `docs/p0-remediation/*`: added commit-bound audit, register, security/database verification, recovery runbook, UAT report, test report, release gate, and change summary.

## Regression risk

Dependency updates can affect serialization, generated API tooling, bundling, linting, and test execution. The first incompatible cross-spawn major override was removed; generated API verification, frontend tests, typecheck, lint, formatting, and production build pass after the compatible correction.

## Non-production statement

No production deployment, merge, force-push, live-data restore, external provider activation, or clinical policy change was performed. No pull request was created because the candidate still requires hosted security/integration evidence and owner approvals.
