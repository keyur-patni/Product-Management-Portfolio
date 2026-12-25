# Wireframes | Patient Flow Management System

> **Design artifacts:** These seven low-fidelity Figma screens illustrate the proposed patient journey and supporting staff workflows for a fictional clinic. They are design explorations, not implemented or usability-validated screens. Screens span the MVP and future releases.

## Purpose and Design Approach

The wireframes make key workflows tangible before development. They focus on **what each user needs to see or do**, rather than final colors or branding. The set includes patient-facing mobile screens and simplified staff views. In a real clinic product, staff dashboards would also be evaluated on desktop or tablet, with role-appropriate information density and privacy controls.

The **R1 MVP** covers check-in, status visibility, triage readiness, and provider handoff. Lab results, checkout, and follow-up scheduling are **future-release concepts** and should not be represented as part of the eight-week MVP.

## Wireframe Gallery and Requirement Alignment

The links below assume your seven PNG exports are in the repository-root `wireframes/` folder and use the filenames shown. If your folder is named differently or sits under `artifacts/`, adjust the paths before committing.

### 1. Digital Check-In | MVP R1

**Primary user:** Patient  
**User need:** Check in against an eligible appointment without unnecessary front-desk waiting.  
**Key elements:** Welcome heading, identity/appointment fields, clear **Check In** action, confirmation, and help or staff-assisted fallback.  
**Validation questions:** Can a patient recover from an unmatched appointment? Is the form accessible? Can staff help without exposing unnecessary information?

![Digital Check-In wireframe](../../wireframes/check-in.png)

### 2. Patient Status Timeline | MVP R1

**Primary user:** Patient  
**User need:** Understand the current visit stage and what happens next.  
**Key elements:** Stage labels, current-stage indicator, completed steps, and appropriate status messaging.  
**Validation questions:** Are the labels understandable? Does the screen avoid sensitive clinical details? What happens when a status update fails?

![Patient Status Timeline wireframe](../../wireframes/status-timeline.png)

**MVP boundary:** Any estimated wait time shown in an early design is a placeholder. Predictive wait times are deferred until sufficient reliable data and validation exist.

### 3. Nurse Triage Dashboard | MVP R1

**Primary user:** Nurse / medical assistant  
**User need:** See which patients are ready for triage and update their workflow status.  
**Key elements:** Triage-ready list, wait duration, status, and clear action to begin or complete triage.  
**Validation questions:** Can staff identify the next handoff quickly? Are records restricted appropriately? Is there a manual escalation route for urgent concerns?

![Triage Dashboard wireframe](../../wireframes/triage-dashboard.png)

**Clinical boundary:** An urgency label in a concept is not an autonomous triage decision. Any prioritization rules require clinical review and approved procedures.

### 4. Provider Dashboard | MVP R1

**Primary user:** Provider  
**User need:** See assigned patients ready for consultation and update visit progress.  
**Key elements:** Assigned patient list, reason for visit where permitted, readiness status, and visit-state actions.  
**Validation questions:** Is the right patient assigned? Are updates visible to the correct roles? Can staff correct a mistaken status?

![Provider Dashboard wireframe](../../wireframes/provider-dashboard.png)

### 5. Lab Orders & Results | Future R2

**Primary users:** Provider and authorized lab staff  
**User need:** Track ordered tests and workflow progress without losing handoff visibility.  
**Key elements:** Test name, order/status label, update time, and authorized result-viewing action.  
**Validation questions:** Which results may be displayed, to whom, and when? What is the source of truth? How are missing or delayed results handled?

![Lab Orders and Results wireframe](../../wireframes/lab-orders-results.png)

**Clinical boundary:** A sample “Normal” result is placeholder content, not a medical finding. Result release and interpretation require appropriate clinical and privacy controls.

### 6. Checkout Summary | Future R2

**Primary user:** Patient  
**User need:** Understand the next administrative steps after consultation.  
**Key elements:** Visit summary, follow-up guidance, and a clear completion action.  
**Validation questions:** Is the information approved for patient display? Is billing or payment actually integrated? Can the patient request help?

![Checkout Summary wireframe](../../wireframes/checkout-summary.png)

**Scope boundary:** The concept does not imply that full billing, insurance adjudication, or payment processing is part of the MVP.

### 7. Follow-Up Scheduling | Future R2

**Primary user:** Patient  
**User need:** Select an available follow-up appointment when one is recommended.  
**Key elements:** Date selector, available time slots, selected state, confirmation action, and confirmation messaging.  
**Validation questions:** Are slots genuinely available? Is a follow-up clinically indicated? Can the user change or cancel a selection?

![Follow-Up Scheduling wireframe](../../wireframes/follow-up-scheduling.png)

## Screen-to-Release Summary

| Screen                  | Main Persona         | Release   | Related Epic                                              |
| ----------------------- | -------------------- | --------- | --------------------------------------------------------- |
| Digital Check-In        | Patient              | R1 MVP    | Epic 1: Digital Check-In & Intake                         |
| Patient Status Timeline | Patient              | R1 MVP    | Epic 2: Real-Time Patient Status Tracking                 |
| Triage Dashboard        | Nurse / MA           | R1 MVP    | Epic 3: Smart Triage & Rooming                            |
| Provider Dashboard      | Provider             | R1 MVP    | Epic 4: Provider Workflow Optimization                    |
| Lab Orders & Results    | Provider / lab staff | R2 future | Epic 5: Lab & Diagnostic Coordination                     |
| Checkout Summary        | Patient              | R2 future | Epic 6: Billing & Checkout                                |
| Follow-Up Scheduling    | Patient              | R2 future | Epic 6: Billing & Checkout; Epic 7: Patient Communication |

## Design Decisions and Next Validation Steps

- **Simple first:** Prioritize readable labels, clear actions, and visible progress over polished styling.
- **Accessible alternatives:** Test keyboard navigation, screen-reader labels, contrast, and assisted workflows in any later prototype.
- **Role-appropriate data:** Staff screens require permissions; patient screens should show only appropriate visit information.
- **Error states:** Add or test unmatched appointment, unavailable time slot, failed status update, and missing lab data in later iterations.
- **Real feedback before polish:** Validate workflows with representative users before investing in higher-fidelity design.

These images demonstrate initial wireframing and product workflow thinking. They are not evidence of implemented functionality, completed usability tests, or deployed clinic operations.

## Related Documents

- [User Personas](users-personas.md)
- [Product Backlog](backlog.md)
- [User Stories](user-stories.md)
- [Acceptance Criteria](acceptance-criteria.md)
- [Roadmap](roadmap.md)
- [Sprint Plan](sprint-plan.md)
