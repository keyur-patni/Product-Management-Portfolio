# Product Backlog | Patient Flow Management System

> **Portfolio case study:** KP Clinic is fictional. These are proposed requirements for discussion, not features implemented or validated in a live clinic. R1 is the limited MVP pilot candidate; R1.1, R2 and R3 are future release concepts.

## Product Goal and MVP Boundary

Create a dependable patient-flow experience from **check-in → triage → provider handoff**. The proposed R1 MVP includes appointment matching, assisted fallback, basic visit status, authorized triage/provider queues, minimum access controls, auditability, and release-quality validation. It does **not** include production lab/billing integrations, predictive wait times, or autonomous clinical triage.

This backlog is ordered at the **release/epic level** for portfolio illustration. Within each release, the Product Owner would continuously reorder individual stories using evidence, dependencies, risks, and team feedback. The IDs are illustrative traceability keys, not actual Jira issue identifiers.

## Epic and Release Summary

| Epic                                       | Outcome                                          | Candidate Release | Story IDs                                      |
| ------------------------------------------ | ------------------------------------------------ | ----------------- | ---------------------------------------------- |
| E01: Digital Check-In & Intake             | Digital Check-In and Intake workflow             | R1 / R1.1         | PFM-01, PFM-02, PFM-03, PFM-04, PFM-13, PFM-14 |
| E02: Real-Time Patient Status Tracking     | Real-Time Patient Status Tracking workflow       | R1                | PFM-05, PFM-07, PFM-15, PFM-16                 |
| E03: Smart Triage & Rooming                | Smart Triage and Rooming workflow                | R1 / R1.1         | PFM-06, PFM-09, PFM-17, PFM-18, PFM-19         |
| E04: Provider Workflow Optimization        | Provider Workflow Optimization workflow          | R1 / R1.1         | PFM-10, PFM-11, PFM-12, PFM-20, PFM-21         |
| E05: Lab & Diagnostic Coordination         | Lab and Diagnostic Coordination workflow         | R2                | PFM-22, PFM-23, PFM-24, PFM-25, PFM-26         |
| E06: Billing & Checkout                    | Billing and Checkout workflow                    | R2                | PFM-27, PFM-28, PFM-29, PFM-30, PFM-31         |
| E07: Patient Communication & Notifications | Patient Communication and Notifications workflow | R1.1 / R2         | PFM-32, PFM-33, PFM-34, PFM-35                 |
| E08: Operational Analytics & Reporting     | Operational Analytics and Reporting workflow     | R3                | PFM-36, PFM-37, PFM-38, PFM-39, PFM-40         |
| E09: Admin & Configuration                 | Admin and Configuration workflow                 | R1 / R3           | PFM-08, PFM-41, PFM-42, PFM-43, PFM-44, PFM-45 |

## Epic Detail and Feature Scope

The lists below describe proposed capabilities. Not every feature in an epic must ship in its earliest release; the **release tag on each story** governs the planned scope.

### E01: Digital Check-In & Intake

**Users:** Patient, Front Desk  
**Release span:** R1 / R1.1

- **PFM-01 (R1):** Check in digitally.
- **PFM-02 (R1):** Match my check-in to the correct appointment.
- **PFM-03 (R1):** See completed check-ins.
- **PFM-04 (R1):** Assist patients who cannot check in digitally.
- **PFM-13 (R1.1):** Complete required intake forms before my visit.
- **PFM-14 (R1.1):** See which required intake forms are incomplete.

### E02: Real-Time Patient Status Tracking

**Users:** Patient, Nurse, Front Desk  
**Release span:** R1

- **PFM-05 (R1):** See my current visit stage.
- **PFM-07 (R1):** See timestamps for key visit stages.
- **PFM-15 (R1):** See a shared view of current patient statuses.
- **PFM-16 (R1):** See an error when a status update fails.

### E03: Smart Triage & Rooming

**Users:** Nurse, Front Desk  
**Release span:** R1 / R1.1

