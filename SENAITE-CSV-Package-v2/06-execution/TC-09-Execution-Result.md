# TC-09 — Execution Result (PASS)

## Timestamp integrity · REQ-09 · R-09 (Low) · FS-09

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Docker, localhost:8081) |
| Scenario | Client **Happy Hills Pharma Ltd (HHP-001)**; sample **FP-0001**; analysis **Assay (%)** |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-09):** record timestamps are **system (server) generated** and not
> user-editable (ALCOA+ *Contemporaneous / Original*).

---

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Confirm the capture/modification timestamps are system-generated with no user-edit field | System-set; not editable | **Captured** and **Date Modified** timestamps (e.g. *2026-12-01 15:29*, *18:56*) are populated by the server; **no editable timestamp field** is presented in results entry or in the Audit Log | **Pass** | EV-09 |

## Detail

The **Captured** column (analyses) and **Date Modified** column (Audit Log) are populated
automatically by the server clock at the moment of each action. No interface allows a user to type
or alter these values. ("Allow to set the result capture date" in SENAITE Setup → Analyses was
**disabled**, so even manual capture-date entry is not permitted in this configuration.)

## Acceptance criteria (REQ-09)

1. Timestamps are **system-generated** — **Met.**
2. Timestamps are **not user-editable** — **Met** (no edit field; manual capture-date option disabled).

**TC-09 result: PASS.**

## Evidence captured

| ID | Shows |
|---|---|
| EV-09 | Server-set Captured / Date Modified timestamps; no editable timestamp field; manual capture-date disabled |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
