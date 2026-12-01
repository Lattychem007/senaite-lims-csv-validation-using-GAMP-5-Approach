# VAL-010 — Validation Summary Report

## SENAITE LIMS 2.6.0 — Oak Life Sciences Ltd

| Field | Value |
|---|---|
| Document ID | VAL-010 |
| Version | 3.0 |
| Author | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Status | **OQ executed live — all 11 cases PASS** |

**Scenario:** Oak Life Sciences Ltd (contract QC lab); client **Happy Hills Pharma Ltd (HHP-001)**;
contact Lisa Chen; sample **FP-0001**, Client Sample ID **Paracetamol 500 mg Tablets**; analysis
**Assay (%)**; users **analyst1** (Analyst), **verifier1** (LabClerk + Verifier).

---

## 1. Purpose and scope

Computer system validation of **SENAITE LIMS 2.6.0** (GAMP 5 Category 4, open-source LIMS) against
**GAMP 5 (2nd ed.), FDA CSA, 21 CFR Part 11, EU GMP Annex 11 and ALCOA+**, for the intended use of
recording, changing, verifying and controlling laboratory analytical results with a complete,
attributable, immutable audit trail. The OQ (VAL-007) was **executed live** against the running
instance, with objective evidence recorded per case in `06-execution/TC-0X-Execution-Result.md`.

## 2. Results summary

| | Count |
|---|---|
| IQ checks executed / passed | 6 / 6 |
| OQ cases executed and **PASSED** | **11 / 11** |
| — of which verified by rationale | 1 (TC-10, infrastructure backup/recovery) |
| Deviations (test failures) | **0** |
| Observations raised | 3 (OBS-01, OBS-02, OBS-03) |

### Case-by-case

| TC | Requirement | Priority | Result |
|---|---|---|---|
| TC-01 | Audit trail on result change | High | **PASS** |
| TC-02 | Self-verification control | High | **PASS** |
| TC-03 | No hard delete (records retained) | High | **PASS** |
| TC-04 | Audit-trail scope & immutability | High | **PASS** |
| TC-05 | Attribution (user + timestamp) | Medium | **PASS** |
| TC-06 | Role-based access (segregation of duties) | High | **PASS** |
| TC-07 | No silent change after verification | High | **PASS** |
| TC-08 | Sample binding | Medium | **PASS** |
| TC-09 | Timestamp integrity | Low | **PASS** |
| TC-10 | Backup & recovery | Medium | **PASS (rationale)** |
| TC-11 | Authentication (individual credentials) | Low | **PASS** |

## 3. Key data-integrity outcomes verified

- **Result changes are controlled and traceable** — a submitted result cannot be silently
  overwritten; it is **retracted** (original retained as *Retracted*) and re-entered, fully
  attributed and timestamped (TC-01).
- **Four-eyes / segregation of duties** — the submitter cannot verify their own result
  (self-verification disabled); a distinct **Verifier** performs verification (TC-02, TC-06).
- **No hard delete** — records can only be **Cancelled / Invalidated**, remain retained, and are
  **recoverable** (Reinstate) (TC-03).
- **Immutable, attributable audit trail** — every change captured as **old → new** with user,
  timestamp and source IP; no UI to edit/delete entries (TC-04, TC-05).
- **Verified results are locked** against in-place edit; change requires a controlled, logged
  retract/invalidate → re-verification (TC-07).
- **System-set timestamps** and **individual-credential** access throughout (TC-09, TC-11).

## 4. Observations (production-hardening — no impact on result)

| Obs | Source | Recommendation |
|---|---|---|
| **OBS-01** | Setup | **Automatic log-off = 0 (disabled).** Enable a session timeout to reduce unattended-session risk. |
| **OBS-02** | TC-01 | **Reason-for-change** was **not enforced** at retraction in the default configuration. Enable/require a reason-for-change for full ALCOA+ *Complete*. |
| **OBS-03** | TC-06 | **Verifier users require a base viewing role** (the Verifier role alone cannot open a sample). Define verifier profiles as **LabClerk + Verifier** and document. |

*Also noted:* the **global Auditlog index** was disabled; per-object audit is complete and immutable,
and enabling the global index is a production option for cross-object review.

## 5. Deviations

**None.** No executed case failed its acceptance criteria. (The earlier environment-access issue
**DEV-01** was resolved — see VAL-009.)

## 6. Conclusion

For the stated intended use and tested scope, **SENAITE LIMS 2.6.0, in the validated configuration,
is fit for purpose**: it enforces controlled, traceable result changes, segregation of duties, an
immutable and attributable audit trail, retention of records (no hard delete), and locking of
verified results — meeting the GAMP 5 / CSA / Part 11 / Annex 11 / ALCOA+ expectations within scope.
The three observations are production-hardening recommendations; none affects the validation outcome.

**A repeatable Python/Selenium automation layer (CSA)** for the high-risk audit-trail and
access-control cases is planned as a higher-assurance supplement — not a replacement for this
executed manual evidence.

## 7. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Author | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
| Approver | | | |
