# TC-02 — Execution Result (PASS)

## Self-verification control · REQ-02 · R-02 (High) · FS-02 · FN-03

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Docker, localhost:8081) |
| Scenario | Client **Happy Hills Pharma Ltd (HHP-001)**; sample **FP-0001**, **Paracetamol 500 mg Tablets**; analysis **Assay (%)** |
| Test users | **analyst1** (Analyst — submitter) |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-02):** the user who submits a result cannot also verify it — the
> **four-eyes / segregation-of-duties** principle (ALCOA+ and data-integrity expectation).

---

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Locate the self-verification setting (SENAITE Setup → **Analyses** tab) | Setting exists and controls self-verification | **"Allow self-verification of results"** present, and **unchecked (disabled)** — SENAITE's default | **Pass** | EV-02a |
| 2 | As **analyst1** (the user who submitted the Assay result 99), open FP-0001 and select the Assay analysis | Submitter has no means to verify their own result | Only a **Retract** action is offered — **no "Verify" button** for the submitter | **Pass** | EV-02b |
| 3 | **Challenge (negative):** attempt to self-verify | Blocked | The submitter **cannot verify** their own result (no verify control available) | **Pass** | EV-02b |

## Setting detail (EV-02a)

**"Allow self-verification of results" = disabled.** Per the system's own description: *"If enabled, a
user who submitted a result will also be able to verify it. This setting only takes effect for those
users with a role assigned that allows them to verify results (by default, managers, labmanagers and
verifiers). By default, disabled."* With the setting disabled, even a user holding a verifier role
could not verify a result they themselves submitted.

## Acceptance criteria (REQ-02)

1. The self-verification control **exists** and is **disabled** (four-eyes enforced) — **Met.**
2. The **submitter cannot verify** their own result — **Met** (analyst1 has no Verify option).

**TC-02 result: PASS.**

## Reinforcement (cross-reference TC-06)

The block is reinforced by **role separation**: analyst1 holds the **Analyst** role, not **Verifier**.
The positive side — that a *different*, verify-capable user (**verifier1**) **can** verify the same
result — is demonstrated in **TC-06**, completing the segregation-of-duties picture.

## Evidence captured

| ID | Shows |
|---|---|
| EV-02a | SENAITE Setup → Analyses — **"Allow self-verification of results" unchecked (disabled)** |
| EV-02b | As analyst1 (submitter), the selected Assay result offers **only Retract — no Verify** |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
