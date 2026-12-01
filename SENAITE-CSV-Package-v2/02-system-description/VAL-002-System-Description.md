# VAL-002 — System Description & GAMP Categorisation

## SENAITE LIMS

| Field | Value |
|---|---|
| Document ID | VAL-002 |
| Version | 2.0 |
| Author | Kareem A. Ojo |
| Date | Nov 2026 |

---

## 1. System identification

| Attribute | Value | Source |
|---|---|---|
| System name | SENAITE LIMS | Dashboard |
| Version | 2.6.0 | `docker exec <instance> pip show senaite.lims` |
| Platform | Plone / Zope (Python) | Repository / application footer |
| Deployment | Docker | `docker compose ps` |
| Database | ZODB | Deployment |
| Access | Browser-based (HTTP) | Browser |

## 2. Intended use

SENAITE LIMS manages the laboratory testing lifecycle: registration of samples, recording
and verification of analytical results, and publication of results. Within this validation
it is treated as a system holding **GxP-relevant records** whose integrity, attributability
and traceability must be assured.

**Operating scenario:** Oak Life Sciences Ltd, an independent contract QC laboratory, uses
SENAITE to record assay testing for its client **Happy Hills Pharma Ltd (client ID HHP-001)**.
Representative sample: **Paracetamol 500 mg Tablets**, analysis service **Assay (%)**. This
single scenario is used consistently across all qualification documents.

## 3. GAMP 5 categorisation

**Category 4 — configured product.**

SENAITE is an existing open-source software product adapted using its built-in configuration
tools — clients, sample types, analysis categories and services, user roles and workflows —
to match the laboratory's processes, **without changing the underlying source code**.
Validation therefore focuses on the configuration and the intended use, while the core
software is leveraged from the community build. Any custom code or bespoke add-on would be
assessed separately as **GAMP Category 5**. Basis: GAMP 5 (2nd Edition) software
categorisation.

## 4. Key software functions (basis for functional traceability)

The functions below are the units the Functional Specification (VAL-004B) and OQ (VAL-007)
trace to. Named where SENAITE's architecture exposes them:

| Fn ID | Function | SENAITE implementation |
|---|---|---|
| FN-01 | Register a sample (Analysis Request) | `AnalysisRequest` add form / workflow |
| FN-02 | Enter & submit an analysis result | `AnalysisResult.setResult` → *submit* transition |
| FN-03 | Verify a result (second-person review) | *verify* workflow transition; self-verification guard |
| FN-04 | Modify a submitted result | `setResult` on a submitted analysis → audit capture |
| FN-05 | Audit trail / activity log | `senaite.core` audit log (per-object history) |
| FN-06 | Role-based access control | Zope/Plone roles & groups (Analyst, Verifier, …) |
| FN-07 | Cancel / invalidate (no hard delete) | *cancel* / *invalidate* transitions; record retained |
| FN-08 | Authentication | Plone/Zope login (individual credentials) |

## 5. Workflow states (observed)

**Sample (Analysis Request) lifecycle:**
Reception pending → Results pending → To be verified → Verified → Published

**Analysis lifecycle:**
Unassigned → Assigned → To be verified → Verified → Published

The "To be verified → Verified" transition separates result entry from verification — the
electronic form of a second-person review (FN-03).

## 6. Electronic-records inventory

| ID | Record | GxP-critical |
|---|---|---|
| REC-01 | Client | No (reference data) |
| REC-02 | Sample / Analysis Request | Yes |
| REC-03 | Analysis result | Yes |
| REC-04 | Result verification | Yes |
| REC-05 | User account and role | Yes |
| REC-06 | Audit trail / activity log | Yes |
| REC-07 | Published report | Yes |

## 7. User roles (observed in Users & Groups)

SENAITE provides role-based access via groups, with distinct roles including **Analyst**
(result entry) and **Verifier** (result verification), supporting separation of duties.
Additional roles: Lab Manager, Lab Clerk, Preserver, Publisher, Sampler, Sampling
Coordinator, and Manager (admin).

## 8. Approval

| Role | Name | Signature | Date |
|---|---|---|---|
| Author | Kareem A. Ojo | | |
| Reviewer | | | |
