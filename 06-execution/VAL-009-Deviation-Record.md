# VAL-009 — Deviation & Observation Record

## SENAITE LIMS 2.6.0 — Oak Life Sciences Ltd

| Field | Value |
|---|---|
| Document ID | VAL-009 |
| Version | 2.0 |
| Author | Kareem A. Ojo |
| Date | Nov 2026 |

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
| OBS-02 | Whether the audit trail captures a **reason-for-change** when a result is modified (TC-01 step 4) is to be confirmed. | If no reason is captured, this is an ALCOA+ *Complete* gap to document (not a system failure for REQ-01, which concerns old value + user + timestamp). | Confirm on re-execution; if absent, record as a configuration/limitation finding and assess against the lab's data-integrity policy. | Open |

## 3. Items to verify on automation / re-execution

- Immutability of audit entries (TC-01 step 5, TC-04 step 3) under automated regression.
- Whether self-verification is blocked by default or requires the setting disabled (TC-02).
- Reason-for-change capture (OBS-02).
