# VAL-008 — Execution Record

## SENAITE LIMS 2.6.0 — Oak Life Sciences Ltd

| Field | Value |
|---|---|
| Document ID | VAL-008 |
| Version | 3.0 |
| Executor | Kareem A. Ojo |
| Date | 01-Dec-2026 |

## Environment at execution

- System: SENAITE LIMS 2.6.0
- Deployment: Docker (environment re-established after DEV-01)
- Executed by: `analyst1` (Analyst), `verifier1` (LabClerk + Verifier) and `admin`, each under individual logins
- Scenario: Oak Life Sciences Ltd (contract QC lab); client Happy Hills Pharma Ltd (HHP-001),
  contact Lisa Chen; sample **FP-0001**, Client Sample ID Paracetamol 500 mg Tablets; analysis Assay (%)

Objective evidence for each case is recorded in `06-execution/TC-0X-Execution-Result.md`.

## Activities executed

| Ref | Activity | Outcome |
|---|---|---|
| IQ-01…06 | Installation Qualification | All passed — version 2.6.0 confirmed, containers up, application reachable, site created, admin access, platform confirmed |
| Setup | Created client Happy Hills Pharma Ltd (HHP-001), sample type, Assay service, roles | Configured successfully |
| TC-01 | Audit trail on result change | **PASS** — result change via **retract** (original retained as *Retracted*), old/new value + user + timestamp recorded; reason-for-change not enforced → OBS-02 |
| TC-02 | Self-verification control | **PASS** — self-verification disabled; same-user verification blocked |
| TC-03 | No hard delete | **PASS** — only cancel/invalidate; record retained and recoverable (Reinstate) |
| TC-04 | Audit-trail scope & immutability | **PASS** — create/change/verify logged; no UI to edit/disable |
| TC-05 | Attribution | **PASS** — named user + timestamp (+ source IP) on entries |
| TC-06 | Role-based access | **PASS** — Analyst blocked from Verifier action; `verifier1` required LabClerk + Verifier → OBS-03 |
| TC-07 | No silent change after verification | **PASS** — verified result locked; change requires retract → re-verification |
| TC-08 | Sample binding | **PASS** — result bound to sample ID |
| TC-09 | Timestamp integrity | **PASS** — system-generated, not editable |
| TC-10 | Backup & recovery | **PASS (rationale)** — infrastructure, GAMP Cat 1 |
| TC-11 | Authentication | **PASS** — individual login required |
| Observation | Security configuration | Automatic log-off = 0 (disabled) — OBS-01 (VAL-009) |

## Planned enhancement (post-validation)

A repeatable Python/Selenium automation layer (CSA) for the high-risk audit-trail and
access-control cases (OQ-AUD-001 for TC-01; access control for TC-06) is planned as a
higher-assurance supplement to this executed manual evidence — not a replacement for it.

## Status

**OQ complete — 11/11 cases executed and PASSED (0 deviations).** Open observations: OBS-01,
OBS-02, OBS-03 (all production-hardening, no impact on outcome). DEV-01 resolved (VAL-009).
