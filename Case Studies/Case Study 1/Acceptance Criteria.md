# Acceptance Criteria | Patient Flow Management System

> **Portfolio case study:** KP Clinic is fictional. These are proposed requirements for discussion, not features implemented or validated in a live clinic. R1 is the limited MVP pilot candidate; R1.1, R2 and R3 are future release concepts.

## Purpose and Conventions

These criteria show **how a team could verify proposed stories**, not proof that tests were run. Each item is linked to a unique story ID in [user-stories.md](user-stories.md). A story may need additional rules after discovery, usability testing, clinical review, and technical refinement.

- **Behavior:** Observable outcomes rather than prescribed implementation.
- **Negative paths:** Invalid inputs and failed updates must not corrupt patient status.
- **Access:** Views and changes are restricted to authorized roles.
- **Clinical safety:** Workflow status is not an autonomous medical triage decision.
- **Performance:** Specific refresh or latency thresholds would be agreed after feasibility assessment, not invented here.

## R1 MVP: Core Acceptance Criteria

### PFM-01 — Check in digitally

**Story:** As a patient, I want to check in digitally so that I can avoid waiting in a front-desk line.

**Acceptance criteria**

- Given an eligible appointment and correct verification details, when the patient submits check-in, then a confirmation and checked-in status appear.
- An unsuccessful submission does not change any visit record.

### PFM-02 — Match my check-in to the correct appointment

**Story:** As a patient, I want to match my check-in to the correct appointment so that I can keep my visit status accurate.

**Acceptance criteria**

- A check-in is associated with exactly one eligible appointment after verification.
- Unmatched or ambiguous appointments show a safe assistance path without revealing other patients.

### PFM-03 — See completed check-ins

**Story:** As a front-desk staff, I want to see completed check-ins so that I can prepare the next step.

**Acceptance criteria**

- Authorized front-desk staff can see a successful check-in and its timestamp.
- The view does not show patients from unauthorized clinics or assignments.

### PFM-04 — Assist patients who cannot check in digitally

**Story:** As a front-desk staff, I want to assist patients who cannot check in digitally so that I can avoid making digital access a barrier to care.

**Acceptance criteria**

- Staff can complete an approved assisted check-in when digital check-in fails.
- The system records that the check-in was assisted without exposing unnecessary details.

### PFM-05 — See my current visit stage

**Story:** As a patient, I want to see my current visit stage so that I can know what happens next.

**Acceptance criteria**

- A patient can see the current visit stage and the next expected step.
- If stage information is unavailable, the screen gives a clear status message rather than a fabricated estimate.

### PFM-06 — See patients ready for triage

**Story:** As a nurse, I want to see patients ready for triage so that I can organize the next handoff.

**Acceptance criteria**

- Authorized nursing staff see only visits marked ready for triage.
- A visit removed from triage readiness no longer appears as ready after the update is processed.

### PFM-07 — See timestamps for key visit stages

**Story:** As a front-desk staff, I want to see timestamps for key visit stages so that I can identify delays or missing updates.

**Acceptance criteria**

- Each valid status change records an event time and actor or source.
- Missing or inconsistent timestamps are flagged for investigation rather than used silently.

### PFM-08 — Limit staff access by role

**Story:** As a clinic manager, I want to limit staff access by role so that I can protect sensitive visit information.

**Acceptance criteria**

- Staff can access only permitted functions and minimum necessary patient data.
- An unauthorized direct-link or API request is denied and recorded as appropriate.

### PFM-09 — Update triage progress

**Story:** As a nurse, I want to update triage progress so that I can keep the care team informed.

**Acceptance criteria**

- Authorized nursing staff can move triage through approved states.
- Invalid transitions are rejected with a clear message and no partial state change.

### PFM-10 — View assigned patients ready for consultation

**Story:** As a provider, I want to view assigned patients ready for consultation so that I can plan my next visit.

**Acceptance criteria**

- The provider-ready list shows only patients assigned to that provider and ready for consultation.
- A patient not ready or not assigned is excluded from the list.

### PFM-11 — Update visit status

**Story:** As a provider, I want to update visit status so that I can help staff coordinate the next step.

**Acceptance criteria**

- Authorized providers can mark a visit in progress or complete.
- Changes update the shared workflow and create a timestamped event.

### PFM-12 — Correct an incorrect visit status with an audit record

**Story:** As a authorized staff member, I want to correct an incorrect visit status with an audit record so that I can resolve mistakes safely.

**Acceptance criteria**

- Authorized staff can correct an erroneous status using an approved correction flow.
- The original event and correction are retained in an audit trail; unauthorized correction is blocked.

### PFM-19 — See approved clinical escalation guidance

**Story:** As a nurse, I want to see approved clinical escalation guidance so that I can know when to contact trained clinical staff.

**Acceptance criteria**

- The staff interface provides an approved escalation route for urgent concerns.
- The system does not independently classify medical urgency or override clinical protocols.

### PFM-41 — Review access and status-change audit events

**Story:** As a administrator, I want to review access and status-change audit events so that I can investigate workflow issues.

**Acceptance criteria**

- Authorized reviewers can inspect access and status-change audit events.
- Audit views are permission-restricted and events cannot be silently altered by ordinary users.

## Representative Future-Release Acceptance Criteria

The examples below are intentionally selective; the full backlog is not assumed ready for development.

### PFM-13 — Complete required intake forms before my visit (R1.1)

- Eligible patients can submit required intake fields and see completion confirmation.
- Missing required fields show accessible validation feedback.

### PFM-17 — See room availability (R1.1)

- Authorized staff see room availability according to approved workflow updates.
- Unavailable or stale room status is clearly identified rather than treated as free.

### PFM-23 — See authorized pending orders (R2)

- Authorized lab staff can see pending orders assigned to their workflow.
- Unauthorized users cannot view order details.

### PFM-27 — Review a clear checkout summary (R2)

- The patient can view an approved checkout summary with clear next steps.
- Unavailable billing information is labeled as unavailable, not invented.

### PFM-30 — Schedule a recommended follow-up visit (R2)

- Only available follow-up slots can be selected and confirmed.
- A slot taken before confirmation triggers a clear retry or alternate-selection message.

### PFM-36 — See median wait times by visit stage (R3)

- Authorized managers can view wait-time measures with documented definitions.
- Missing or invalid timestamp records are excluded or flagged consistently in reporting.

## Definition of Done vs. Acceptance Criteria

Acceptance criteria are **story-specific**. The Scrum Team's Definition of Done applies to the Increment more broadly, including agreed testing, integration, security, accessibility, and quality standards. Completing a Sprint does **not** automatically authorize a live pilot. See the [Delivery Plan](delivery.md) and [Release Plan](../../Sprint%20Plan/Release%20Plan.md) for separate release gates.

## Traceability and Review

- Each acceptance section references a story ID from [User Stories](user-stories.md).
- R1 criteria focus on check-in, status visibility, triage, provider handoff, and cross-cutting safety/access needs.
- R1.1, R2, and R3 examples are **future candidates**, not MVP commitments.
- During refinement, the team would add boundary values, accessibility expectations, test data, and specific service-level requirements where evidence supports them.

## Related Documents

- [Backlog](backlog.md)
- [User Stories](user-stories.md)
- [Sprint Plan](sprint-plan.md)
- [Wireframes](wireframes.md)
