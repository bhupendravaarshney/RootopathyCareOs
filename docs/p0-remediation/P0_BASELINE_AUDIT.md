# P0 Baseline Audit

## Scope and evidence binding

- Baseline commit: `00ccf104400392c4f1b0581f06ac4ddda6947b90`
- Baseline branch: `main`
- Remediation branch: `fix/p0-release-stabilization`
- Baseline worktree: clean (`git status --short --branch` showed no file changes).
- Audit date: 2026-12-07 (Asia/Calcutta).

The baseline is bound to the commit above. Historical claims in repository documents were not treated as current evidence.

## Repository and CI observations

- The repository contains the requested architecture, authorization registries, approved-input verification scripts, architecture tests, Flyway migrations through V117, and pinned container references.
- GitHub Actions security run `46453637049` (`CareOS security #124`, baseline SHA) failed in `source-scan` and `images` on 2026-11-30.
- GitHub Actions Docker Dependabot run `47751319484` failed before producing an update on 2026-12-07. The public run page exposes the updater error but not its detailed log.
- Required workflow files inspected: `.github/workflows/quality.yml`, `.github/workflows/security.yml`, `.github/dependabot.yml`.

## Local baseline execution

| Gate | Result | Evidence / limitation |
|---|---|---|
| Maven dependency tree | PASS | `build/p0-baseline/maven-dependency-tree.txt` |
| Backend Java verification | NOT EXECUTED | Host has Java 17; project requires Java 25. Pinned Java 25 Docker build succeeded. |
| Backend image build | PASS | `docker build --pull ./backend`, image `careos-backend:p0-baseline` |
| npm clean install | PASS WITH ENGINE WARNING | Node 24.13.0; project requires >=24.15.0 <25 |
| npm audit | FAIL | 19 findings: 5 high, 3 critical, 11 moderate |
| Frontend typecheck | PASS | `npm run typecheck` |
| Frontend unit tests | PASS | 15 files, 144 tests |
| Frontend lint | PASS | `npm run lint` |
| Frontend formatting | PASS | `npm run format:check` |
| Frontend production build | PASS | Vite 8.3.0 |
| Frontend architecture | PASS | 4 boundary tests |
| Generated API check | PASS | `npm run api:check` |
| Browser, Compose UAT, compatibility, Trivy, CodeQL, restore drill | NOT EXECUTED | Must be rerun after remediation; some require CI/Linux or Java 25. |

## Baseline dependency findings

Maven resolved Jackson 2.21.6, Jackson 3.1.6, Guava 33.6.0-jre, and Snappy Java 1.1.10.8. These match the historical scanner baseline and are actionable upgrade candidates. The complete Maven tree was generated and inspected for duplicate/conflicting Jackson generations.

npm resolved Vite 8.3.0, source-map-js 1.2.1, cross-spawn 7.0.6, undici 8.12.1, zod below 4.6.6, and Vitest 5.0.0. `npm audit` identified current advisories in these packages and in the TypeScript/ESLint toolchain.

## Required environment blockers

1. Java 25 is not installed on the host. The backend Docker build supplies Java 25 and is the available local route for compilation; full Testcontainers verification requires a Java 25-capable execution environment.
2. Host Node is 24.13.0, below the repository floor of 24.15.0. Frontend gates pass but are not release-grade until rerun on the declared toolchain.
3. GitHub authenticated logs, CodeQL result details, and target deployment credentials are unavailable locally.
