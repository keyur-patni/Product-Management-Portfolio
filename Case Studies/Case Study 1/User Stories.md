# User Stories | Patient Flow Management System

> **Portfolio case study:** KP Clinic is fictional. These are proposed requirements for discussion, not features implemented or validated in a live clinic. R1 is the limited MVP pilot candidate; R1.1, R2 and R3 are future release concepts.

## How to Read This Backlog

Each story has a stable **PFM-XX** ID, an epic, and a proposed release. These are product requirements, not technical tasks. Stories are candidates for refinement; the Scrum Team would estimate and select work based on capacity. The twelve MVP planning IDs **PFM-01 through PFM-12** match the revised sprint plan. Other MVP enablers such as clinical escalation and auditability are explicitly included in this full backlog.

**Story format:** As a [user], I want [goal] so that [benefit].

## E01: Digital Check-In & Intake

- **PFM-01 | R1:** As a **patient**, I want to check in digitally so that I can avoid waiting in a front-desk line.
- **PFM-02 | R1:** As a **patient**, I want to match my check-in to the correct appointment so that I can keep my visit status accurate.
- **PFM-03 | R1:** As a **front-desk staff**, I want to see completed check-ins so that I can prepare the next step.
- **PFM-04 | R1:** As a **front-desk staff**, I want to assist patients who cannot check in digitally so that I can avoid making digital access a barrier to care.
- **PFM-13 | R1.1:** As a **patient**, I want to complete required intake forms before my visit so that I can avoid repeating information at the clinic.
- **PFM-14 | R1.1:** As a **front-desk staff**, I want to see which required intake forms are incomplete so that I can help patients finish them.

## E02: Real-Time Patient Status Tracking

- **PFM-05 | R1:** As a **patient**, I want to see my current visit stage so that I can know what happens next.
- **PFM-07 | R1:** As a **front-desk staff**, I want to see timestamps for key visit stages so that I can identify delays or missing updates.
- **PFM-15 | R1:** As a **front-desk staff**, I want to see a shared view of current patient statuses so that I can answer workflow questions accurately.
- **PFM-16 | R1:** As a **nurse**, I want to see an error when a status update fails so that I can avoid acting on incorrect information.

## E03: Smart Triage & Rooming

- **PFM-06 | R1:** As a **nurse**, I want to see patients ready for triage so that I can organize the next handoff.
- **PFM-09 | R1:** As a **nurse**, I want to update triage progress so that I can keep the care team informed.
- **PFM-17 | R1.1:** As a **nurse**, I want to see room availability so that I can coordinate patient rooming.
- **PFM-18 | R1.1:** As a **front-desk staff**, I want to flag an unscheduled arrival for staff assessment so that I can ensure walk-ins follow the clinic process.
- **PFM-19 | R1:** As a **nurse**, I want to see approved clinical escalation guidance so that I can know when to contact trained clinical staff.

## E04: Provider Workflow Optimization

- **PFM-10 | R1:** As a **provider**, I want to view assigned patients ready for consultation so that I can plan my next visit.
- **PFM-11 | R1:** As a **provider**, I want to update visit status so that I can help staff coordinate the next step.
- **PFM-12 | R1:** As a **authorized staff member**, I want to correct an incorrect visit status with an audit record so that I can resolve mistakes safely.
- **PFM-20 | R1.1:** As a **provider**, I want to view the relevant intake and triage summary so that I can prepare for a consultation.
- **PFM-21 | R1.1:** As a **nurse**, I want to see when the provider completes a visit so that I can coordinate the next rooming step.

## E05: Lab & Diagnostic Coordination

- **PFM-22 | R2:** As a **provider**, I want to place a lab workflow request through an approved process so that I can communicate required tests clearly.
- **PFM-23 | R2:** As a **lab technician**, I want to see authorized pending orders so that I can manage my work queue.
- **PFM-24 | R2:** As a **lab technician**, I want to update the status of an order so that I can keep authorized staff informed.
- **PFM-25 | R2:** As a **provider**, I want to see when an authorized result becomes available so that I can plan the next care step.
- **PFM-26 | R2:** As a **clinic manager**, I want to review lab workflow turnaround so that I can identify operational bottlenecks.

