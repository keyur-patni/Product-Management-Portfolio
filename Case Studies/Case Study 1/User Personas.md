# User Personas | Patient Flow Management System

> **Provisional personas:** These are role-based profiles created for a conceptual case study. They are not derived from completed interviews or demographic research. Their needs and pain points should be validated with representative clinic users.

## 1. Patient

**Context:** Arrives for a scheduled visit and wants to understand the next step without repeatedly asking staff.

**Needs**

- Accessible check-in with clear confirmation.
- Understandable visit-stage information.
- A way to get staff help if digital check-in fails.

**Potential frustrations**

- Unclear waiting expectations.
- Re-entering information or correcting a failed check-in.
- Confusing status messages.

**MVP relevance:** Digital check-in, assisted fallback, and patient status timeline.

## 2. Front-Desk Staff

**Context:** Manages arrivals, appointment questions, and handoffs while helping patients in person.

**Needs**

- A reliable list of checked-in patients.
- Clear indication when a check-in is unmatched or incomplete.
- A safe way to help patients who cannot use self-service.

**Potential frustrations**

- Repeated calls to confirm patient location or status.
- Duplicate or incorrect arrival records.
- Interruptions during busy check-in periods.

**MVP relevance:** Appointment matching, arrival visibility, and assisted check-in.

## 3. Nurse / Medical Assistant

**Context:** Coordinates triage and prepares patients for provider consultation.

**Needs**

- A current triage-ready worklist.
- Clear, authorized status updates and timestamps.
- A reliable manual escalation process for urgent concerns.

**Potential frustrations**

- Stale or incorrect visit statuses.
- Unclear handoff ownership.
- Rooming delays or repeated status checks.

**MVP relevance:** Triage queue, triage status changes, and safe handoffs. Room availability alerts are a later enhancement.

## 4. Provider

**Context:** Needs to know which assigned patients are ready while maintaining clinical focus.

**Needs**

- A provider-ready list limited to authorized patients.
- Reliable status updates after triage.
- A way to correct or escalate workflow errors.

**Potential frustrations**

- Incomplete handoff information.
- Patients appearing ready when they are not.
- Time spent seeking updates across roles.

**MVP relevance:** Provider-ready dashboard and visit-status coordination. Expanded clinical summaries are planned later.

## 5. Clinic Manager / Administrator

**Context:** Oversees clinic operations, staffing, access policies, and process improvement.

**Needs**

- Confidence that patient data is appropriately restricted.
- Visibility into recurring workflow failures and staff feedback.
- Reliable event data before using reports to make decisions.

**Potential frustrations**

- Inconsistent operational data.
- Difficulty identifying the cause of handoff problems.
- Changes that add staff burden rather than reduce it.

**MVP relevance:** Minimum role permissions, auditability, pilot oversight, and readiness decisions. Advanced analytics and configuration come later.

## Additional Stakeholders for Future Releases

- **Lab technicians:** Need authorized order queues and status updates (R2).
- **Billing specialists:** Need accurate checkout and charge information (R2).
- **Privacy, security, and clinical reviewers:** Help validate safeguards and release readiness across all phases.

## How These Personas Inform Prioritization

The MVP is built around the first reliable handoff journey for patients, front-desk staff, nurses, and providers. Manager and reviewer needs establish safeguards and validation criteria. Future-release personas help guide the broader backlog without expanding the first release unnecessarily.

See [User Stories](user-stories.md) and [Wireframes](wireframes.md) for proposed role-specific workflows.
