# TC-06 — Execution Result (PASS)

## Role-based access (segregation of duties) · REQ-06 · R-06 (High) · FS-06 · FN-06

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Docker, localhost:8081) |
| Scenario | Client **Happy Hills Pharma Ltd (HHP-001)**; sample **FP-0001**, **Paracetamol 500 mg Tablets**; analysis **Assay (%)** |
| Test users | **analyst1** (Analyst — submitter) · **verifier1** (LabClerk + Verifier) |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-06):** results entry and results verification are controlled by **role** —
> an Analyst submits but cannot verify; a Verifier verifies. The two duties are separated.

---

## Access-control structure

| User | Role(s) | Intended capability |
|---|---|---|
| **analyst1** | Analyst | enter and submit results; **not** verify |
| **verifier1** | LabClerk + Verifier | view samples and **verify** results; did not submit this result |

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Confirm distinct Analyst and Verifier roles exist | Both present as separate roles/users | **analyst1 (Analyst)** and **verifier1 (Verifier)** created as distinct users | **Pass** | EV-06a |
| 2 | **Challenge (negative):** as **analyst1** (Analyst), select the submitted result and look for Verify | No verify capability | Only **Retract** offered — **no Verify** button for the Analyst/submitter | **Pass** | EV-02b |
| 3 | As **verifier1** (Verifier), select the same result | Verify capability available | **Verify** button available; verifier1 **verified** the result → status **Verified** | **Pass** | EV-06b, EV-06c |

## Acceptance criteria (REQ-06)

1. Analyst and Verifier are **distinct roles** — **Met.**
2. An **Analyst cannot verify**; a **Verifier can** — **Met** (analyst1 blocked, verifier1 succeeded).
3. The segregation is enforced by the system, not by procedure alone — **Met.**

**TC-06 result: PASS.**

## Observation

**OBS-03 — Verifier users require a base viewing role.** The **Verifier role alone** does **not**
grant permission to open/view a sample (verifier1 received *"Insufficient Privileges"* when opening
FP-0001 with only the Verifier role). A verifier must also hold a viewing role (here **LabClerk**) to
reach the samples they verify. For production, define verifier user profiles as **base role +
Verifier** (e.g. LabClerk + Verifier) and document it. Configuration point, not a failure. (Tracked
in VAL-009.)

## Evidence captured

| ID | Shows |
|---|---|
| EV-06a | Users & Groups — distinct **analyst1 (Analyst)** and **verifier1 (Verifier)** users/roles |
| EV-02b | As analyst1 (Analyst/submitter): only **Retract**, no Verify |
| EV-06b | As verifier1 (Verifier): **Verify** button available on the same result |
| EV-06c | Result status **Verified** after verifier1 verified it |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
