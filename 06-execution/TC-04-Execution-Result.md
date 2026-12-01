# TC-04 — Execution Result (PASS)

## Audit-trail scope & immutability · REQ-04 · R-04 (High) · FS-04 · FN-05

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Docker, localhost:8081) |
| Scenario | Client **Happy Hills Pharma Ltd (HHP-001)**; sample **FP-0001**, **Paracetamol 500 mg Tablets**; analysis **Assay (%)** |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-04):** the audit trail captures create / change / verify actions, records
> each as **old value → new value** with the acting user, timestamp (and source IP), and provides no
> user-facing means to edit or delete entries or switch auditing off.

---

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Perform create, change and verify actions across the test (sample creation, result capture, retract, re-submit, verify) | All actions logged | During TC-01–TC-07: create (sample/result), change (retract + new result), and verify were all performed and recorded | **Pass** | EV-04a |
| 2 | Open the **Audit Log** and inspect the captured changes | Field-level old→new, with user and timestamp | Audit Log records each change as **old value → new value** with **Version, Date Modified, Actor, Fullname, Remote IP, Action and Workflow State** | **Pass** | EV-04a |
| 3 | **Challenge (negative):** attempt to edit an entry or switch auditing off via the UI | No such user action | **No UI control** to edit/delete an audit entry; audit capture is automatic and not user-disableable | **Pass** | EV-04b |

## Detail

The SENAITE Audit Log presents, for every tracked change, a structured, attributable record —
e.g. *Client ID: HHW-001 → HHP-001* and *Physical address country: (not set) → Nigeria* — each
with the actor (`admin`), full name, remote IP (`172.18.0.1`), action (Edit), workflow state and an
incrementing **Version** number. The same mechanism captures analysis-level events (result capture,
retraction, re-submission, verification — evidenced across TC-01, TC-06, TC-07). No interface is
provided to alter or remove these records.

*Configuration note:* the **global** Auditlog index ("Enable global Auditlog") was off in this
instance, so system-wide audit is viewed per object (client/sample/analysis). The per-object audit
trail is complete and immutable; enabling the global index is a production option for cross-object
review (see VAL-009 / OBS).

## Acceptance criteria (REQ-04)

1. Create / change / verify actions are **all recorded** — **Met.**
2. Each entry is **attributable** (user, timestamp, IP) with **old → new** values — **Met.**
3. Audit entries **cannot be edited or deleted**, and auditing cannot be switched off, via the UI —
   **Met.**

**TC-04 result: PASS.**

## Evidence captured

| ID | Shows |
|---|---|
| EV-04a | Audit Log — field-level **old → new** with Version, Date Modified, Actor, Fullname, Remote IP, Action, Workflow State |
| EV-04b | No UI control to edit/delete an audit entry or disable auditing |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
