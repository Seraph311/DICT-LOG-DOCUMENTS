# Project Background and Context

## Project title

**DICT Logsheet Web Application: Modernizing the Google Sheets-Based Visitor
Logging System with an Integrated Online Client Satisfaction Measurement (OCSM)
Module and Analytics Dashboard** (academic capstone prototype).
The source repository is named `dict-logsheet` (root `package.json`) and the class
repository is `se/` (remote `git@github.com:Seraph311/DICT-LOG.git`).

**Project team:** Josiel De Rosa, Jay Ann Velasco, Aaron Murillon, Gilbert
Quintela, Michael Salva, Jam Zabala, James Mayor, John Erick Quiozon, Kyle
Abadeza, Mark Banal, and Rachelle Notario.

**Course adviser:** Aeron Dave Enova.

## Setting

The project is for the **DICT Camarines Norte Provincial Office**. The office
maintains a visitor logsheet and a separate client satisfaction survey:

1. A **Google Sheets visitor logsheet** with `Form`, `Data`, and `Dashboard`
   sheets and a Save button.
2. A separate **Google Form** named **DICT Online Client Satisfaction Measurement
   (CSM)**.

The source code and documentation use the office name and the CSM texts because
they are part of the project domain. No real visitor, CSM, or personnel records are
included in either repository.

## Problem addressed

As described by the project team, the existing setup splits visitor logging and
client satisfaction measurement across two Google tools. The repository's existing
system notes and tests record these limitations and goals:

- Two separate data-entry points and two separate data stores.
- Limited validation and no role-based access control or audit trail in the
  logsheet workflow.
- No built-in visitor time tracking, satisfaction-response linkage to the visit
  workflow, summary exports, or forecast.
- Privacy concerns around unnecessary fields; the CSM email field was removed
  from the prototype during development (migration `010_remove_csm_email.sql` and
  related commits on 2026-11-23).
- The old form workflow had a usability issue where the user reportedly had to
  click outside the text box before saving (recorded in the project working notes
  as a requirement to eliminate; no independent observation log is stored).

## Proposed response

The prototype consolidates the workflow into one web application:

- A React single-page front end for public visitors and authenticated staff.
- A Node.js/Express REST API with Zod validation.
- A PostgreSQL database with plain SQL migrations and a synthetic development seed.
- Role-based access for `front_desk` and `administrator` accounts.
- Public Time In, public Time Out requiring a completed CSM survey, and a
  standalone public CSM survey.
- Administrator analytics, weekly/monthly forecast API, CSV/PDF aggregate exports,
  lookup/user management, audit log, and legacy CSV import.

The system was **not** connected to DICT's production systems and **did not
replace** the official Google Sheets logsheet. It was run locally as a
side-by-side trial from November 26 – December 13, 2026, not as a full production
deployment. A DICT employee entered the official record; the project team
verbally asked visitors for consent before also recording their information in
the local prototype. See
[`../10_deployment/deployment_record.md`](../10_deployment/deployment_record.md).

## Stakeholders

| Stakeholder | Known involvement | Evidence |
| --- | --- | --- |
| DICT Camarines Norte Provincial Office | Owner of the existing logsheet and CSM process; side-by-side deployment site | Project brief and deployment record supplied by the team |
| DICT employee(s) at the office | Filled the official logsheet and entered consented visitor details into the prototype during deployment | Team-provided deployment account |
| Visitors / clients | Visitors whose details were logged; not direct users of the prototype during deployment | Team-provided deployment account |
| Project team | Built the prototype, asked for consent during deployment, and supplied stakeholder feedback | Git history and team-provided notes |
| Course adviser | Academic evaluation | Aeron Dave Enova; supplied by the team |

## Context of this documentation

This documentation repository was prepared on **2026-12-29** from the source
repository at commit `a5f47b0` (branch `main`), including its code, migrations,
tests, package manifests, and git history. It deliberately distinguishes:

- **Implemented and verified** behavior.
- **Implemented but not verified in this documentation pass** (if any).
- **Not implemented** or unverified operational details, marked `TODO:`.
