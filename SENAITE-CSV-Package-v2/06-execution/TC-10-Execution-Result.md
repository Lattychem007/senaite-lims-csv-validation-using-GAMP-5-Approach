# TC-10 — Execution Result (PASS — by rationale)

## Backup & recovery · REQ-10 · R-10 (Medium) · FS-10

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Plone/Zope, **ZODB**; Docker) |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS (verified by rationale)** |

> **What this proves (REQ-10):** data persistence, backup and recovery are **infrastructure-layer
> (GAMP Category 1)** controls, outside the application configuration under test.

---

## Rationale

SENAITE persists all data in the **ZODB** object database (with a blob store for files). **Backup
and recovery** are performed at the deployment/infrastructure layer — ZODB/`Data.fs` and blob backups,
or Docker volume snapshots — and are **GAMP Category 1 infrastructure controls**, not application
configuration. They are therefore **outside the scope** of this application-level validation and are
**verified by rationale**.

A production validation would additionally **test restore from backup** at the infrastructure level
(an IT/qualification activity) and document the backup schedule, retention and restore procedure in
the site's IT/DR SOPs.

## Acceptance criteria (REQ-10)

1. A defined persistence layer exists with a backup/recovery mechanism at the infrastructure layer —
   **Met by rationale** (ZODB + volume/`Data.fs` backup).

**TC-10 result: PASS (by rationale).**

## Evidence

| ID | Shows |
|---|---|
| EV-10 | Rationale note — ZODB persistence; backup/recovery is a GAMP Cat 1 infrastructure control (restore test out of scope for this exercise) |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
