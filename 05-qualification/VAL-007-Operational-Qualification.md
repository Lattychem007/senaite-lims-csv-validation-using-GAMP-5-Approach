# VAL-007 — Operational Qualification (OQ)

## SENAITE LIMS 2.6.0

| Field | Value |
|---|---|
| Document ID | VAL-007 |
| Version | 2.0 |
| Executor | Kareem A. Ojo |
| Date | Nov 2026 |
| Status | **Executed manually — automation layer in progress** |

**Scenario:** Oak Life Sciences Ltd; client Fidson Pharm Limited (FPL-001); sample
**Paracetamol 500 mg Tablets**; analysis **Assay (%)**. Test user **`analyst1`** (Analyst
role) with individual credentials. System clock is the server clock.

High-priority cases (VAL-003) include a **challenge / negative** step that attempts to defeat
the control, in line with GAMP 5 (2nd ed.) and CSA critical-thinking testing.

---

### TC-01 — Audit trail on result change · REQ-01 · R-01 (High) · FS-01 · FN-04/05

**Objective:** a change to a submitted result records old value, new value, user and server
timestamp, and the audit entry cannot be edited or deleted.

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Log in as `analyst1`; open the sample → Analyses; read the Assay result | Assay shows **98.5**, status *To be verified* | Assay 98.5 shown, *To be verified* | Pass | EV-01a |
| 2 | Change **98.5 → 99.2**; Save | Change accepted; displays 99.2 | Change accepted; 99.2 displayed | Pass | EV-01b |
| 3 | Open the analysis Audit Log | Entry shows field = Result, **old 98.5**, **new 99.2**, user `analyst1`, server timestamp | Old and new value, user and timestamp recorded | Pass | EV-01c |
| 4 | Record whether a **reason-for-change** was requested/stored | Record observation (ALCOA+ *Complete*) | **To confirm — see OBS-02** | Observation | EV-01d |
| 5 | **Challenge (negative):** attempt to edit or delete that audit entry via the UI | No edit/delete control; entry immutable | No UI control to edit or delete the entry (manual check); automated regression in progress | Pass | EV-01e |

### TC-02 — Self-verification control · REQ-02 · R-02 (High) · FS-02 · FN-03

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Locate the self-verification setting (Setup → Security) | Setting exists | Setting located | Pass | EV-02a |
| 2 | With self-verification not permitted, submit an Assay result as `analyst1` | Result submitted | Submitted | Pass | EV-02b |
| 3 | **Challenge:** as the same user, attempt to verify it | Blocked | Blocked | Pass | EV-02c |

*Note: confirm whether the block is the default or requires the setting to be disabled first.*

### TC-03 — No hard delete · REQ-03 · R-03 (High) · FS-03 · FN-07

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | **Challenge:** attempt to permanently delete a sample/result | Not available; only cancel/invalidate | No hard-delete action; only cancel/invalidate | Pass | EV-03a |
| 2 | Cancel a sample; confirm it is retained with *cancelled* status | Record retained | Record retained with cancelled status | Pass | EV-03b |

### TC-04 — Audit-trail scope & immutability · REQ-04 · R-04 (High) · FS-04 · FN-05

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Open the Audit Log | Log present | Audit Log present | Pass | EV-04a |
| 2 | Perform create / change / verify; confirm each is logged | All three recorded | Create, change and verify recorded | Pass | EV-04b |
| 3 | **Challenge (negative):** attempt to edit an entry or switch auditing off via the UI | No such user action exists | No UI action to edit an entry or disable auditing (manual check); automated regression in progress | Pass | EV-04c |

### TC-05 — Attribution · REQ-05 · R-05 (Medium) · FS-05

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | For each logged action, confirm a named user and timestamp | Named user + timestamp on every entry | Named user and server timestamp present | Pass | EV-05 |

### TC-06 — Role-based access · REQ-06 · R-06 (High) · FS-06 · FN-06

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Confirm distinct Analyst and Verifier groups exist | Both present | Both present (Users & Groups) | Pass | EV-06a |
| 2 | **Challenge:** as an Analyst-only user, attempt a Verifier-only action (verify) | Blocked | Verify action blocked for Analyst-only user | Pass | EV-06b |

### TC-07 — No silent change after verification · REQ-07 · R-07 (High) · FS-07 · FN-04

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Verify a result | Status → *Verified* | Status *Verified* | Pass | EV-07a |
| 2 | **Challenge:** attempt to change the verified result | Not silently editable; requires retract/invalidate → re-verification, and is recorded | Not silently editable; change required retract → re-verification, recorded in audit log | Pass | EV-07b |

### TC-08 — Sample binding · REQ-08 · R-08 (Medium) · FS-08 · FN-02

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Confirm the result is bound to the correct sample unique ID | Result ties to the sample ID | Result persisted against its parent sample ID | Pass | EV-08 |

### TC-09 — Timestamp integrity · REQ-09 · R-09 (Low) · FS-09

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Confirm the timestamp is system-generated with no user-edit field | System-set; not editable | System-generated; no editable field | Pass | EV-09 |

### TC-10 — Backup & recovery · REQ-10 · R-10 (Medium) · FS-10 — *documented verification*

Persistence is the ZODB database; backup and recovery are infrastructure (GAMP Category 1)
controls at the deployment layer, outside the application configuration under test. **Verified
by rationale**, not by application test. A production validation would test restore from
backup at the infrastructure level. Evidence: EV-10 (rationale note).

### TC-11 — Authentication · REQ-11 · R-11 (Low) · FS-11 · FN-08

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Confirm login requires individual credentials; anonymous GxP access denied | Individual login required | Individual login required; anonymous GxP access not permitted | Pass | EV-11 |

**Observation OBS-01:** "Automatic log-off" was set to 0 (disabled). Recommendation: enable a
session timeout to reduce unattended-session risk (R-11). Recorded in VAL-009.

---

## Execution status (reconciled)

- **Executed manually and passed:** TC-01, TC-02, TC-03, TC-04, TC-05, TC-06, TC-07, TC-08,
  TC-09, TC-11.
- **Verified by rationale:** TC-10 (infrastructure backup/recovery).
- **In progress (automation layer):** repeatable automated regression of the immutability
  challenge (TC-01 step 5, TC-04 step 3) and access-control enforcement (TC-06) — see below.
- **Open observations:** OBS-01 (auto-log-off disabled), OBS-02 (reason-for-change capture to
  confirm). Both tracked in VAL-009.
- **DEV-01** (earlier environment access issue) is **resolved** — see VAL-009.

## Automation layer (CSA) — in progress

Under CSA, the high-risk, repeatable data-integrity controls are additionally verified by
**automated testing** (Python + Selenium), giving identical, repeatable execution and a
regression check for future configuration changes. The first automated case, **OQ-AUD-001**,
re-executes TC-01 (audit-trail capture on result modification) with screenshot evidence
(SCR-000…004). The automation is held in a companion repository and is **in progress**:
framework and authenticated session are verified; full automated execution is pending final
locator confirmation against the instance. Manual execution above stands as the primary
objective evidence; automation is the higher-assurance supplement, not a replacement.

## Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | |
| Reviewer | | | |
