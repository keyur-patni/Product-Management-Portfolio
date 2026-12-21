# Sprint Plan | Patient Flow Management System

> **Portfolio case study:** This is a proposed sprint plan for KP Clinic

## Overview

The first release focuses on a simple, reliable patient journey: **digital check-in → patient status visibility → triage → provider handoff**. Rather than attempting to deliver every feature in the product backlog at once, the team would validate these core workflows with clinic staff before expanding into lab coordination, billing, follow-up scheduling, or advanced analytics.

The MVP is planned over **four illustrative two-week sprints (eight weeks)**. Each sprint should produce a usable, tested increment where possible. A pilot would only proceed after appropriate clinical, privacy, security, and operational reviews.

## MVP Scope and Priorities

**Included in the proposed MVP**

- Digital check-in with appointment matching and a staff-assisted fallback
- Basic patient status timeline and timestamps
- Front-desk and nurse views of checked-in/triage-ready patients
- Triage status updates and provider-ready queue
- Basic role-based access permissions, error handling, and auditability
- End-to-end validation, accessibility checks, and pilot readiness

**Deferred to later releases**

- Predictive wait-time estimates and automated delay notifications
- Lab order/result integration
- Billing and payment processing
- Follow-up appointment scheduling
- Full operational analytics and configurable rules

The seven Figma wireframes illustrate the broader product vision; **not every illustrated screen is part of the MVP**.

## Four-Sprint Summary

| Sprint        | Primary Goal                   | Proposed Scope                                                                         | Validation Focus                                 |
| ------------- | ------------------------------ | -------------------------------------------------------------------------------------- | ------------------------------------------------ |
| 1 (Weeks 1–2) | Enable digital check-in        | Appointment lookup, check-in confirmation, front-desk visibility, assisted fallback    | Valid, invalid, duplicate, and assisted check-in |
| 2 (Weeks 3–4) | Make patient progress visible  | Status timeline, timestamps, triage-ready worklist, essential access controls          | Status accuracy and authorized access            |
| 3 (Weeks 5–6) | Coordinate clinical handoffs   | Nurse triage updates, provider-ready dashboard, status correction and failure handling | End-to-end front-desk → nurse → provider flow    |
| 4 (Weeks 7–8) | Prepare a safe pilot candidate | Regression fixes, accessibility, audit/monitoring, staff guidance, UAT                 | Release-readiness evidence and go/no-go review   |

## Sprint 1: Digital Check-In Foundation

**Sprint Goal:** Patients with eligible appointments can check in without relying exclusively on the front desk, and staff can confirm who has arrived.

**Candidate user stories**

- **PFM-01:** As a patient, I want to check in digitally so that I can avoid waiting in a front-desk line.
- **PFM-02:** As a patient, I want my check-in matched to the correct appointment so that my visit status is accurate.
- **PFM-03:** As front-desk staff, I want to see completed check-ins so that I can prepare the next step.
- **PFM-04:** As front-desk staff, I want to assist patients who cannot check in digitally so that the system does not become a barrier to care.

**Acceptance examples**

- Valid appointment details produce a clear success confirmation and a single check-in record.
- Invalid or unmatched details show actionable guidance without modifying another patient's record.
- Authorized front-desk staff can see new check-ins.
- A staff-assisted fallback is available if digital check-in cannot be completed.

**Dependencies and risks:** Appointment data source, identity-matching rules, accessible form design, and privacy review. Use synthetic records in demonstrations.

**Sprint Review demonstration:** Complete a successful check-in, handle an invalid appointment, and show staff-assisted check-in.

## Sprint 2: Patient Status and Triage Visibility

**Sprint Goal:** Patients and authorized clinic staff can see reliable visit-stage information, and nurses can identify patients ready for triage.

**Candidate user stories**

- **PFM-05:** As a patient, I want to see my current visit stage so that I know what happens next.
- **PFM-06:** As a nurse, I want to see patients ready for triage so that I can organize the next handoff.
- **PFM-07:** As front-desk staff, I want status timestamps so that I can identify delays and missing updates.
- **PFM-08:** As a clinic manager, I want staff access limited by role so that sensitive information is shared appropriately.

**Acceptance examples**

- Status transitions and timestamps appear consistently in authorized views.
- Unauthorized roles cannot access restricted patient information.
- Failed status updates report an error and do not silently change the record.
- Patient-facing views avoid exposing unnecessary clinical information.

**Dependencies and risks:** Agreed visit-stage definitions, event logging, role permissions, and confidentiality requirements.