- **PFM-06 (R1):** See patients ready for triage.
- **PFM-09 (R1):** Update triage progress.
- **PFM-17 (R1.1):** See room availability.
- **PFM-18 (R1.1):** Flag an unscheduled arrival for staff assessment.
- **PFM-19 (R1):** See approved clinical escalation guidance.

### E04: Provider Workflow Optimization

**Users:** Provider, Nurse  
**Release span:** R1 / R1.1

- **PFM-10 (R1):** View assigned patients ready for consultation.
- **PFM-11 (R1):** Update visit status.
- **PFM-12 (R1):** Correct an incorrect visit status with an audit record.
- **PFM-20 (R1.1):** View the relevant intake and triage summary.
- **PFM-21 (R1.1):** See when the provider completes a visit.

### E05: Lab & Diagnostic Coordination

**Users:** Provider, Lab Staff  
**Release span:** R2

- **PFM-22 (R2):** Place a lab workflow request through an approved process.
- **PFM-23 (R2):** See authorized pending orders.
- **PFM-24 (R2):** Update the status of an order.
- **PFM-25 (R2):** See when an authorized result becomes available.
- **PFM-26 (R2):** Review lab workflow turnaround.

### E06: Billing & Checkout

**Users:** Patient, Billing Staff, Front Desk  
**Release span:** R2

- **PFM-27 (R2):** Review a clear checkout summary.
- **PFM-28 (R2):** Review a charge before finalizing it.
- **PFM-29 (R2):** See available approved payment options.
- **PFM-30 (R2):** Schedule a recommended follow-up visit.
- **PFM-31 (R2):** Confirm a follow-up appointment.

### E07: Patient Communication & Notifications

**Users:** Patient, Front Desk  
**Release span:** R1.1 / R2

- **PFM-32 (R1.1):** Receive an appropriate update when my visit stage changes.
- **PFM-33 (R1.1):** Choose my communication preferences.
- **PFM-34 (R1.1):** Send an approved non-sensitive visit instruction.
- **PFM-35 (R2):** Receive a follow-up confirmation.

### E08: Operational Analytics & Reporting

**Users:** Clinic Manager  
**Release span:** R3

- **PFM-36 (R3):** See median wait times by visit stage.
- **PFM-37 (R3):** Filter operational metrics by date and visit type.
- **PFM-38 (R3):** Review patient throughput trends.
- **PFM-39 (R3):** Export a privacy-appropriate summary.
- **PFM-40 (R3):** Evaluate the accuracy of proposed wait-time estimates.

### E09: Admin & Configuration

**Users:** Clinic Manager, Admin  
**Release span:** R1 / R3

- **PFM-08 (R1):** Limit staff access by role.
- **PFM-41 (R1):** Review access and status-change audit events.
- **PFM-42 (R3):** Configure clinic operating hours.
- **PFM-43 (R3):** Maintain provider schedule settings.
- **PFM-44 (R3):** Configure approved intake forms.
- **PFM-45 (R3):** Manage clinic-level settings.

## Ordering and Safeguards

- **R1 MVP:** Build the smallest usable check-in and staff-handoff journey. Essential access controls and clinical escalation are prerequisites, not optional late-stage features.
- **R1.1:** Address intake, rooming, and communication friction based on feedback.
- **R2:** Extend into approved lab status, checkout, and follow-up workflows.
- **R3:** Introduce analytics and clinic configuration only after event data is trustworthy.
- **No autonomous medical prioritization:** Any urgency assessment remains under approved clinical processes and trained staff.

## Backlog Refinement Rules

For each story, confirm its user value, acceptance criteria, data/access needs, dependencies, negative paths, and whether it can fit into a Sprint. Split oversized work, keep implementation choices open for Developers, and update release assignments when evidence changes.

## Related Documents

- [User Stories](user-stories.md)
- [Acceptance Criteria](acceptance-criteria.md)
- [Prioritization](prioritization.md)
- [Roadmap](roadmap.md)
- [Sprint Plan](sprint-plan.md)
