# Q3 2026 Roadmap | Patient Flow Management System

> **Portfolio scenario:** This is a proposed roadmap for a fictional clinic product, not a record of features shipped in 2026. Dates, scope, and targets are planning assumptions.

## Objective

Establish a safe, usable foundation for patient check-in and coordinated movement from front desk to triage and provider. Pilot with one clinic before broader rollout.

## Outcomes we want

- Patients can check in without relying on a front-desk queue.
- Authorized staff can see a consistent, up-to-date patient status.
- Nurses and providers can coordinate handoffs without repeated calls or manual status checks.
- Establish baseline measurements for check-in-to-triage time, total visit time, and staff adoption.

## Delivery roadmap

| Period    | Theme                     | Proposed deliverables                                                                                                                                         | Evidence of readiness                                                                           |
| --------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| July      | Discover and validate     | Map current patient journey; interview patients and clinic staff; define workflow states; prototype check-in and staff views                                  | Stakeholder-approved journey map, usability feedback, prioritized MVP backlog                   |
| August    | Build MVP foundations     | Appointment lookup and digital check-in; accessible error and staff-assisted fallback; basic status timeline; minimal role-based permissions and audit events | Functional tests for check-in and permissions; clinic users can complete a scripted walkthrough |
| September | Coordinate care and pilot | Triage queue and status transitions; basic provider-ready list; limited operational reporting; one-clinic pilot                                               | UAT sign-off, monitoring and rollback readiness, pilot feedback and baseline KPI reporting      |

## Scope guardrails

**In scope for Q3:** check-in, identity/appointment matching, status visibility, staff handoffs, essential access controls, and pilot feedback.

**Deferred:** predictive wait times, full EHR integration, lab orders, digital payments, advanced analytics, and complex triage automation. Clinical urgency decisions remain with trained staff under approved protocols.

## Key dependencies and risks

- **Patient data and access:** Use synthetic data in demos; agree on minimum-needed data, role permissions, and auditability before pilot.
- **Appointment source:** Confirm whether scheduling data comes from manual entry, a test feed, or a future integration.
- **Clinical workflow differences:** Validate status names and handoffs with front-desk, nursing, and provider representatives.
- **Adoption:** Keep a staff-assisted check-in option and gather accessibility feedback.

## Decision checkpoint at quarter end

Proceed to workflow expansion only if pilot staff can reliably complete check-in, triage handoff, and provider handoff; privacy and access controls pass review; and no unresolved critical defects block rollout.

## Links to case study

See `case-studies/case-study-1/` for the problem statement, personas, backlog, wireframes, acceptance criteria, and sprint plan. Adapt this path if your folder name differs.
