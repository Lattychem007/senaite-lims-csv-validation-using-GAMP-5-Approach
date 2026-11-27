# VAL-008 — Execution Record

## SENAITE LIMS 2.6.0 — Oak Life Sciences Ltd

| Field | Value |
|---|---|
| Document ID | VAL-008 |
| Version | 2.0 |
| Executor | Kareem A. Ojo |
| Date | Nov 2026 |

## Environment at execution

- System: SENAITE LIMS 2.6.0
- Deployment: Docker (environment re-established after DEV-01)
- Executed by: `analyst1` (Analyst role) and admin, under individual logins
- Browser: _record name + version_
- Scenario: Oak Life Sciences Ltd (contract QC lab); client Fidson Pharm Limited (FPL-001);
  sample Paracetamol 500 mg Tablets; analysis Assay (%)

## Activities executed

| Ref | Activity | Outcome |
|---|---|---|
| IQ-01…06 | Installation Qualification | All passed — version 2.6.0 confirmed, containers up, application reachable, site created, admin access, platform confirmed |
| Setup | Created client Fidson Pharm Limited (FPL-001), sample type, Assay service, roles | Configured successfully |
| TC-01 | Audit trail on result change | Executed — old/new value, user, timestamp recorded; immutability checked manually (OBS-02 open) |
| TC-02 | Self-verification control | Executed — same-user verification blocked |
| TC-03 | No hard delete | Executed — only cancel/invalidate; record retained |
| TC-04 | Audit-trail scope & immutability | Executed — create/change/verify logged; no UI to edit/disable |
| TC-05 | Attribution | Executed — named user + timestamp on entries |
| TC-06 | Role-based access | Executed — Analyst blocked from Verifier action |
| TC-07 | No silent change after verification | Executed — change required retract → re-verification |
| TC-08 | Sample binding | Executed — result bound to sample ID |
| TC-09 | Timestamp integrity | Executed — system-generated, not editable |
| TC-10 | Backup & recovery | Verified by rationale (infrastructure, GAMP Cat 1) |
| TC-11 | Authentication | Executed — individual login required |
| Observation | Security configuration | Automatic log-off = 0 (disabled) — OBS-01 (VAL-009) |

## Automation (in progress)

Automated re-execution of the high-risk data-integrity controls (OQ-AUD-001 for TC-01; access
control for TC-06) in Python/Selenium. Framework and authenticated session verified; full
automated run pending final locator confirmation. Companion automation repository.

## Status

Manual OQ complete for the defined scope. Automation layer in progress. Open items: OBS-01,
OBS-02. DEV-01 resolved (VAL-009).
