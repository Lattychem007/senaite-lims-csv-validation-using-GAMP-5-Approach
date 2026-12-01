# VAL-011 — ALCOA+ Data-Integrity Assessment

## SENAITE LIMS 2.6.0

| Field | Value |
|---|---|
| Document ID | VAL-011 |
| Version | 1.0 |
| Author | Kareem A. Ojo |
| Date | Nov 2026 |
| Basis | PIC/S PI 041 · EU GMP Annex 11 · 21 CFR Part 11 |

---

This assessment maps each ALCOA+ principle to the control that satisfies it and the test that
evidences it, so data integrity is demonstrated rather than asserted.

| Principle | What it requires | Control in SENAITE | Evidenced by | Status |
|---|---|---|---|---|
| **Attributable** | Every record tied to who did it | Individual login (FN-08); audit entry stamps the acting user | TC-11, TC-05 | Met |
| **Legible** | Records readable and permanent | Results and audit log presented human-readable in the UI | TC-04, TC-05 | Met |
| **Contemporaneous** | Recorded at the time of the activity | Server-generated timestamp at each transition (FN-05) | TC-09 | Met |
| **Original** | The first record / true copy preserved | On change, the prior value is retained in the audit log; no hard delete | TC-01, TC-03 | Met |
| **Accurate** | Correct and verified | Second-person verification (FN-03); result bound to its sample | TC-02, TC-07, TC-08 | Met |
| **+ Complete** | All data incl. changes and repeats | Audit log records create/change/verify/cancel | TC-04 | Met — *reason-for-change pending (OBS-02)* |
| **+ Consistent** | Expected sequence, dated/timed | Enforced workflow states with ordered, timestamped transitions | TC-04, TC-09 | Met |
| **+ Enduring** | Retained for its lifecycle | Records persisted (ZODB); no hard delete; backup at infra layer | TC-03, TC-10 | Met (infra backup by rationale) |
| **+ Available** | Retrievable when needed | Records and audit history retrievable via the UI | TC-04 | Met |

**Summary:** all ALCOA+ principles are addressed by a configured control and an executed test.
The single open item is **OBS-02** (reason-for-change capture) under *Complete*, tracked in
VAL-009. Infrastructure backup (*Enduring*) is verified by rationale, not application test.

## Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Author | Kareem A. Ojo | | |
| Reviewer | | | |
