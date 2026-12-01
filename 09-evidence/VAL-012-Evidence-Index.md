# VAL-012 — Evidence Index

## SENAITE LIMS 2.6.0 — Oak Life Sciences Ltd

| Field | Value |
|---|---|
| Document ID | VAL-012 |
| Version | 3.0 |
| Author | Kareem A. Ojo |
| Date | 01-Dec-2026 |

Each OQ case was executed live against the running instance. The authoritative, step-by-step
evidence for every case — expected vs. actual, acceptance criteria and the evidence it rests on —
is recorded in the per-case execution records in `06-execution/`:

| Case | Execution record | Result |
|---|---|---|
| TC-01 | `06-execution/TC-01-Execution-Result.md` | PASS |
| TC-02 | `06-execution/TC-02-Execution-Result.md` | PASS |
| TC-03 | `06-execution/TC-03-Execution-Result.md` | PASS |
| TC-04 | `06-execution/TC-04-Execution-Result.md` | PASS |
| TC-05 | `06-execution/TC-05-Execution-Result.md` | PASS |
| TC-06 | `06-execution/TC-06-Execution-Result.md` | PASS |
| TC-07 | `06-execution/TC-07-Execution-Result.md` | PASS |
| TC-08 | `06-execution/TC-08-Execution-Result.md` | PASS |
| TC-09 | `06-execution/TC-09-Execution-Result.md` | PASS |
| TC-10 | `06-execution/TC-10-Execution-Result.md` | PASS (rationale) |
| TC-11 | `06-execution/TC-11-Execution-Result.md` | PASS |

## Screenshot evidence

Screenshots referenced by the EV-codes below are captured during execution and filed in this
`09-evidence/` folder. Each EV-code is simply the label tying a screenshot to the step it supports.

| Evidence ID | Supports | What it shows |
|---|---|---|
| EV-IQ01…06 | IQ-01…06 | Version 2.6.0, containers running, dashboard, site initialised, admin login, Plone/Zope platform |
| EV-01a | TC-01 | Assay result submitted (98.5), status *To be verified* |
| EV-01b | TC-01 | Result changed via **Retract** — original retained as *Retracted*, retest created |
| EV-01c | TC-01 | Audit/retract trail: old → new, acting user, timestamp |
| EV-01d | TC-01 | Reason-for-change not enforced (OBS-02) |
| EV-02a…c | TC-02 | Self-verification setting disabled; submit; same-user verify blocked |
| EV-03a…b | TC-03 | No hard-delete control; Cancel retains record; Reinstate recovers it |
| EV-04a | TC-04 | Audit Log — field-level old → new with Version, Date Modified, Actor, Fullname, Remote IP, Action, Workflow State |
| EV-04b | TC-04 | No UI control to edit/delete an audit entry or disable auditing |
| EV-05 | TC-05 | Named user + timestamp (+ source IP) on entries |
| EV-06a…b | TC-06 | Distinct roles; Analyst cannot verify; verifier1 (LabClerk + Verifier) can |
| EV-07a…b | TC-07 | Verified status; in-place edit blocked; change requires retract |
| EV-08 | TC-08 | Result bound to sample ID (FP-0001) |
| EV-09 | TC-09 | System-generated timestamp, no edit field |
| EV-10 | TC-10 | Backup/recovery rationale (see TC-10 record) |
| EV-11 | TC-11 | Individual login required |

*The per-case execution records in `06-execution/` are the primary evidence; the screenshots
support them.*
