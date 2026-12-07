# P0 Release Gate

Candidate commit: `a42194cae68d23cfcedcb5ef0aa75dba33706554` (documentation-only binding update follows); current branch: `fix/p0-release-stabilization`; baseline SHA: `00ccf104400392c4f1b0581f06ac4ddda6947b90`.

| Gate | Decision |
|---|---|
| Repository engineering release gate | NOT EVALUATED |
| Synthetic UAT readiness | READY (infrastructure only) |
| Formal target-environment UAT | NOT EXECUTED |
| Production release | NO-GO |

## Required before release

- Commit and record the final candidate SHA, image digests, Flyway version, OpenAPI contract version, and SBOMs.
- Pass quality and security workflows on that exact SHA, including Trivy and CodeQL.
- Complete backend Java 25 integration, browser/Axe, compatibility, tenant-isolation, and clinical-safety regressions.
- Execute and evidence an isolated backup/restore drill.
- Obtain Product, Clinical Safety, Security, Privacy/Data Protection, and Operations approvals.

Automated smoke success is not production acceptance.
