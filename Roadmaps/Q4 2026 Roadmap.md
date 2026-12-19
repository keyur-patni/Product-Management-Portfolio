# Q4 2026 Roadmap | Patient Flow Management System

> **Portfolio scenario:** This is the proposed next quarter after a successful Q3 pilot. These are planned capabilities, not documented real-world deliveries or results.

## Objective

Expand from core patient-status visibility to smoother end-to-end visits, then use reliable operational data to identify delays and guide improvements.

## Outcomes we want

- Fewer incomplete intake forms and avoidable staff handoffs.
- Clearer coordination between nurses, providers, and lab personnel.
- Easier checkout and follow-up scheduling.
- Clinic managers can inspect patient-flow performance without exposing unnecessary patient information.

## Delivery roadmap

| Period   | Theme                      | Proposed deliverables                                                                                                                                   | Evidence of readiness                                                                                          |
| -------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| October  | Improve intake and rooming | Pre-visit forms; incomplete-form alerts; room availability workflow; provider status updates                                                            | Completion rate and usability feedback; validated handoff scenarios; access-control tests                      |
| November | Extend visit completion    | Basic lab order/status workflow using test data; checkout summary; follow-up scheduling; patient communications with consent preferences                | End-to-end UAT across provider, lab, front desk, and patient journey; safe notification previews               |
| December | Measure and optimize       | Wait-time and throughput dashboard; peak-hour patterns; configuration for clinic hours and provider schedules; controlled multi-clinic rollout proposal | Reviewed metric definitions, data-quality checks, permission checks, pilot retrospective and go/no-go decision |

## Measures to review

| Metric               | Definition                                                         | Proposed evaluation method                                 |
| -------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------- |
| Check-in to triage   | Median minutes from successful check-in to triage start            | Compare against Q3 pilot baseline by clinic and visit type |
| Total visit duration | Median minutes from check-in to checkout                           | Review trends and outliers, not only averages              |
| Intake completion    | Share of visits with required intake fields complete before triage | Compare by assisted vs digital entry                       |
| Follow-up scheduling | Share of visits needing follow-up with an appointment booked       | Track completion without forcing a booking                 |
| Staff adoption       | Share of eligible visits managed through the workflow              | Pair usage with staff interviews and support tickets       |

No numerical improvement is claimed here. Targets should be set after a real baseline and stakeholder review.

## Scope guardrails

**In scope for Q4:** workflow expansion, simple reporting, configuration, and measured rollout.

**Deferred:** autonomous medical triage, algorithmic clinical prioritization, unrestricted patient result messaging, mature AI wait-time prediction, and production EHR or billing integrations without formal technical and compliance review.

## Key dependencies and risks

- **Clinical review:** Lab/test status should not be confused with clinical interpretation or authorization to release results.
- **Data quality:** Timestamp accuracy and workflow completeness determine whether reports can be trusted.
- **Notifications:** Verify consent, appropriate content, and privacy controls before enabling patient messaging.
- **Rollout:** Extend to additional clinics only after pilot evidence and operational support are sufficient.

## Decision checkpoint at quarter end

Document what was validated, what remains unproven, and what should move into the next planning cycle. Re-prioritize with clinical safety, user feedback, effort, and measurable business value in view.

## Links to case study

See `case-studies/case-study-1/roadmap.md`, `delivery.md`, and `kpis.md`. Adapt the links if your directory naming differs.
