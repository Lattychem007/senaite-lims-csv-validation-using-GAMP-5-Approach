# VAL-004 — User Requirements Specification (URS)

## SENAITE LIMS 2.6.0

| Field | Value |
|---|---|
| Document ID | VAL-004 |
| Version | 2.0 |
| Author | Kareem A. Ojo |
| Date | Nov 2026 |

---

Each requirement is a testable statement derived from a risk (VAL-003), realised by a named
function in the Functional Specification (VAL-004B), and verified by a test case in VAL-007.
The traceability chain is **risk → requirement → function → test**.

| ID | User requirement | From risk | Function (VAL-004B) | Test | Priority |
|---|---|---|---|---|---|
| REQ-01 | When a submitted analysis result is changed, the system shall retain the previous value and record the user who made the change together with a system-generated date/time. | R-01 | FS-01 | TC-01 | High |
| REQ-02 | The system shall be able to prevent the same user from both submitting and verifying the same analysis result (self-verification control). | R-02 | FS-02 | TC-02 | High |
| REQ-03 | The system shall not permit permanent deletion of a sample or result record; cancellation/invalidation shall retain the record and its history. | R-03 | FS-03 | TC-03 | High |
| REQ-04 | The audit trail shall be system-generated, shall record create / change / verify / cancel actions on critical records, and shall not be editable or disable-able by a user through the application. | R-04 | FS-04 | TC-04 | High |
| REQ-05 | Every create/change/verify/cancel action on a critical record shall be attributable to a uniquely identified user with a timestamp. | R-05 | FS-05 | TC-05 | Medium |
| REQ-06 | The system shall provide role-based access control with distinct roles for result entry (Analyst) and result verification (Verifier). | R-06 | FS-06 | TC-06 | High |
| REQ-07 | A verified result shall not be silently altered; any change after verification shall be recorded and shall return the result to an unverified state (re-verification required). | R-07 | FS-07 | TC-07 | High |
| REQ-08 | Each analysis result shall be bound to the correct sample via a unique sample identifier. | R-08 | FS-08 | TC-08 | Medium |
| REQ-09 | Timestamps shall be system-generated from the server clock and shall not be user-editable. | R-09 | FS-09 | TC-09 | Low |
| REQ-10 | System data shall be backed up and recoverable (infrastructure-level control). | R-10 | FS-10 | TC-10 | Medium |
| REQ-11 | Access to the system shall require authentication with individual user credentials. | R-11 | FS-11 | TC-11 | Low |
