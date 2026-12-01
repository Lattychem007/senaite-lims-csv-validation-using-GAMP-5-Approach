# SENAITE LIMS — Computer System Validation Package

A hands-on **computer system validation (CSV)** project validating **SENAITE LIMS** (an
open-source laboratory information management system) against **GAMP 5 (2nd Edition)**, the
FDA **Computer Software Assurance (CSA)** approach, **EU GMP Annex 11**, **21 CFR Part 11**
and **ALCOA+** data-integrity principles.

**Author:** Kareem A. Ojo · **Version:** 3.0 · **Status:** OQ executed live — **11/11 cases PASS, 0 deviations**

**Scenario:** Oak Life Sciences Ltd (contract QC lab) · client **Happy Hills Pharma Ltd (HHP-001)**,
contact Lisa Chen · sample **FP-0001**, Paracetamol 500 mg Tablets · analysis Assay (%) ·
users analyst1 (Analyst), verifier1 (LabClerk + Verifier). Scenario entities are illustrative.

---

## Purpose

A complete, risk-based validation package for a LIMS, demonstrating the full CSV lifecycle end
to end — validation plan, system description, risk assessment, user requirements, functional
specification, traceability, IQ/OQ, execution, deviations, summary, ALCOA+ assessment and
evidence index. It is a learning / portfolio project on open-source software, **not** a
production validation for a regulated client; scenario entities are illustrative.

## What this package demonstrates

- **Risk that drives testing** — the GAMP 5 2nd-ed two-step method (Severity × Likelihood →
  Risk Class, then × Detectability → Risk Priority), with a written justification for every
  rating. Priority decides test rigor.
- **Traceability to the function** — risk → user requirement → **functional specification
  (named SENAITE function)** → test → evidence, in both directions.
- **Challenge testing** — every High-priority control is tested with a negative/challenge step
  that tries to defeat it (edit the audit trail, self-verify, bypass a role, change a verified
  result), in line with CSA critical thinking.
- **Data integrity shown, not asserted** — an ALCOA+ assessment maps each principle to a
  control and a test.
- **Honest execution** — OQ executed live against the running instance; all 11 cases passed with
  a per-case execution record; one deviation raised and closed; three observations open. The
  package documents what actually happened, including the open configuration findings.

## System under validation

| Attribute | Value |
|---|---|
| System | SENAITE LIMS |
| Version | 2.6.0 (confirmed from the running container) |
| Platform | Plone / Zope / Python |
| Deployment | Docker |
| GAMP 5 category | 4 — configured product |

## Approach

```
Risk (VAL-003) → User Requirement (VAL-004) → Functional Spec (VAL-004B)
   → IQ / OQ with challenge tests (VAL-006 / VAL-007) → Execution + Deviations (VAL-008 / 009)
   → Traceability (VAL-005) → ALCOA+ (VAL-011) → Evidence (VAL-012) → Summary (VAL-010)
                                   + CSA automation layer (Python/Selenium, planned enhancement)
```

Per-case execution records (expected vs. actual, acceptance criteria, evidence) are in
`06-execution/TC-01…TC-11-Execution-Result.md`.

## The package

| ID | Document | Folder |
|---|---|---|
| VAL-001 | [Validation Plan](01-planning/VAL-001-Validation-Plan.md) | `01-planning/` |
| VAL-002 | [System Description & GAMP Categorisation](02-system-description/VAL-002-System-Description.md) | `02-system-description/` |
| VAL-003 | [**Risk Assessment** (GAMP 5 2nd-ed method)](03-risk-assessment/VAL-003-Risk-Assessment.md) | `03-risk-assessment/` |
| VAL-004 | [User Requirements Specification](04-requirements/VAL-004-User-Requirements-Specification.md) | `04-requirements/` |
| VAL-004B | [**Functional Specification**](04-requirements/VAL-004B-Functional-Specification.md) | `04-requirements/` |
| VAL-005 | [Traceability Matrix](04-requirements/VAL-005-Traceability-Matrix.csv) | `04-requirements/` |
| VAL-006 | [Installation Qualification (IQ)](05-qualification/VAL-006-Installation-Qualification.md) | `05-qualification/` |
| VAL-007 | [**Operational Qualification (OQ)** — with challenge tests](05-qualification/VAL-007-Operational-Qualification.md) | `05-qualification/` |
| VAL-008 | [Execution Record](06-execution/VAL-008-Execution-Record.md) | `06-execution/` |
| VAL-009 | [Deviation & Observation Record](06-execution/VAL-009-Deviation-Record.md) | `06-execution/` |
| VAL-010 | [Validation Summary Report](07-summary/VAL-010-Summary-Report.md) | `07-summary/` |
| VAL-011 | [**ALCOA+ Data-Integrity Assessment**](08-data-integrity/VAL-011-ALCOA-Assessment.md) | `08-data-integrity/` |
| VAL-012 | [Evidence Index](09-evidence/VAL-012-Evidence-Index.md) | `09-evidence/` |

## Execution status

| | |
|---|---|
| IQ (IQ-01…06) | **6 / 6 executed and passed** |
| OQ (TC-01…TC-11) | **11 / 11 executed and PASSED** (TC-10 by rationale) |
| Deviations (test failures) | **0** |
| Observations open | 3 (OBS-01, OBS-02, OBS-03) |

- Each High-priority control was tested under a **challenge/negative** step. The headline
  data-integrity finding: a submitted result cannot be silently overwritten — it is **retracted**
  (original retained as *Retracted*) and re-entered, fully attributed and timestamped.
- **DEV-01: closed.** **OBS-01** (auto log-off disabled), **OBS-02** (reason-for-change not
  enforced) and **OBS-03** (Verifier needs a base viewing role) are **open** production-hardening
  items — none affects the validation outcome (see VAL-009).
- **Planned enhancement:** a Python/Selenium automation layer (CSA) for the high-risk audit-trail
  and access-control cases, as a higher-assurance supplement to the executed manual evidence.

## Standards basis

GAMP 5 (2nd Edition) · FDA Computer Software Assurance (CSA) · EU GMP Annex 11 ·
21 CFR Part 11 · ALCOA+ / PIC/S PI 041 · ICH Q9(R1).

## Disclaimer

Prepared as an independent learning and portfolio exercise on open-source software. Not an
official validation of, or affiliated with, the SENAITE project; scenario entities are
illustrative.
