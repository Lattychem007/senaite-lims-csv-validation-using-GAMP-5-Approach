# VAL-009 — Deviation & Observation Record

## SENAITE LIMS 2.6.0 — Oak Life Sciences Ltd

| Field | Value |
|---|---|
| Document ID | VAL-009 |
| Version | 3.0 |
| Author | Kareem A. Ojo |
| Date | 01-Dec-2026 |

A **deviation** is a departure from planned execution. An **observation** is a finding that
is not a test failure but warrants a recommendation or follow-up. Each is recorded with an
impact assessment and status.

## 1. Deviations

| Dev ID | Raised | Description | Impact | Root cause | Resolution | Status |
|---|---|---|---|---|---|---|
| DEV-01 | Oct 2026 | The Sample Types / Analysis Services configuration pages returned an error in the initial clustered Docker instance, which temporarily blocked registration of a test sample and so blocked the result-lifecycle OQ cases (TC-01, 02, 03, 07). | Medium — blocked execution of several OQ cases at the time. No product or data-integrity impact; a test-environment access issue, not a system failure. | Configuration-page access issue in the initial Docker instance (suspected stale-session routing / build-specific setup path). | Environment re-established (configuration-page access restored); the previously blocked OQ cases were then executed and passed (VAL-007). *Exact remediation step to be confirmed by executor.* | **Closed** |

## 2. Observations

| Obs ID | Description | Assessment | Recommendation | Status |
|---|---|---|---|---|
| OBS-01 | "Automatic log-off" configured to 0 (disabled). | Raises residual likelihood on R-11 (unattended-session misuse). Not a failure of REQ-11 (individual login confirmed). | Enable a session timeout appropriate to the lab's SOP. | Open |
| OBS-02 | The retract/re-enter flow did **not require a reason-for-change** in the default configuration (observed at TC-01). | ALCOA+ *Complete* gap — recorded, not a system failure for REQ-01 (which concerns old value + user + timestamp, all captured). | Enable/require a reason-for-change at retraction and assess against the lab's data-integrity SOP. | Open |
| OBS-03 | A user holding only the **Verifier** role could not open a sample ("Insufficient Privileges"); a base viewing role is required alongside it (observed at TC-06). | Not a failure of REQ-06 — segregation of duties held (Analyst could not verify; Verifier could). A role-configuration finding. | Define verifier profiles as **LabClerk + Verifier** (as used in execution) and document in the user-access SOP. | Open |

*Also noted (not an observation requiring action):* the **global Auditlog index** ("Enable global Auditlog") was off in this instance, so the system-wide `@@auditlog` view is unavailable and audit is reviewed per object (client/sample/analysis). Per-object audit is complete and immutable; enabling the global index is a production option for cross-object review.

## 3. Status of findings

- **DEV-01** — Closed (environment re-established; previously blocked OQ cases executed and passed).
- **OBS-01, OBS-02, OBS-03** — Open; all are production-hardening recommendations with **no impact on the validation outcome** (0 test failures). To be dispositioned by the lab against its data-integrity and user-access SOPs.
