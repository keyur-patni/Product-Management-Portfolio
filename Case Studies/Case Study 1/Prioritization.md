# Feature Prioritization | Patient Flow Management System

> **Portfolio case study:** This document shows proposed prioritization decisions for a healthcare clinic product. Rankings and assumptions are illustrative, not the results of real user research or production delivery.

## Prioritization Goal

The first release should solve one meaningful problem well: help patients check in and help authorized clinic staff reliably coordinate the handoff from front desk to triage to provider. We will prioritize **safe, usable workflow foundations** over advanced features that depend on reliable patient-status data.

Prioritization considers four questions:

1. **User and operational value:** Does this remove a meaningful source of delay, confusion, or repeated work?
2. **Safety and privacy:** Is the capability required for responsible clinic operation or protection of patient information?
3. **Dependencies and feasibility:** Can the team deliver and validate it with the data, systems, and capacity available?
4. **Learning value:** Will a limited release help us validate a critical assumption before expanding scope?

A high-value feature is not automatically an MVP feature if clinical approvals, security, integration dependencies, or feasibility are unresolved.

## 1. MoSCoW: Proposed MVP Scope

The following categories apply specifically to **Release R1**, the limited MVP pilot candidate. They do not describe permanent priorities for the entire product.

| Category             | Features                                                                                             | Rationale                                                                                       |
| -------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Must Have**        | Digital check-in and appointment matching; clear confirmation and staff-assisted fallback            | Establishes the first usable step without excluding patients who need help                      |
| **Must Have**        | Basic visit status and timestamps; triage-ready worklist; triage status updates; provider-ready view | Enables a shared end-to-end staff handoff                                                       |
| **Must Have**        | Essential role-based access; error handling; audit events; manual clinical escalation                | Required safeguards and operability for a healthcare workflow pilot                             |
| **Must Have**        | Workflow UAT, critical regression checks, accessibility and security/privacy review                  | Release gates, not optional enhancements                                                        |
| **Should Have**      | Extra front-desk filtering, improved status explanations, workflow usability refinements             | Valuable after core flow is working; add only if capacity permits                               |
| **Could Have**       | Optional visual dashboard customization or additional convenience filters                            | Low priority for proving initial patient-flow value                                             |
| **Won't Have in R1** | Predictive wait times, automated patient delay notifications, advanced reporting                     | Depend on reliable data, communications controls, or more time for validation                   |
| **Won't Have in R1** | Lab order integration, billing/payment processing, follow-up scheduling, full EHR integration        | Expand the journey substantially and add integration or governance complexity                   |
| **Out of scope**     | Autonomous clinical urgency scoring or triage decisions                                              | Clinical prioritization must remain within approved protocols and trained professional judgment |

**Boundary:** A _Must Have_ is required for releasing a particular safe MVP, not a promise that every item can be completed in four Sprints. If capacity is insufficient, reduce the pilot scope, extend development, or withhold release rather than dropping essential safeguards.

## 2. Value, Effort, and Dependencies

This is a directional evaluation, not a quantitative ranking. Actual effort should be estimated collaboratively by Developers after refinement.

| Capability                              | Expected value           | Relative effort / uncertainty                       | Decision                          |
| --------------------------------------- | ------------------------ | --------------------------------------------------- | --------------------------------- |
| Digital check-in                        | High                     | Medium; needs appointment data and identity rules   | **MVP**                           |
| Simple visit status and timestamps      | High                     | Medium; needs agreed state model                    | **MVP**                           |
| Nurse triage and provider-ready queues  | High                     | Medium to high; workflow validation required        | **MVP, sliced incrementally**     |
| Basic role permissions and audit events | Essential safeguard      | Medium; review needed                               | **MVP prerequisite**              |
| Digital intake and room alerts          | Medium to high           | Medium; depends on stable status model              | **R1.1**                          |
| Wait-time notifications                 | Medium                   | Medium to high; data accuracy and consent questions | **R1.1 or later, validate first** |
| Lab, checkout and follow-up workflows   | High for broader journey | High; integrations and approvals                    | **R2**                            |
| Analytics and predictive wait times     | Potentially high         | High; reliable event history and validation needed  | **R3**                            |

## 3. How We Would Use RICE

RICE can help compare **optional features** after the essential MVP safeguards are established. It should not overrule privacy, patient safety, mandatory controls, or integration dependencies.

**RICE Score = (Reach x Impact x Confidence) / Effort**

