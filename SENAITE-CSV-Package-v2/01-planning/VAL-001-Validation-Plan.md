# VAL-001 — Validation Plan

## SENAITE LIMS — Computer System Validation

| Field | Value |
|---|---|
| Document ID | VAL-001 |
| Version | 2.0 |
| System | SENAITE LIMS 2.6.0 (open-source) |
| Deployment | Docker |
| Scenario | Oak Life Sciences Ltd (independent contract QC laboratory) |
| Author | Kareem A. Ojo |
| Date | Nov 2026 (supersedes v1.0, Sept 2026) |
| Status | **OQ executed — 11/11 PASS, 0 deviations** |

---

## 1. Purpose

This plan defines the approach for validating SENAITE LIMS for use as a laboratory
information management system (LIMS) handling GxP-relevant records. It establishes the
scope, risk-based strategy, deliverables, responsibilities and acceptance criteria.

This is an independent learning / portfolio validation carried out on open-source software.
It demonstrates validation competence to current industry standard; it is **not** a
production validation for a regulated client, and the scenario entities are illustrative.

## 2. Scope

**In scope** — the following SENAITE functions as configured:

- Sample (Analysis Request) registration and lifecycle
- Analysis result entry, submission and verification
- Modification of a submitted result and its audit-trail capture
- User accounts, roles and access control (separation of duties)
- Audit trail / activity logging on GxP-relevant records
- Electronic-record integrity (ALCOA+)

**Out of scope, with justification:**

- Invoicing / financial functions — no GxP impact
- Instrument interfacing — not configured in this installation
- Report / certificate **layout** — cosmetic; no data-integrity impact
- Underlying Plone / Zope platform and Docker infrastructure — supplier-supplied
  infrastructure (GAMP Category 1); assessed at configuration level only

## 3. System overview

SENAITE LIMS 2.6.0, deployed via Docker. Full description in VAL-002.
**GAMP 5 category: 4 (configured product)** — justified in VAL-002.

## 4. Validation strategy

The strategy follows **GAMP 5 (2nd edition)** and the FDA **Computer Software Assurance
(CSA)** approach: validation effort is a function of risk and of the critical thinking
applied to each function, not of document volume.

**4.1 Lifecycle (V-model).** Requirements and specification on the left, qualification on
the right, each tier traceable to its verification:

```
URS (VAL-004)  ───────────────►  OQ / PQ intended-use tests (VAL-007)
Functional Spec (VAL-004B) ───►  OQ functional tests (VAL-007)
Configuration / Install  ─────►  IQ (VAL-006)
```

**4.2 Risk-based test rigor (set in VAL-003, applied in VAL-007).** The *Risk Priority* of
each function determines the kind and depth of testing it receives:

| Risk Priority | Verification approach |
|---|---|
| **High** | Full OQ test case **with a challenge / negative test** and objective evidence |
| **Medium** | Scripted functional OQ test with objective evidence |
| **Low** | Documented verification or rationale |

**4.3 Assurance method (CSA).** For high-risk, repeatable data-integrity controls (audit
trail, access control), scripted manual testing is supplemented by **automated testing**
(Python / Selenium). Under CSA, automated verification is a recognised, higher-assurance
method for controls that must behave identically every time; it also provides a repeatable
regression check for future configuration changes. The automation layer is a **planned
enhancement** that supplements — and does not replace — the executed manual OQ evidence
(see VAL-007 §Automation and the companion automation repository).

## 5. Roles and responsibilities

| Role | Responsibility |
|---|---|
| Author (Validation) | Prepares plan, risk assessment, specifications, protocols, report |
| Executor | Executes approved protocols, captures evidence, raises deviations |
| Reviewer | Reviews documents and executed protocols for accuracy |
| Approver | Approves documents; accepts residual risk |

The approver is independent of the author; that independence is the control. In this
portfolio exercise a single author performs the work; the signature blocks model the
segregation that a production validation requires.

## 6. Acceptance criteria

Validation is complete when:

- All planned IQ and OQ test cases are executed;
- Every requirement (VAL-004) is traced through a functional specification (VAL-004B) to an
  executed test with a recorded result (VAL-005);
- All deviations are documented, impact-assessed, and resolved or accepted with justification;
- The ALCOA+ assessment (VAL-011) shows each data-integrity principle addressed by a control;
- The Validation Summary Report (VAL-010) concludes the system fit for intended use, with any
  limitations stated.

## 7. Deviation handling

Any test step whose actual result differs from the expected result is recorded as a deviation
(VAL-009). The protocol is not modified and the step is not retried informally. Each deviation
receives a description, impact assessment, root cause, resolution and approval.

## 8. Deliverables

| ID | Deliverable |
|---|---|
| VAL-001 | Validation Plan |
| VAL-002 | System Description & GAMP Categorisation |
| VAL-003 | Risk Assessment (GAMP 5 2nd-ed method) |
| VAL-004 | User Requirements Specification (URS) |
| VAL-004B | Functional Specification (FS) |
| VAL-005 | Requirements Traceability Matrix |
| VAL-006 | Installation Qualification (IQ) |
| VAL-007 | Operational Qualification (OQ) |
| VAL-008 | Execution Record |
| VAL-009 | Deviation Record |
| VAL-010 | Validation Summary Report |
| VAL-011 | ALCOA+ Data-Integrity Assessment |
| VAL-012 | Evidence Index |

## 9. Performance Qualification (PQ)

For this scope, OQ test cases are designed around the system's **intended use** (the real
laboratory result lifecycle), so they carry the PQ intent. A separate PQ against routine
production use by trained laboratory users is **out of scope** for this portfolio exercise
and is noted as a limitation in VAL-010.

## 10. Regulatory and standards basis

GAMP 5 (2nd Edition) · FDA Computer Software Assurance (CSA, 2022 draft guidance) ·
EU GMP Annex 11 · 21 CFR Part 11 · ALCOA+ data integrity (PIC/S PI 041) · ICH Q9(R1)
Quality Risk Management.

## 11. Test environment

SENAITE LIMS 2.6.0, Docker deployment, browser-based access. Browser name and version
recorded at execution (VAL-008).

## 12. Approval (not effective until signed)

| Role | Name | Signature | Date |
|---|---|---|---|
| Author | Kareem A. Ojo | | |
| Reviewer | | | |
| Approver | | | |

## 13. Revision history

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | Sep 2026 | Kareem A. Ojo | Initial issue |
| 2.0 | Nov 2026 | Kareem A. Ojo | Reconciled execution status across package; adopted GAMP 5 2nd-ed risk method; added Functional Specification (VAL-004B), ALCOA+ assessment (VAL-011) and Evidence Index (VAL-012); added CSA strategy and automation layer; fixed traceability consistency |
