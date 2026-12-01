# TC-05 — Execution Result (PASS)

## Attribution · REQ-05 · R-05 (Medium) · FS-05

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Docker, localhost:8081) |
| Scenario | Client **Happy Hills Pharma Ltd (HHP-001)**; sample **FP-0001**; analysis **Assay (%)** |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-05):** every recorded action is attributable to a **named user** with a
> **server timestamp** (ALCOA+ *Attributable / Contemporaneous*).

---

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | For each action performed (submit, retract, re-submit, verify), confirm a named user and timestamp | Named user + timestamp on every entry | Analyses table and Audit Log show: result submitted by **analyst1** (Captured **01-Dec 18:56**); original retracted (admin, 15:29); verified by **verifier1**; audit entries carry **Actor + Fullname + timestamp** (and Remote IP) | **Pass** | EV-05 |

## Detail

Attribution is visible throughout the lifecycle: the **Submitter** column names the user who
submitted each result; the **Audit Log** names the **Actor** and **Fullname** with a server
**Date Modified** and **Remote IP** for every change; verification is attributed to **verifier1**.
No anonymous or unattributed action was observed.

## Acceptance criteria (REQ-05)

1. Every logged action shows a **named user** — **Met.**
2. Every logged action shows a **server timestamp** — **Met.**

**TC-05 result: PASS.**

## Evidence captured

| ID | Shows |
|---|---|
| EV-05 | Analyses table + Audit Log — named user (analyst1 / verifier1 / admin) and server timestamp on every action |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
