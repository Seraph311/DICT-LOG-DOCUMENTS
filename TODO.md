# Consolidated TODO List

All remaining information that must be supplied or confirmed by the project team
(and, where noted, the stakeholder/office) is grouped below. Nothing in this list
should be filled with invented data, counts, names, screenshots, or results.

## A. Remaining document control

- [ ] **Final submission date and manuscript formatting requirements** — team.
- [ ] **Public documentation repository URL/remote and final commit** (if published)
      — team.
- [ ] **Document control/versioning responsibility** for future revisions — team.

## B. Deployment record

- [ ] **Exact local deployment URL/port and device/browser details** — team. The
      application and database were hosted locally alongside the official
      Google Sheets logsheet; see `10_deployment/deployment_record.md`.
- [ ] **Deployed build/version/commit and environment configuration summary
      (without secrets)** — team.
- [ ] **Date/author of the deployment account and any deployment logbook** — team.
- [ ] **Consent recording method and aggregate count of visitors who declined** —
      team.
- [ ] **Deployment incident/downtime notes** — team.
- [ ] **Confirm whether any CSM responses were collected during deployment** and, if
      needed, record only aggregate counts from the deployment database — team.

## C. Stakeholder feedback and Time Out decision

- [ ] **Date feedback was received** — team.
- [ ] **Stakeholder name, position/role, and office** (only with permission) — team.
- [ ] **How feedback was obtained** (meeting/interview/demonstration/informal) and
      whether during or after the deployment — team.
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

## D. Technical verification and production decisions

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

## E. Published links

- [ ] Add any repository links (source and documentation) requested by the course —
      team.

## Where each item appears in the docs

| Group | Documents referencing the TODOs |
| --- | --- |
| A | `README.md`, `12_issues_and_improvements/references_and_appendices.md` |
| B | `10_deployment/deployment_record.md`, `11_feedback/visitor_feedback.md` |
| C | `11_feedback/stakeholder_feedback.md`, `12_issues_and_improvements/issues_and_recommendations.md` |
| D | `07_testing/test_results.md`, `12_issues_and_improvements/issues_and_recommendations.md` |
| E | `README.md`, `12_issues_and_improvements/references_and_appendices.md` |

Return to the [documentation index](README.md).