## E06: Billing & Checkout

- **PFM-27 | R2:** As a **patient**, I want to review a clear checkout summary so that I can understand the administrative next steps.
- **PFM-28 | R2:** As a **billing specialist**, I want to review a charge before finalizing it so that I can resolve discrepancies.
- **PFM-29 | R2:** As a **patient**, I want to see available approved payment options so that I can choose how to complete checkout.
- **PFM-30 | R2:** As a **patient**, I want to schedule a recommended follow-up visit so that I can continue my care plan.
- **PFM-31 | R2:** As a **front-desk staff**, I want to confirm a follow-up appointment so that I can help the patient leave with a clear next step.

## E07: Patient Communication & Notifications

- **PFM-32 | R1.1:** As a **patient**, I want to receive an appropriate update when my visit stage changes so that I can know what happens next.
- **PFM-33 | R1.1:** As a **patient**, I want to choose my communication preferences so that I can control how I receive updates.
- **PFM-34 | R1.1:** As a **front-desk staff**, I want to send an approved non-sensitive visit instruction so that I can reduce confusion about the next step.
- **PFM-35 | R2:** As a **patient**, I want to receive a follow-up confirmation so that I can remember my appointment details.

## E08: Operational Analytics & Reporting

- **PFM-36 | R3:** As a **clinic manager**, I want to see median wait times by visit stage so that I can identify bottlenecks.
- **PFM-37 | R3:** As a **clinic manager**, I want to filter operational metrics by date and visit type so that I can compare patterns fairly.
- **PFM-38 | R3:** As a **clinic manager**, I want to review patient throughput trends so that I can support staffing decisions.
- **PFM-39 | R3:** As a **clinic manager**, I want to export a privacy-appropriate summary so that I can share operational findings.
- **PFM-40 | R3:** As a **clinic manager**, I want to evaluate the accuracy of proposed wait-time estimates so that I can decide whether predictions are ready for use.

## E09: Admin & Configuration

- **PFM-08 | R1:** As a **clinic manager**, I want to limit staff access by role so that I can protect sensitive visit information.
- **PFM-41 | R1:** As a **administrator**, I want to review access and status-change audit events so that I can investigate workflow issues.
- **PFM-42 | R3:** As a **clinic manager**, I want to configure clinic operating hours so that I can reflect actual service availability.
- **PFM-43 | R3:** As a **clinic manager**, I want to maintain provider schedule settings so that I can support planning.
- **PFM-44 | R3:** As a **administrator**, I want to configure approved intake forms so that I can meet different visit needs.
- **PFM-45 | R3:** As a **administrator**, I want to manage clinic-level settings so that I can support different operating workflows.

## Story Quality and Traceability

- **Independent and valuable:** Each story describes a user outcome; technical enablers may be managed separately where needed.
- **Negotiable:** Detailed interaction and implementation are refined with design, engineering, and clinic stakeholders.
- **Estimable and small:** Split work that cannot reasonably be delivered within one Sprint.
- **Testable:** Attach clear acceptance criteria, including errors, access boundaries, and relevant edge cases.
- **Safe:** Clinical priority decisions are not delegated to software without formal validation and authorization.

The [Acceptance Criteria](acceptance-criteria.md) document provides detailed checks for the MVP planning stories and representative future-release examples. The [Sprint Plan](sprint-plan.md) assigns **PFM-01 to PFM-12** to the first three illustrative Sprints; Sprint 4 focuses on quality and pilot readiness. Additional MVP items (PFM-19 and PFM-41) are cross-cutting requirements to refine and schedule before any pilot.

## Related Documents

- [Product Backlog](backlog.md)
- [Acceptance Criteria](acceptance-criteria.md)
- [Sprint Plan](sprint-plan.md)
- [Wireframes](wireframes.md)
