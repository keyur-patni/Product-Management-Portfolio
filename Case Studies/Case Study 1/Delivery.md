# Delivery Plan | Patient Flow Management System

> **Portfolio case study:** KP Clinic is fictional. This document describes a proposed delivery approach, not work completed by a real Scrum Team or a product deployed in a clinic. Any pilot requires separate operational, privacy, security, and clinical approvals.

## 1. Delivery Overview

The first objective is modest but useful: help a patient check in and help clinic staff coordinate the visit from front desk to triage to provider. We would test this core workflow before expanding into lab coordination, checkout, follow-up scheduling, or predictive analytics.

Our initial delivery hypothesis is four two-week Sprints, followed by a **conditional** pilot decision. Sprint completion is not the same as release authorization. Actual scope and timing would depend on team capacity, technical constraints, and clinic feedback.

## 2. Agile Delivery Approach

The proposed team uses Scrum to build and inspect usable increments. We would:

- Set a clear Sprint Goal and select achievable backlog items at Sprint Planning.
- Hold a Daily Scrum for Developers to inspect progress and adapt their plan.
- Refine backlog items continuously as questions, dependencies, and user feedback emerge.
- Demonstrate the integrated increment at each Sprint Review and update priorities from feedback.
- Use the Sprint Retrospective to improve how the team works.

Backlog refinement is an ongoing activity, not a prescribed Scrum event. The Product Owner orders the Product Backlog, while the Developers determine how to deliver the selected work. The entire Scrum Team is accountable for creating a valuable, usable Increment.

## 3. Cross-Functional Collaboration

| Participant                                 | Contribution                                                                                       |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Product Owner**                           | Explains product outcomes, orders the backlog, clarifies requirements, and communicates trade-offs |
| **Developers**                              | Design, implement, integrate, test, and estimate work; maintain technical quality                  |
| **Scrum Master**                            | Helps the team apply Scrum effectively and address impediments                                     |
| **UX designer**                             | Tests workflows and designs accessible check-in, status, and staff experiences                     |
| **QA specialist**                           | Contributes functional, integration, regression, accessibility, and risk-based testing             |
| **Clinic representatives**                  | Validate front-desk, nursing, provider, and patient workflows; participate in reviews and UAT      |
| **Privacy/security and clinical reviewers** | Review patient-data controls, clinical escalation, and pilot readiness within their authority      |

QA and design may be specialisms within or supporting the team. Product decisions should be collaborative, and no single role should be described as unilaterally approving every increment.

## 4. MVP Delivery Strategy

| Sprint                   | Goal                                                          | Proposed increment                                                                 |
| ------------------------ | ------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **1: Digital check-in**  | Patients can check in and front-desk staff can verify arrival | Appointment matching, confirmation, staff visibility, assisted fallback            |
| **2: Shared status**     | Authorized users can see accurate patient progress            | Status timeline, timestamps, triage-ready worklist, essential access permissions   |
| **3: Clinical handoffs** | Nurses and providers can coordinate the next step             | Triage updates, provider-ready view, status correction and failure handling        |
| **4: Pilot readiness**   | Test the core workflow and prepare a go/no-go decision        | Regression, accessibility, audit and monitoring checks, clinic UAT, staff guidance |

This is a planning hypothesis, not a fixed delivery promise. Work would be split or deferred if team estimates or feedback show the scope is too large. Essential privacy and safety controls cannot be traded away to meet an arbitrary date.

See [Sprint Plan](sprint-plan.md) for candidate stories and acceptance examples.

## 5. Release and Pilot Approach

- **R0, discovery and prototype:** Validate the patient journey, workflow states, accessibility needs, and integration assumptions using synthetic data.
- **R1, limited MVP pilot candidate:** Make check-in, status, triage, and provider handoffs usable with minimum access controls and a manual fallback. Pilot only after release gates pass.
- **R1.1, workflow improvements:** Consider intake forms, room alerts, and consent-aware patient updates based on observed friction.
- **R2, visit completion:** Extend into approved lab workflow status, checkout summary, and follow-up scheduling.
- **R3, optimization:** Add operational reporting and evaluate wait-time estimates only when reliable data is available.

