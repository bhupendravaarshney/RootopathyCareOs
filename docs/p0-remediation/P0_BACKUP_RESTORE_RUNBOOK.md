# P0 Backup and Restore Runbook

This runbook is executable for an owner-approved isolated synthetic environment. It was not executed against live patient data.

## PostgreSQL

1. Provision encrypted backup storage with restricted access and retention.
2. Capture `pg_dump` in custom format and WAL/PITR archives using the deployment-approved KMS-managed encryption key.
3. Record database version, Flyway schema version, backup timestamp, checksum, and artifact location.
4. Restore into a new isolated PostgreSQL 18 instance; never overwrite the source during a drill.
5. Apply recovery configuration, verify Flyway history/checksums, then run tenant/RLS, audit, outbox, clinical version, document-reference, and financial integrity checks.

## Redis and object storage

- Redis is operational state: retain the configured persistence/replication policy, restore only into an isolated instance, and verify session revocation and queue semantics.
- Back up private object storage with versioning/retention and encryption. Restore into a separate bucket, verify object digests, tenant-key separation, quarantine state, and document references.

## Application recovery

Redeploy the exact image digests and configuration version, run migrations forward-only, verify `/livez` and `/readyz`, rotate secrets if recovery exposure occurred, and retain audit evidence. Rollback is an image/config rollback only; database rollback is not destructive.

## Targets and status

Proposed owner targets: RPO 15 minutes for PostgreSQL/object storage and RTO 60 minutes for the application stack. These are proposals, not achieved measurements. Restoration drill status: **NOT EXECUTED**; isolated infrastructure and owner approval are required.
