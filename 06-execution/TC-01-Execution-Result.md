# TC-01 — Execution Result (PASS)

## Audit trail on result change · REQ-01 · R-01 (High) · FS-01 · FN-04/05

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Plone/Zope, ZODB; Docker, localhost:8081) |
| Scenario | Oak Life Sciences Ltd (lab); client **Happy Hills Pharma Ltd (HHP-001)**; sample **FP-0001**, Client Sample ID **Paracetamol 500 mg Tablets**; analysis **Assay (%)** |
| Test user | **analyst1** (Analyst role, individual credentials) |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-01):** when a submitted analysis result is changed, SENAITE preserves the
> original value, records the new value, and attributes the change to a named user with a
> system (server) timestamp — and the record cannot be silently overwritten.

---

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | As **analyst1**, open sample **FP-0001** → Analyses; read the Assay result | Assay shows a submitted value, status *To be verified* | Assay **98 %** (captured 98.5), **To be verified**, submitted by admin | **Pass** | EV-01a |
| 2 | Attempt to change the submitted result | Result not silently editable | **No in-place edit** of a submitted result; a **Retract** action is required instead | **Pass** | EV-01b |
| 3 | **Retract** the submitted result and enter the new value **99.2** as analyst1; Save + Submit | Original retained; new value recorded and attributed | Original **98 marked "Retracted"** (retained, not deleted); new **Assay 99 %** (captured 99.2) submitted, **Submitter: analyst1**, status *To be verified* | **Pass** | EV-01b, EV-01c |
| 4 | View **All** analyses | Old (retracted) and new value both present | Two Assay rows: **98 — Retracted** (admin, captured 15:29) **and** **99 — To be verified** (analyst1, captured 18:56) | **Pass** | EV-01c |
| 5 | Open the **Audit Log** and confirm changes are captured with actor + timestamp | Field-level old→new, user, timestamp recorded, immutable | Audit Log records each change as **old value → new value** with **Actor, Fullname, Remote IP, Action, Workflow State, Version and timestamp**; no UI control to edit or delete an entry | **Pass** | EV-01d |
| 6 | **Challenge (negative):** attempt to edit/delete an audit entry via the UI | No such control | No edit/delete control on audit entries (manual check) | **Pass** | EV-01d |

## Key behaviour verified

**A submitted result cannot be silently overwritten.** SENAITE requires a **Retract**, which:
- retains the original result as **"Retracted"** (full attribution and timestamp preserved), and
- creates a **retest** for the new value, submitted under the acting user (**analyst1**).

This is a stronger data-integrity control than a plain editable field — the complete history
(original value, who entered it, retraction, new value, who entered it, when) is preserved and
attributable, satisfying ALCOA+ *Original / Attributable / Contemporaneous / Enduring*.

## Acceptance criteria (REQ-01)

1. A change to a submitted result **preserves the original** and records the **new value** — **Met.**
2. The change is **attributable** to a named user with a **server timestamp** — **Met** (analyst1, 18:56).
3. The audit trail captures the change and **cannot be edited/deleted** via the UI — **Met.**

**TC-01 result: PASS.**

## Observation

**OBS-02 — Reason-for-change capture.** A mandatory *reason-for-change* / remark was not observed to
be enforced at the point of retraction in the default configuration. Recommendation: enable/require
a reason-for-change on retract for full ALCOA+ *Complete* compliance in production. Configuration
recommendation, not a failure. (Tracked in VAL-009.)

## Access-control note (carried to TC-06)

The **Audit Log** tab is **not available to the analyst1 (Analyst) role** at the client level — it
is a manager/QA review function. Captured as a positive access-control observation and expanded in
**TC-06**.

## Evidence captured

| ID | Shows |
|---|---|
| EV-01a | Sample FP-0001 open as analyst1 — Assay 98, *To be verified* (baseline) |
| EV-01b | Retract required to change a submitted result; original retained as *Retracted*, retest created |
| EV-01c | **All** view — Assay **98 Retracted** (admin, 15:29) + **99 To be verified** (analyst1, 18:56) |
| EV-01d | Audit Log — field-level **old → new** with Actor, Fullname, Remote IP, Action, Version, timestamp |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
