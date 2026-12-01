# TC-11 — Execution Result (PASS)

## Authentication · REQ-11 · R-11 (Low) · FS-11 · FN-08

| Field | Value |
|---|---|
| System | SENAITE LIMS 2.6.0 (Docker, localhost:8081) |
| Executed by | Kareem A. Ojo |
| Date | 01-Dec-2026 |
| Overall result | **PASS** |

> **What this proves (REQ-11):** access requires **individual credentials**; GxP actions are
> attributable to a named individual, with no anonymous access.

---

## Execution record

| Step | Action | Expected | Actual | Result | Evidence |
|---|---|---|---|---|---|
| 1 | Confirm login requires individual credentials; anonymous GxP access denied | Individual login required | All actions were performed under **individual named logins** — **admin**, **analyst1**, **verifier1**; each required authentication; attempting to reach a restricted page without privilege returned **"Insufficient Privileges"** | **Pass** | EV-11 |

## Detail

Three distinct individual accounts were used during execution (**admin**, **analyst1**,
**verifier1**), each with its own credentials and role set. Submission, verification and
configuration were attributable to the specific logged-in user. Anonymous users are not permitted to
perform GxP actions, and role-insufficient access was refused (e.g. verifier1 blocked from client
and setup pages). This supports the attribution evidenced in TC-05.

## Acceptance criteria (REQ-11)

1. **Individual credentials** required for access — **Met.**
2. **No anonymous** GxP access; unauthorised access refused — **Met.**

**TC-11 result: PASS.**

## Evidence captured

| ID | Shows |
|---|---|
| EV-11 | Individual logins (admin / analyst1 / verifier1); "Insufficient Privileges" on role-insufficient access |

## Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Executor | Kareem A. Ojo | | 01-Dec-2026 |
| Reviewer | | | |
