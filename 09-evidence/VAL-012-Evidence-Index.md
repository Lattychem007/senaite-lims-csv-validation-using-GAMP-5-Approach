# VAL-012 — Evidence Index

## SENAITE LIMS 2.6.0

| Field | Value |
|---|---|
| Document ID | VAL-012 |
| Version | 1.0 |
| Author | Kareem A. Ojo |
| Date | Nov 2026 |

Each piece of objective evidence (screenshot or log) is listed with what it shows and the
test step it supports. File names are the executor's capture convention; place the image
files in `09-evidence/` alongside this index.

| Evidence ID | Supports | What it shows | File | Captured |
|---|---|---|---|---|
| EV-IQ01 | IQ-01 | `pip show senaite.lims` → version 2.6.0 | iq01-version.png | ☐ |
| EV-IQ02 | IQ-02 | `docker compose ps` → containers running | iq02-containers.png | ☐ |
| EV-IQ03 | IQ-03 | Dashboard loaded | iq03-dashboard.png | ☐ |
| EV-IQ04 | IQ-04 | Site initialised | iq04-site.png | ☐ |
| EV-IQ05 | IQ-05 | Admin login | iq05-login.png | ☐ |
| EV-IQ06 | IQ-06 | Platform footer (Plone/Zope) | iq06-platform.png | ☐ |
| EV-01a | TC-01.1 | Assay 98.5, *To be verified* | tc01-before.png | ☐ |
| EV-01b | TC-01.2 | Result changed 98.5 → 99.2 | tc01-change.png | ☐ |
| EV-01c | TC-01.3 | Audit log: old/new value, user, timestamp | tc01-auditlog.png | ☐ |
| EV-01d | TC-01.4 | Reason-for-change state (OBS-02) | tc01-reason.png | ☐ |
| EV-01e | TC-01.5 | No edit/delete control on audit entry | tc01-immutable.png | ☐ |
| EV-02a…c | TC-02 | Self-verification setting; submit; blocked self-verify | tc02-*.png | ☐ |
| EV-03a…b | TC-03 | No hard delete; cancelled record retained | tc03-*.png | ☐ |
| EV-04a…c | TC-04 | Audit log present; actions logged; no edit/disable | tc04-*.png | ☐ |
| EV-05 | TC-05 | Named user + timestamp on entries | tc05-attribution.png | ☐ |
| EV-06a…b | TC-06 | Distinct roles; Analyst blocked from verify | tc06-*.png | ☐ |
| EV-07a…b | TC-07 | Verified status; silent change blocked | tc07-*.png | ☐ |
| EV-08 | TC-08 | Result bound to sample ID | tc08-binding.png | ☐ |
| EV-09 | TC-09 | System timestamp, no edit field | tc09-timestamp.png | ☐ |
| EV-10 | TC-10 | Backup/recovery rationale note | tc10-rationale.md | ☐ |
| EV-11 | TC-11 | Individual login required | tc11-auth.png | ☐ |
| SCR-000…004 | Automation | OQ-AUD-001 Selenium screenshots (login + steps) | automation/evidence/ | ☐ (in progress) |

*Tick each box as the evidence file is added to the repository.*
