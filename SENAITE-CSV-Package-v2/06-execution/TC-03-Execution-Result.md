# TC-03 — Execution Result (PASS)

## No hard delete (records retained) · REQ-03 · R-03 (High) · FS-03 · FN-07

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Docker, localhost:8081) |
| Scenario | Client **Happy Hills Pharma Ltd (HHP-001)**; throwaway sample **FP-0002** (so the evidence sample FP-0001 is untouched) |
| Test user | admin |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-03):** GxP records cannot be **permanently deleted**. The only removal
> route is a controlled **Cancel / Invalidate**, which **retains** the record (and is reversible via
> **Reinstate**) — satisfying ALCOA+ *Enduring / Available*.

---

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Create a throwaway sample **FP-0002** and select it | Workflow actions visible | Actions: Receive, **Cancel**, Duplicate, Copy to new, Labels, Print stickers | **Pass** | EV-03a |
| 2 | **Challenge:** look for a permanent **delete** action | No hard-delete available | **No "Delete" action exists** — the only removal option is **Cancel** | **Pass** | EV-03a |
| 3 | **Cancel** FP-0002 | Record retained, not destroyed | State → **Cancelled**; the sample **remains listed** and is still fully present | **Pass** | EV-03b |
| 4 | Check recoverability | Cancelled record can be restored | A **Reinstate** action is offered on the cancelled sample — it is **recoverable**, confirming it was not deleted | **Pass** | EV-03b |

## Acceptance criteria (REQ-03)

1. **No permanent-delete** action is available on samples/results — **Met.**
2. The only removal route (**Cancel / Invalidate**) **retains** the record — **Met** (FP-0002 retained as *Cancelled*).
3. The retained record is **recoverable** (Reinstate) — **Met.**

**TC-03 result: PASS.**

## Supporting evidence

The Samples listing provides dedicated **Cancelled** and **Invalid** filter tabs — the system is
designed so that cancelled and invalidated records persist in those states rather than being
removed, reinforcing that no GxP record is destroyed.

## Evidence captured

| ID | Shows |
|---|---|
| EV-03a | FP-0002 selected — actions include **Cancel** (and Receive) but **no Delete** |
| EV-03b | FP-0002 state **Cancelled**, still listed, with a **Reinstate** action (retained + recoverable) |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
