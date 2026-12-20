# Sprint Planning | Patient Flow Management System

> **Conceptual portfolio artifact:** This is a proposed Agile/Scrum sprint plan for a fictional healthcare clinic product. It is not evidence of completed engineering work, a real Scrum Team commitment, or a released healthcare system. All story IDs, capacity assumptions, and timelines are illustrative.

## Purpose

The first four two-week sprints focus on a limited MVP: helping a clinic reliably track a patient from check-in to triage and provider handoff. The aim is to validate one end-to-end workflow with clinic staff before adding labs, billing, predictive estimates, or advanced analytics.

**Planning horizon:** Four illustrative two-week sprints (eight weeks of development, subject to discovery and readiness). A live pilot starts only after release gates are met; it is not promised at the end of Sprint 4.

## Roles and planning principles

- **Product Owner:** Orders the Product Backlog, explains the value and priority of backlog items, and helps clarify acceptance criteria.
- **Developers:** Determine how to deliver a usable increment and collaboratively select work during Sprint Planning according to available capacity.
- **Scrum Master:** Supports useful Scrum events and helps the team address impediments.
- **Clinic stakeholders and QA specialists:** Provide workflow input, test scenarios, and feedback; quality is the whole Scrum Team's responsibility.

**Approach:** Each Sprint has one Sprint Goal and a small set of related candidate stories. Stories may be refined, split, or moved as the team learns. Story points or hours should not be invented as actual team estimates.

## Proposed MVP sprint overview

| Sprint | Sprint goal                                                     | Candidate deliverable                                                                    | Why this comes now                                       |
| ------ | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| 1      | Let a patient check in and alert front-desk staff               | Digital check-in, appointment matching, check-in confirmation, assisted fallback         | First visible workflow and earliest user feedback        |
| 2      | Give authorized staff a trustworthy view of patient progression | Core visit statuses, timestamps, front-desk and triage views, basic permissions          | Establishes shared status before complex handoffs        |
| 3      | Complete the triage-to-provider handoff                         | Triage updates, ready-for-provider queue, status correction/error handling               | Delivers the smallest end-to-end clinic handoff          |
| 4      | Make the MVP safe and operable for a possible pilot             | Regression and accessibility fixes, audit/monitoring capabilities, support guidance, UAT | Reduces release risk rather than packing in new features |

## Sprint 1: Digital check-in foundation

**Sprint Goal:** A patient with an eligible appointment can check in through a simple digital flow, and front-desk staff can verify the result.

**Candidate stories** (proposed local IDs; map to your backlog later):

- **PFM-01, Patient digital check-in:** As a patient, I want to check in digitally so that I can avoid a front-desk queue.
- **PFM-02, Appointment matching:** As a patient, I want the clinic to match my check-in with my scheduled appointment so that the correct visit is updated.
- **PFM-03, Front-desk check-in visibility:** As front-desk staff, I want to see successful check-ins so that I can prepare the next step.
- **PFM-04, Assisted check-in fallback:** As front-desk staff, I want to help patients who cannot use the digital flow so that care is not delayed by accessibility or device issues.

**Acceptance examples:**

- An eligible appointment can be checked in once; a clear confirmation appears.
- An unmatched, duplicate, or invalid submission returns helpful guidance without mistakenly changing another patient's visit.
- Authorized staff can view the associated check-in state.
- Staff can use an approved manual fallback when digital check-in fails.

**Dependencies and risks:** A non-production appointment source, an agreed match/verification method, privacy review, accessible input and error patterns.

**Review demonstration:** Show successful check-in, rejected appointment, and staff-assisted check-in using synthetic records.

## Sprint 2: Status visibility and triage readiness

**Sprint Goal:** Front-desk and nursing staff can see consistent patient status and recognize candidates ready for triage.

**Candidate stories:**

- **PFM-05, Status timeline:** As a patient, I want to see my current visit stage so that I know what happens next.
- **PFM-06, Triage worklist:** As a nurse, I want to see patients ready for triage so that I can coordinate the next handoff.
- **PFM-07, Status timestamps:** As front-desk staff, I want to see when key stages changed so that I can investigate delays.
- **PFM-08, Role-restricted views:** As a clinic manager, I want staff access limited by role so that sensitive visit data is not exposed unnecessarily.

**Acceptance examples:**

- Clearly defined status transitions are reflected in the appropriate views.
- Authorized roles can see only the information needed for their work; unauthorized access is denied.
- Status changes record a timestamp; a failed update is reported rather than silently accepted.
- The patient view avoids disclosing sensitive clinical details.

**Dependencies and risks:** A shared status model, agreed permissions, reliable event logging, and review of patient-visible wording.

**Review demonstration:** Walk a synthetic visit from checked-in to ready-for-triage; demonstrate an access restriction and a failed update.

## Sprint 3: Triage and provider handoff

**Sprint Goal:** Nursing staff can complete the triage workflow and make a patient visible to the assigned provider without relying on informal status calls.

**Candidate stories:**

- **PFM-09, Triage progress:** As a nurse, I want to mark triage as in progress or complete so that the care team sees the next required action.
- **PFM-10, Provider-ready queue:** As a provider, I want to see patients ready to be seen so that I can prepare for consultation.
- **PFM-11, Provider visit status:** As a provider, I want to mark a visit in progress or complete so that staff know its current stage.
- **PFM-12, Handoff correction:** As authorized staff, I want to correct an erroneous visit status with an audit record so that the team can recover from mistakes safely.