**Sprint Review demonstration:** Move a synthetic visit from checked in to ready for triage; test denied access and a failed status update.

## Sprint 3: Triage-to-Provider Handoff

**Sprint Goal:** Nursing staff can complete the triage handoff and notify the assigned provider through a shared workflow.

**Candidate user stories**

- **PFM-09:** As a nurse, I want to update triage progress so that the care team knows when a patient is ready.
- **PFM-10:** As a provider, I want to view patients ready for consultation so that I can plan my next visit.
- **PFM-11:** As a provider, I want to update visit status so that staff can coordinate the next step.
- **PFM-12:** As authorized staff, I want to correct an incorrect status with an audit record so that mistakes can be resolved safely.

**Acceptance examples**

- A provider sees only appropriately assigned, ready-for-provider patients.
- Triage completion updates the correct authorized views.
- Invalid and unauthorized status transitions are rejected with clear feedback.
- Staff retain a manual clinical escalation process; the system does not make independent triage decisions.

**Dependencies and risks:** Clinic-approved handoff process, provider assignment, rooming workflow, and clinical escalation rules.

**Sprint Review demonstration:** Show the full check-in-to-provider-ready workflow and recovery from an incorrect status.

## Sprint 4: Quality and Pilot Readiness

**Sprint Goal:** Confirm that the core patient-flow increment is understandable, secure, accessible, supportable, and ready for a formal pilot decision.

**Candidate work**

- Complete end-to-end functional and regression checks.
- Validate accessibility of patient check-in and status screens.
- Verify role-based permissions and audit logging.
- Address critical workflow defects and document manual fallbacks.
- Conduct clinic-staff UAT using approved test data.
- Prepare training, monitoring, incident response, and rollback arrangements.

**Acceptance examples**

- Critical patient-flow test scenarios pass without unresolved release-blocking defects.
- Required security, privacy, and permissions reviews are complete.
- Staff can demonstrate safe handling of common success and failure scenarios.
- Authorized stakeholders review pilot-readiness evidence and record a go/no-go decision.

**Dependencies and risks:** UAT availability, privacy/security approval, defect resolution time, and operational support capability.

**Sprint Review demonstration:** Present representative tested workflows, outstanding risks, and pilot-readiness evidence. Sprint completion **does not automatically authorize a production release**.

## Key Delivery Risks and Mitigations

| Risk                                                     | Mitigation                                                                                                |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Delays from appointment data or integration dependencies | Start with an approved test feed or synthetic appointments; validate integration feasibility early        |
| Patients struggle with digital check-in                  | Provide accessible forms, clear errors, and staff-assisted fallback                                       |
| Patient status becomes stale or incorrect                | Validate timestamps, status transitions, and correction/retry flow                                        |
| Unauthorized exposure of patient information             | Apply least-privilege access and test permission boundaries before pilot                                  |
| Clinic workflows vary                                    | Review proposed handoffs with front-desk, nursing, and provider stakeholders                              |
| Four-sprint scope exceeds real capacity                  | Re-estimate with Developers, split stories, and defer low-value functionality instead of reducing quality |

## Definition of Done and Pilot Decision

A backlog item is Done only when the Scrum Team's agreed quality and acceptance expectations are met, including applicable testing, access controls, and documentation. An integrated, usable increment should be available for review at the end of each sprint.

**Pilot release is a separate decision.** It requires acceptable UAT results, no unresolved critical blockers, relevant privacy/security and clinical workflow approvals, training/support readiness, and a documented fallback or rollback plan.

## How Sprint Feedback Shapes the Backlog

At each Sprint Review, clinic stakeholders inspect the increment and share usability or workflow concerns. The Product Owner uses this feedback to adjust Product Backlog ordering. The Developers plan the next Sprint based on capacity, technical dependencies, and what they learned. Detailed candidate story breakdowns and release gates are documented in the portfolio's Sprint Planning and Release Plan artifacts.

## Related Documents

- [Product Backlog](backlog.md)
- [User Stories](user-stories.md)
- [Acceptance Criteria](acceptance-criteria.md)
- [Prioritization](prioritization.md)
- [Roadmap](roadmap.md)
- [Delivery Plan](delivery.md)
- [Detailed Sprint Planning](../../Sprint%20Plan/Sprint%20Planning.md)
- [Release Plan](../../Sprint%20Plan/Release%20Plan.md)

_Story IDs PFM-01 through PFM-12 are proposed traceability labels for this exercise. Align them with the full backlog before presenting these as formal identifiers. The release and sprint files should also be revised together if scope or timing changes._
