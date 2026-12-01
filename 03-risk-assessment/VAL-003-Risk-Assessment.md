# VAL-003 — Risk Assessment

## SENAITE LIMS

| Field | Value |
|---|---|
| Document ID | VAL-003 |
| Version | 2.0 |
| Author | Kareem A. Ojo |
| Date | Nov 2026 |
| Method basis | GAMP 5 (2nd Edition) risk method; ICH Q9(R1) |

---

## 1. Method

This assessment uses the **GAMP 5 (2nd Edition)** two-step functional risk method, in
preference to a single multiplied RPN. A multiplied RPN (S × P × D) is avoided because very
different real risks can share the same number; the two-step method keeps severity dominant
and treats detectability as a modifier, which is how risk is actually controlled.

**Step 1 — Risk Class** from **Severity (S)** and **Likelihood (L)**:

| | L = Low | L = Medium | L = High |
|---|---|---|---|
| **S = High** | Class 2 | Class 1 | Class 1 |
| **S = Medium** | Class 3 | Class 2 | Class 1 |
| **S = Low** | Class 3 | Class 3 | Class 2 |

**Step 2 — Risk Priority** from **Risk Class** and **Detectability (D)** (high detectability
*lowers* priority, because the failure would be caught before impact):

| | D = High | D = Medium | D = Low |
|---|---|---|---|
| **Class 1** | Medium | High | High |
| **Class 2** | Low | Medium | High |
| **Class 3** | Low | Low | Medium |

**Rating definitions**

- **Severity** — High: direct impact on product quality, patient safety, or loss of a
  data-integrity attribute (Attributable/Original). Medium: indirect or recoverable impact.
  Low: minimal GxP impact.
- **Likelihood** — probability the failure occurs *given the system as configured*.
- **Detectability** — likelihood the failure is detected before it causes harm. High: the
  system or a routine check surfaces it. Low: silent; only a targeted audit finds it.

**Risk Priority drives test rigor:**

| Risk Priority | Verification approach |
|---|---|
| **High** | Full OQ test case **with a challenge / negative test** + objective evidence |
| **Medium** | Scripted functional OQ test + objective evidence |
| **Low** | Documented verification or rationale |

## 2. Risk register

| ID | Risk scenario | Record / Fn | S | L | Class | D | **Priority** | Test |
|---|---|---|---|---|---|---|---|---|
| R-01 | A submitted result is changed with no record of the old value or who changed it | REC-03/06 · FN-04/05 | High | Med | 1 | Low | **High** | TC-01 |
| R-02 | The same user both submits and verifies a result (no enforced second-person review) | REC-04 · FN-03 | High | Med | 1 | Low | **High** | TC-02 |
| R-03 | A sample/result record is permanently deleted, destroying its history | REC-02/03 · FN-07 | High | Low | 2 | Low | **High** | TC-03 |
| R-04 | The audit trail can be edited or disabled | REC-06 · FN-05 | High | Low | 2 | Low | **High** | TC-04 |
| R-06 | A user can reach functions beyond their role | REC-05 · FN-06 | High | Med | 1 | Med | **High** | TC-06 |
| R-07 | A verified result is silently altered after verification | REC-03/04 · FN-04 | High | Low | 2 | Low | **High** | TC-07 |
| R-05 | An action is recorded against the wrong user, or attribution is missing | REC-05/06 · FN-05 | High | Low | 2 | Med | **Medium** | TC-05 |
| R-08 | A result is entered against the wrong sample | REC-02/03 · FN-02 | High | Low | 2 | Med | **Medium** | TC-08 |
| R-10 | Data is lost with no recoverable copy | all · infra | High | Low | 2 | Med | **Medium** | TC-10 |
| R-09 | A timestamp is wrong or user-editable | REC-06 · FN-05 | Med | Low | 3 | Med | **Low** | TC-09 |
| R-11 | Weak authentication allows unauthorised access | REC-05 · FN-08 | Med | Low | 3 | Med | **Low** | TC-11 |

## 3. Rating justifications

- **R-01** — *S High:* a wrong result on a released Certificate of Analysis can reach the
  patient, and an unrecorded change is a loss of the *Original* and *Attributable* attributes.
  *L Med:* depends on the audit trail being enabled and covering the Result field.
  *D Low:* a missing record is invisible except on a targeted audit-trail review. → **High**.
- **R-02** — *S High:* self-verification defeats the second-person review, a core GMP control.
  *L Med:* governed by a single configuration setting that can be wrong. *D Low:* silent
  unless specifically tested. → **High**.
- **R-03** — *S High:* a hard delete destroys a GxP record (Original/Enduring). *L Low:*
  SENAITE's workflow exposes cancel/invalidate rather than delete. *D Low:* a vanished record
  leaves nothing to detect. → **High**.
- **R-04** — *S High:* an editable or disable-able audit trail undermines Part 11 §11.10(e)
  and Annex 11 §9. *L Low:* the log is system-managed. *D Low:* silent if disabled. → **High**.
- **R-06** — *S High:* excess privilege can let one person both make and approve a record.
  *L Med:* depends on correct role configuration. *D Med:* can be noticed on review but often
  is not. → **High**.
- **R-07** — *S High:* a released result altered without trace or re-review. *L Low:* the
  workflow should lock the verified state. *D Low:* silent. → **High**.
- **R-05** — *S High:* attribution is a core ALCOA+ attribute. *L Low:* individual login is
  enforced and the system stamps the acting user. *D Med:* review surfaces missing
  attribution. → **Medium**.
- **R-08** — *S High:* a result on the wrong sample drives a wrong batch decision. *L Low:*
  the UI binds a result to its sample context. *D Med:* reconciliation/review catches
  mismatches. → **Medium**.
- **R-10** — *S High:* total loss of records. *L Low:* infrastructure-level (GAMP Category 1).
  *D Med:* absence is detectable. Partly outside application scope; verified by rationale.
  → **Medium**.
- **R-09** — *S Med:* affects *Contemporaneous* but the clock is a single server source.
  *L Low:* system-generated. *D Med.* → **Low**.
- **R-11** — *S Med:* access control; a gateway to other risks. *L Low:* individual
  credentials required. *D Med.* → **Low**. *(See OBS-01: automatic log-off observed disabled
  — raises residual likelihood; recommendation to enable.)*

## 4. Scoping decision

| Full OQ + challenge test (High) | Scripted functional OQ (Medium) | Documented verification (Low) |
|---|---|---|
| R-01, R-02, R-03, R-04, R-06, R-07 | R-05, R-08, R-10 | R-09, R-11 |

## 5. Residual risk

After testing, each risk is restated with its outcome and any accepted residual risk,
summarised in VAL-010. All 11 OQ cases were executed and passed (0 deviations), so each
identified risk is **controlled and verified** within the tested scope; residual items are the
three open production-hardening observations (OBS-01/02/03, VAL-009), none of which affects the
outcome. The planned automation layer (high-assurance regression of R-01, R-04, R-06) is a
supplement to this executed evidence.

## 6. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Author | Kareem A. Ojo | | |
| Reviewer | | | |
