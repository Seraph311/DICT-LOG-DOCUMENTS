# Consolidated TODO List

All remaining information that must be supplied or confirmed by the project team
(and, where noted, the stakeholder/office) is grouped below. Nothing in this list
should be filled with invented data, counts, names, screenshots, or results.

## A. Team, course, and document identity

- [ ] **Official project/capstone title** as submitted — team.
- [ ] **Group member names and roles** (and who did what) — team. Also needed in
      `se/README.md`.
- [ ] **Course, adviser, and institution details** — team. Also needed in
      `se/README.md`.
- [ ] **Formal methodology label and justification** — team/adviser.
- [ ] **References/literature review** actually used and required citation style —
      team.
- [ ] **Final submission date and manuscript formatting requirements** — team.
- [ ] **License choice** for the source code (`se/LICENSE` currently absent) — team.
- [ ] **Public documentation repository URL/remote and final commit** (if published)
      — team.
- [ ] **Document control/versioning responsibility** for future revisions — team.

## B. Deployment record and evidence

- [ ] **Exact deployment visitor count** — from the actual deployment database or
      backup, not the local development seed database. Use the aggregate query in
      `10_deployment/deployment_record.md#exact-deployment-visitor-count`; record
      query date, data source, metric definition (visit entries vs distinct
      visitors), and result. Also confirm whether "at least 50 visitors" refers to
      visit entries or unique visitors.
- [ ] **Excluded non-deployment rows rule** (if the deployment database contains
      seed/demo rows) — operator/team.
- [ ] **Deployment location/hosting, URL, server/device details, browser used** —
      team.
- [ ] **Deployed build/version/commit and environment configuration summary
      (without secrets)** — team.
- [ ] **Names/roles of team members and DICT personnel involved in deployment** —
      team.
- [ ] **Date/author of the deployment account and any deployment logbook** — team.
- [ ] **Consent script/wording, consent recording method (verbal/written), and
      aggregate count of visitors who declined** — team.
- [ ] **Deployment evidence**: genuine screenshots/photos, DICT approval/acceptance
      letter or memorandum, incident/downtime notes — team; add to `assets/` with
      captions and privacy checks.
- [ ] **Confirm whether any CSM responses were collected during deployment** and, if
      needed, record only aggregate counts from the deployment database — team.
- [ ] **Deployment record sign-off** (who confirms the account is accurate) — team.

## C. Stakeholder feedback and Time Out decision

- [ ] **Date feedback was received** — team.
- [ ] **Stakeholder name, position/role, and office** (only with permission) — team.
- [ ] **How feedback was obtained** (meeting/interview/demonstration/informal) and
      whether during or after the deployment — team.
- [ ] **Team members who received the feedback** — team.
- [ ] **Decision on the Time Out feedback**: remove Time Out, simplify it, keep it,
      or other, with rationale — team/stakeholder. Current code at HEAD still
      requires name + contact number + CSM for public Time Out.
- [ ] **If changed or planned**: branch/commit/date, revised behavior, requirement
      change, migration/backward-compatibility decision, and updated tests — team.
      Do not claim a change that is not in the source repository.
- [ ] **Response communicated back to the stakeholder** (if any) — team.
- [ ] **Visitor evaluation** (only if required by the course): plan, participants,
      consent, instrument, and results — clearly label as a new evaluation, since
      no visitor feedback was collected during deployment — team.

## D. Privacy, consent, and retention

- [ ] **Confirmation of whether a consent checkbox/visitor-log privacy notice is
      required** for any future direct public use — team/adviser/DICT.
- [ ] **Privacy notice/consent wording to display in the app** (if required) —
      team/office.
- [ ] **Records retention and disposal schedule** — team/office.
- [ ] **Backup retention, access control, and secure disposal procedure** — team.
- [ ] **Data subject request/contact procedure for privacy inquiries** — team/office.
- [ ] **Institutional/DICT privacy approval, memorandum, or PIA/DPIA references**
      (if required) — team/office.
- [ ] **Ethics/consent approval details for the deployment**, if required by the
      institution — team.

## E. Technical verification and production decisions

- [ ] **Rerun `npm audit` and record the full output with date** in
      `07_testing/test_results.md`; the 2026-12-29 `npm install` output reported 0
      vulnerabilities but a full audit was not re-run separately, while the
      2026-11-25 historical record noted 6 high dev-toolchain findings — team.
- [ ] **Resolve/code decisions for documented issues** in
      `12_issues_and_improvements/issues_and_recommendations.md`:
      - [ ] Time Out feedback (ISS-01)
      - [ ] Public visitor honeypot binding (ISS-02)
      - [ ] Client/server Asia/Manila date consistency and client CSM future-date
            validation (ISS-03)
      - [ ] Seed timezone sensitivity (ISS-04)
      - [ ] Visitor table purpose filter from live lookups (ISS-05)
      - [ ] Admin UI gaps: password reset, audit paging/filters, comments range,
            age groups (ISS-06)
      - [ ] Forbidden page copy (ISS-07)
      - [ ] Forecast zero-visit period handling (ISS-08)
      - [ ] Session invalidation on password reset (ISS-09)
      - [ ] Shared rate-limit store for multi-instance (ISS-10)
      - [ ] CSM comment import support (ISS-13)
      - [ ] Frontend/E2E/accessibility tests (ISS-14)
      - [ ] Audit date filter validation (ISS-16)
- [ ] **Production-readiness plan** (if pursued): reverse proxy/TLS, process
      manager, deployment automation/CI, backup schedule and restore test,
      monitoring/logging, least-privilege DB role — team/operators.
- [ ] **If the team fixes any issue, update the relevant docs and add tests** —
      team.

## F. Assets and published links

- [ ] Add genuine, privacy-checked screenshots/evidence to `assets/` and complete
      the asset register in `assets/README.md` — team.
- [ ] Add the deployed application URL (if any) to the manuals and deployment record
      — team.
- [ ] Add any repository links (source and documentation) requested by the course —
      team.

## Where each item appears in the docs

| Group | Documents referencing the TODOs |
| --- | --- |
| A | `README.md`, `01_project_background/*`, `12_issues_and_improvements/references_and_appendices.md`, `../se/README.md` |
| B | `10_deployment/deployment_record.md`, `11_feedback/visitor_feedback.md`, `08_security_and_privacy/privacy_and_consent.md` |
| C | `11_feedback/stakeholder_feedback.md`, `12_issues_and_improvements/issues_and_recommendations.md` |
| D | `08_security_and_privacy/privacy_and_consent.md`, `10_deployment/deployment_record.md` |
| E | `07_testing/test_results.md`, `12_issues_and_improvements/issues_and_recommendations.md` |
| F | `assets/README.md`, `09_manuals/*`, `10_deployment/deployment_record.md` |

Return to the [documentation index](README.md).
