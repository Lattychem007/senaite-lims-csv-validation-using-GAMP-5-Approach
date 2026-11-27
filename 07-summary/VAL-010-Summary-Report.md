# VAL-010 — Validation Summary Report

## SENAITE LIMS 2.6.0 — Oak Life Sciences Ltd

| Field | Value |
|---|---|
| Document ID | VAL-010 |
| Version | 2.0 (interim) |
| Author | Kareem A. Ojo |
| Date | Nov 2026 |
| Status | **Interim — issued at current execution state** |

## 1. Scope and approach

As VAL-001; risk-based per VAL-003 (GAMP 5 2nd-ed method) and CSA. High-priority functions
received full OQ cases with a challenge/negative test; medium received scripted functional
tests; low received documented verification. This interim report records the state at issue.

## 2. Results summary

| | Count |
|---|---|
| IQ checks executed / passed | 6 / 6 |
| OQ test cases executed manually / passed | 10 / 10 (TC-01…09, TC-11) |
| OQ verified by rationale | 1 (TC-10 — infrastructure backup/recovery) |
| OQ automation layer | In progress (OQ-AUD-001 and access-control regression) |
| Deviations | 1 raised (DEV-01) — **closed** |
| Observations open | 2 (OBS-01 auto-log-off; OBS-02 reason-for-change) |

Every requirement in VAL-004 is traced through VAL-004B to an executed test with a recorded
result in VAL-005; the numbers above reconcile across VAL-005, VAL-007 and VAL-008.

## 3. Risk outcomes

All six High-priority risks (R-01, R-02, R-03, R-04, R-06, R-07) were tested with a
challenge/negative step and passed on manual execution. Medium risks (R-05, R-08, R-10) and
low risks (R-09, R-11) were addressed as planned. Residual risk is reduced but **not yet
fully closed**: the automated immutability/access-control regression is in progress, and
OBS-01 and OBS-02 remain open.

## 4. Deviations and observations

- **DEV-01 (closed):** an environment configuration-access issue temporarily blocked part of
  the OQ; resolved, and the blocked cases were executed and passed. No data-integrity impact.
- **OBS-01 (open):** automatic log-off disabled — recommendation to enable a session timeout.
- **OBS-02 (open):** reason-for-change capture on result modification to be confirmed
  (ALCOA+ *Complete*).

## 5. ALCOA+

Each data-integrity principle is mapped to a control and test in VAL-011; all principles are
addressed, with *Complete* carrying the open OBS-02 item.

## 6. Conclusion (interim)

Installation Qualification is complete and passed. All operational controls in scope were
executed manually and passed, each High-priority control under a challenge/negative test, and
every requirement is traced to a recorded result. On the evidence to date the system
demonstrates **fitness for intended use for the tested scope**, subject to:

1. completion of the automated regression layer (CSA);
2. closure of OBS-01 and OBS-02;
3. a production deployment additionally performing infrastructure PQ and backup-restore
   testing (out of scope here).

This interim report will be superseded by a final report on completion of the above.

## 7. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Author | Kareem A. Ojo | | |
| Reviewer | | | |
| Approver | | | |
