# VAL-004B — Functional Specification (FS)

## SENAITE LIMS 2.6.0

| Field | Value |
|---|---|
| Document ID | VAL-004B |
| Version | 1.0 |
| Author | Kareem A. Ojo |
| Date | Nov 2026 |

---

The Functional Specification is the missing V-model tier between the user requirement (what
the lab needs, VAL-004) and the test (VAL-007). Each item states **how SENAITE realises the
requirement** — the specific function or configuration exercised — so every OQ test traces to
a concrete software function rather than to a general statement. Functions are identified in
VAL-002 §4 (FN-01…FN-08).

| FS ID | Realises | Function | Specified behaviour |
|---|---|---|---|
| FS-01 | REQ-01 | FN-04 / FN-05 | Changing a submitted result via `AnalysisResult.setResult` creates an audit-log entry on the analysis object recording old value, new value, acting user and server timestamp. |
| FS-02 | REQ-02 | FN-03 | The *verify* workflow transition is governed by a "self-verification" guard; when self-verification is not permitted, the submitting user cannot verify their own result. |
| FS-03 | REQ-03 | FN-07 | The analysis/sample workflow exposes *cancel* and *invalidate* transitions; no application action performs a permanent (hard) delete. A cancelled/invalidated record is retained with its state and history. |
| FS-04 | REQ-04 | FN-05 | The `senaite.core` audit log is system-generated per object and accumulates create / change / verify / cancel events. The application exposes no user action to edit or delete an existing audit entry or to switch auditing off. |
| FS-05 | REQ-05 | FN-05 | Each audit entry records the authenticated user (from the session) and a server-generated timestamp; actions are performed under individual logins (FN-08). |
| FS-06 | REQ-06 | FN-06 | Zope/Plone roles and groups provide **Analyst** (may submit results) and **Verifier** (may verify) as distinct roles; a user holding only the Analyst role cannot invoke the *verify* transition. |
| FS-07 | REQ-07 | FN-04 | A result in the *Verified* state cannot be edited silently; a change requires an *invalidate*/*retract* transition that returns the analysis to an unverified state and is recorded, forcing re-verification. |
| FS-08 | REQ-08 | FN-02 | A result is entered in the context of a specific Analysis Request (sample) and is persisted against that sample's unique identifier; the UI does not allow a result to be entered without its parent sample. |
| FS-09 | REQ-09 | FN-05 | Timestamps are generated from the server clock at the moment of the transition; no user-editable timestamp field is exposed. |
| FS-10 | REQ-10 | infra | Persistence is the ZODB database; backup/recovery is an infrastructure (GAMP Category 1) control performed at the deployment layer, verified here by rationale rather than application test. |
| FS-11 | REQ-11 | FN-08 | Access requires authentication against the Plone/Zope user store using individual credentials; anonymous access to GxP functions is not permitted. |

## Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Author | Kareem A. Ojo | | |
| Reviewer | | | |
