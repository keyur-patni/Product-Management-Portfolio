# Problem Statement | Patient Flow Management System

> **Problem hypothesis** The workflow challenges described below are plausible design assumptions, not findings from completed clinic research. They would need validation with patients and staff.

A clinic visit passes through several teams, but the information connecting those steps is not always easy to see. A patient may have checked in while the nurse is still waiting for an update. A provider may be available without knowing which patient is ready. Front-desk staff may have to interrupt colleagues just to answer a question about visit progress.

For patients, this can mean uncertainty, repeated questions, and waiting without a clear explanation. For clinic staff, it can mean manual status checks, avoidable interruptions, and handoffs that depend on memory or informal communication. Managers may struggle to understand where delays occur if timestamps and workflow data are inconsistent.

**The core problem to investigate:** How might a clinic make patient status and staff handoffs visible and reliable without adding work for busy teams or exposing sensitive patient information?

## Who Is Affected

- **Patients:** Need clear, accessible check-in and understandable next-step information.
- **Front-desk staff:** Need to confirm arrivals and hand off visits accurately.
- **Nurses and medical assistants:** Need to identify patients ready for triage and communicate progress.
- **Providers:** Need a trustworthy view of patients ready for consultation.
- **Clinic managers:** Need dependable operational information to spot recurring bottlenecks.

## Why Start With the MVP

Trying to redesign the entire visit at once would introduce unnecessary integration, workflow, and delivery risk. The proposed first release therefore addresses the narrowest useful journey: **check-in → status visibility → triage → provider handoff**. It also includes role-based access, error recovery, assisted check-in, and approved clinical escalation procedures.

Lab coordination, billing, follow-up scheduling, predictive wait times, and advanced reporting remain part of the broader product vision, but not the initial MVP.

## Questions to Validate Before Development

1. Where do handoffs break down most often today?
2. Which status changes are useful to patients, and which should remain staff-only?
3. What appointment and patient data are available through approved systems?
4. What manual or accessible fallback must always be available?
5. How would the clinic measure a successful handoff without compromising patient privacy or clinical judgment?

These questions guide discovery and help prevent the team from treating assumptions as proven needs.