- **Reach:** Number of affected users or visits in a defined period, using the same unit for every comparison.
- **Impact:** Relative benefit per affected user, with a consistent scoring scale.
- **Confidence:** Evidence quality underlying the reach and impact assumptions.
- **Effort:** Estimated person-time for the whole delivery effort, using a consistent unit.

For this case study, we **do not assign numerical RICE scores** because no actual clinic volume, discovery evidence, or team estimates are available. Inventing precise scores would suggest a level of validation we have not performed.

**Example of a future comparison:** After MVP validation, compare _digital intake forms_ and _room availability alerts_ using pilot observations, staff interviews, expected reach, and engineering estimates. Document the assumptions before using the results to set order.

## 4. How Kano and WSJF Fit

- **Kano:** Can surface whether patients and staff view a capability as a basic expectation, a performance improvement, or a potential delighter. We would need real research before assigning definitive categories. Reliable check-in and privacy protections should not depend solely on perceived delight.
- **WSJF:** Can support sequencing at program level when business value, time criticality, risk reduction/opportunity enablement, and job size have comparable estimates. It is not a substitute for clinical or security release gates.

The separate `prioritization/` framework files in this portfolio explain these techniques; this document records **the applied prioritization decision for this case study**.

## 5. Prioritization Decisions and Trade-offs

| Decision                                                      | Why we made it                                                                               | What we would revisit later                                                   |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Secure check-in and visible handoffs before predicting delays | A reliable status foundation is needed before wait-time calculations can be trusted          | Wait prediction after timestamp quality, enough event history, and validation |
| Essential access controls in MVP, not Phase 4                 | Patient information must be protected from the beginning                                     | Advanced clinic-specific permission configuration later                       |
| Assisted check-in included                                    | Digital-only workflows can exclude patients with accessibility, language, or device barriers | Further assisted-service optimizations using feedback                         |
| Lab and billing workflows deferred                            | Integration, clinical review, and payment complexity would threaten MVP focus                | R2 after workflows and integration feasibility are established                |
| Pilot limited to a controlled setting                         | Makes real usability and operations risks easier to observe and address                      | Expansion to more clinics after explicit go/no-go review                      |

## 6. Sprint and Release Alignment

| Delivery stage | Prioritized work                                                                               | Primary reason                                     |
| -------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Sprint 1**   | Appointment matching, digital check-in, confirmation, assisted fallback, front-desk visibility | Establish a complete first step                    |
| **Sprint 2**   | Status model, timestamps, triage visibility, minimum role access                               | Create trustworthy shared status                   |
| **Sprint 3**   | Nursing status updates and provider handoff                                                    | Complete core clinical workflow coordination       |
| **Sprint 4**   | Regression, accessibility, permissions/audit validation, clinic UAT and operational readiness  | Decide whether limited R1 pilot conditions are met |
| **R1.1**       | Intake, rooming improvements, consent-aware patient updates                                    | Reduce administrative friction                     |
| **R2**         | Labs workflow, checkout summary, follow-up scheduling                                          | Expand the full visit journey                      |
| **R3**         | Operational reporting, configurable workflows, possible validated prediction                   | Optimize using trustworthy data                    |

The four-Sprint timeline is **illustrative**, not a guaranteed production launch. The Scrum Team selects work based on capacity and the Sprint Goal. A pilot requires separate operational and clinical release authorization.

## 7. How Priorities Would Change

At each Sprint Review, we would look for:

- Patients or staff unable to complete the workflow, including accessibility problems.
- Incorrect, stale, duplicate, or unauthorized patient statuses.
- Staff workarounds or unexpected delays during handoffs.
- Evidence that a supposedly high-value feature is not needed, or an omitted capability blocks safe operation.
- New integration, security, or clinical dependencies.

The Product Owner would reorder the Product Backlog based on these findings and explain the trade-offs. The team would not treat the initial framework ranking as fixed.

## Related Case Study Documents

- [Backlog](backlog.md)
- [User Stories](user-stories.md)
- [Sprint Plan](sprint-plan.md)
- [Roadmap](roadmap.md)
- [KPIs](kpis.md)
- [Release Plan](../../Sprint%20Plan/Release%20Plan.md)

**Portfolio integrity:** These are decisions in a planning exercise, not proven business results. Any target improvements or pilot outcomes elsewhere in the case study must be described as hypothetical unless backed by observed evidence.