**Acceptance examples:**

- The provider list includes only appropriately prepared, assigned patients.
- A completed triage handoff updates relevant authorized views consistently.
- An unauthorized or invalid transition is prevented and produces clear feedback.
- Staff retain a manual escalation route for urgent clinical needs; software does not autonomously assign clinical priority.

**Dependencies and risks:** Confirmed rooming workflow, provider assignment rules, clinics' existing triage procedures, and a clear clinical escalation path.

**Review demonstration:** Complete check-in to provider-ready handoff using synthetic records; test an invalid state change.

## Sprint 4: Quality hardening and pilot readiness

**Sprint Goal:** Validate that the core patient-flow increment is secure, understandable, testable, supportable, and ready for a formal pilot decision.

**Candidate work** (these may be bugs, enablers, or tasks rather than new user stories):

- Regression tests covering core patient journeys and failed handoffs.
- Accessibility checks for patient-facing check-in and status screens.
- Audit logging and operational monitoring for critical status events.
- Staff quick-start guidance and documented fallback procedures.
- Clinical workflow UAT, defect triage, and release-readiness evidence.

**Acceptance examples:**

- Required test journeys pass and critical blockers have been resolved or the release is withheld.
- Privacy and role-permission controls pass the agreed review.
- Pilot support contacts, incident procedures, and rollback arrangements are documented.
- Designated clinical and operational decision-makers provide an explicit go/no-go decision.

**Dependencies and risks:** Availability of representative clinic reviewers, approved test data, security/privacy reviews, and time to address findings.

**Review demonstration:** Show real-time workflow monitoring with synthetic test events, demonstrate recovery from failure, and present the decision checklist.

## Shared Definition of Done (proposed)

For each selected increment/backlog item, the team agrees that:

- Acceptance criteria are met and functional behavior is verified.
- Relevant negative paths, access controls, and changes to existing workflows are tested.
- Accessibility and privacy requirements relevant to the feature are addressed.
- Documentation and monitoring are updated where applicable.
- The integrated increment is usable and can be demonstrated to stakeholders.
- No known critical issue prevents safe use of the Increment; release approval is a separate decision.

## Sprint ceremonies and feedback

| Event                | Proposed cadence                                | Outcome                                                             |
| -------------------- | ----------------------------------------------- | ------------------------------------------------------------------- |
| Sprint Planning      | Start of every two-week Sprint                  | Sprint Goal and achievable Sprint Backlog agreed by Scrum Team      |
| Daily Scrum          | Every working day                               | Developers inspect progress and adapt their plan                    |
| Backlog refinement   | Ongoing, with scheduled collaboration as needed | Splittable, clearer, better-ordered candidate stories               |
| Sprint Review        | End of Sprint                                   | Demonstrate usable Increment and adapt backlog from clinic feedback |
| Sprint Retrospective | End of Sprint                                   | Select practical teamwork or quality improvements                   |

## Dependencies and trade-offs

- **Patient safety:** Status tracking assists coordination but does not replace staff triage or clinical judgment.
- **Privacy:** Start with least-privilege access and synthetic data; production patient information requires authorization and controls.
- **Integrations:** Avoid assuming production EHR, scheduling, laboratory, or billing connections exist in the MVP.
- **Scope:** Defer wait-time prediction, lab workflows, billing, follow-up scheduling, and advanced analytics until the base handoff is validated.
- **Capacity:** Re-plan backlog selections if team estimates or UAT findings suggest the scope is too large.

## Sprint-to-release traceability

| Sprint | Primary epic alignment                                                                      | Release                                         |
| ------ | ------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| 1      | Epic 1 — Digital Check-In & Intake                                                          | R1 limited MVP pilot candidate                  |
| 2      | Epic 2 — Real-Time Patient Status Tracking; Epic 9 — Admin & Configuration (minimum access) | R1 limited MVP pilot candidate                  |
| 3      | Epic 3 — Smart Triage & Rooming; Epic 4 — Provider Workflow Optimization                    | R1 limited MVP pilot candidate                  |
| 4      | Cross-cutting QA, security, access, accessibility and operational readiness                 | Supports R1 go/no-go; does not guarantee launch |

Remaining epics continue in later proposed releases (R1.1, R2, R3). See `Release Plan.md` for release scope and gates.

## Portfolio integrity statement

This is a **planning simulation**, not a shipped project. The story identifiers and sprint assignments are illustrative. No real velocity, release date, clinical safety approval, user research, or KPI uplift is claimed. The case-study `results.md` should also distinguish hypothetical outcomes from observed evidence.

## Related artifacts

- `Release Plan.md` — release slices, pilot strategy and go/no-go criteria
- `Diagrams/sprint-release-plan.png` — conceptual multi-Sprint summary
- `Diagrams/delivery-workflow.png` — conceptual workflow and release gates
- `../case-studies/case-study-1/backlog.md` — epic overview
- `../case-studies/case-study-1/user-stories.md` — portfolio user stories
- `../case-studies/case-study-1/acceptance-criteria.md` — acceptance criteria examples

_Paths are relative to the `Sprint Plan/` folder and assume the existing project directories match these names._
