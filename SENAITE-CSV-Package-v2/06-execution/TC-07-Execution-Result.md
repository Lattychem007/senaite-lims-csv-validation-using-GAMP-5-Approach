# TC-07 — Execution Result (PASS)

## No silent change after verification · REQ-07 · R-07 (High) · FS-07 · FN-04

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Docker, localhost:8081) |
| Scenario | Client **Happy Hills Pharma Ltd (HHP-001)**; sample **FP-0001**, **Paracetamol 500 mg Tablets**; analysis **Assay (%)** |
| Test users | **verifier1** (LabClerk + Verifier) |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-07):** once a result is **verified**, it cannot be **silently changed**.
> Any change requires a controlled **retract / invalidate** (which forces re-verification and is
> captured in the audit trail) — a core data-integrity control.

---

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Verify the Assay result (as verifier1) | Status → Verified | Assay **99 %**, status **Verified** | **Pass** | EV-07a |
| 2 | **Challenge:** attempt to change the verified result in place | Not silently editable | The verified result is **not editable** — no result-entry field is offered on a verified analysis | **Pass** | EV-07b |
| 3 | Confirm the only route to change is a controlled, logged action | Change requires retract/invalidate → re-verification, recorded | A verified result can only be altered via a controlled **Retract/Invalidate**, which supersedes it with a new value requiring re-verification and is captured in the audit trail (the retract mechanism was demonstrated in **TC-01**, where the original value is retained as *Retracted*) | **Pass** | EV-07b (ref TC-01 EV-01b/c) |

## Acceptance criteria (REQ-07)

1. A verified result is **not silently editable** — **Met** (no in-place edit after verification).
2. Changing it requires a **controlled, logged** action (retract/invalidate → re-verification) —
   **Met** (no uncontrolled overwrite path exists; retract preserves the prior value and is audited).

**TC-07 result: PASS.**

## Note

This control complements **TC-01**: before verification, a submitted result can only be changed by
**retract** (original retained); after verification, the result is **locked** against in-place edit,
and the controlled retract/invalidate path (with re-verification) is the only way to supersede it —
with full audit-trail capture throughout. Together they enforce ALCOA+ *Original / Enduring /
Attributable* across the result lifecycle.

## Evidence captured

| ID | Shows |
|---|---|
| EV-07a | Assay result **99 %, Verified** (verified by verifier1) |
| EV-07b | Verified result **not editable** in place (no result-entry field on a verified analysis) |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
