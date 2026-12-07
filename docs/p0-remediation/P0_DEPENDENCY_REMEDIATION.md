# P0 Dependency Remediation

Baseline: `00ccf104400392c4f1b0581f06ac4ddda6947b90`.

## Changes

- Maven: Jackson 2 BOM `2.21.6 -> 2.21.7`, Jackson 3 BOM `3.1.6 -> 3.1.7`, Guava `33.6.0-jre -> 33.7.2-jre`, Snappy Java `1.1.10.8 -> 1.1.10.9`.
- npm: Vite `8.3.0 -> 8.4.1`, TypeScript ESLint `8.70.0 -> 8.74.0`, ESLint `10.10.0 -> 10.16.0`, Vitest `5.0.0 -> 5.1.2`.
- npm overrides: patched `brace-expansion 5.1.4`, `cross-spawn 7.1.2`, `source-map-js 1.3.0`, `undici 8.14.1`, and `zod 4.6.7`.
- `frontend/package-lock.json` was regenerated with npm and checked with `npm ci`.

The first trial of `cross-spawn 8.0.0` was rejected because `@hey-api/shared 0.5.0` imports its `sync` export. It was replaced with patched `7.1.2`; generated API verification then passed.

## Evidence

- Baseline npm audit: 19 findings (5 HIGH, 3 CRITICAL, 11 MODERATE).
- Remediated npm audit: zero findings; clean install passed.
- Remediated Maven dependency tree: target versions resolved; Jackson 2 and Jackson 3 remain distinct and converged within their own generations.
- Backend and frontend production images built successfully from pinned bases.
- Frontend typecheck, 144 unit tests, lint, formatting, production build, and generated API check passed.

Final release acceptance still requires the hosted Trivy source/image scans and SBOM artifacts on the candidate SHA.