A multi-clinic rollout is not automatic. Pilot feedback, unresolved risks, and clinic readiness determine whether the team expands, improves, or pauses.

## 6. Communication Plan

| Activity                   | Proposed cadence                            | Purpose                                              |
| -------------------------- | ------------------------------------------- | ---------------------------------------------------- |
| Daily Scrum                | Each working day                            | Developers inspect progress toward the Sprint Goal   |
| Backlog refinement         | Ongoing, with focused discussions as needed | Clarify stories, risks, dependencies, and scope      |
| Sprint Planning            | Start of each two-week Sprint               | Agree Sprint Goal and Sprint Backlog                 |
| Sprint Review              | End of each Sprint                          | Inspect the increment with clinic stakeholders       |
| Sprint Retrospective       | End of each Sprint                          | Identify team and process improvements               |
| Stakeholder/technical sync | As needed                                   | Resolve cross-role questions and dependencies        |
| Release readiness review   | Before any pilot                            | Review UAT, privacy, clinical, and operational gates |

## 7. Risk Management

| Risk                                    | Potential impact                      | Proposed mitigation                                                              |
| --------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------------- |
| Unauthorized patient-data access        | Privacy exposure                      | Least-privilege access, permission testing, audit events, approved data handling |
| Incorrect or stale patient status       | Missed or delayed handoff             | State validation, timestamps, error alerts, correction path and manual fallback  |
| Appointment data or integration failure | Wrong or missing check-in information | Approved test feed first, identity matching checks, fallback process             |
| Accessibility or language barriers      | Patients unable to check in           | Accessible design, usability review, staff-assisted check-in                     |
| Clinic workflow differences             | Confusing handoffs                    | Early validation with front desk, nurses, and providers                          |
| Unclear clinical urgency handling       | Unsafe reliance on queue order        | Clinical escalation remains with trained staff under approved protocols          |
| Low staff adoption                      | Workarounds and limited benefit       | Short training, staff feedback, pilot support, iterative changes                 |
| Scope or capacity mismatch              | Quality or schedule pressure          | Split stories, review dependencies, defer non-MVP features                       |

## 8. Definition of Done

The Scrum Team would agree on a Definition of Done for the Increment. At minimum, applicable work should:

- Meet its acceptance criteria and agreed quality standards.
- Pass relevant functional, regression, and negative-path checks.
- Meet applicable privacy, access-control, and accessibility requirements.
- Be integrated and usable, with required documentation and monitoring updates.
- Have no unresolved critical issue that prevents the Increment from meeting its agreed quality standard.

A Sprint Review demonstrates and inspects an increment; it is not automatically a formal production sign-off.

## 9. Release Readiness and Go/No-Go

Before a live pilot, designated reviewers would evaluate:

- **Clinic UAT:** Representative check-in and staff-handoff scenarios pass.
- **Quality:** No unresolved release-blocking defects; relevant regression checks pass.
- **Privacy/security:** Data access, auditability, and handling requirements are reviewed.
- **Clinical workflow:** Escalation and manual fallback procedures are approved.
- **Operations:** Training, support ownership, monitoring, incident response, and rollback are ready.
- **Decision:** Authorized stakeholders document a go/no-go outcome and any remaining limitations.

If a critical gate fails, the pilot is postponed or scope is reduced without compromising safety.

## 10. Monitoring and Feedback

During an approved limited pilot, the team would monitor check-in failures, invalid status transitions, support tickets, staff workarounds, accessibility issues, and handoff completion. A baseline would be established before claiming any improvement.

The Product Owner would review observations and stakeholder feedback with the team to reorder the backlog. CI/CD, feature flags, and deployment architecture would be engineering decisions based on the actual environment, not assumptions in this portfolio.

## Related Documents

- [Sprint Plan](sprint-plan.md)
- [Roadmap](roadmap.md)
- [Prioritization](prioritization.md)
- [KPIs](kpis.md)
- [Expected Outcomes and Measurement](results.md)
- [Release Plan](../../Sprint%20Plan/Release%20Plan.md)

_All releases, approvals, and benefits described here are proposed. No real clinical pilot or measured improvement is claimed._
