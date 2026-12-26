# KPIs & Success Measures | Patient Flow Management System

> **Measurement Plan:** The metrics below are proposed definitions, not achieved results. Illustrative targets and the evaluation approach are documented in [Expected Outcomes & Success Measurement](results.md).

## Measurement Principle

The MVP should be judged on whether it makes check-in and staff handoffs **usable, reliable, and safe**, not on the number of screens delivered. Establish a baseline before pilot use, agree on definitions with clinic stakeholders, and segment results to avoid hiding accessibility or workflow problems.

## Primary MVP Metrics (R1)

| KPI                              | Proposed Definition                                                                    | Why It Matters                                                   |
| -------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Digital check-in adoption        | Eligible visits using self-service check-in / all eligible visits                      | Indicates reach and willingness to use the flow                  |
| Digital check-in completion rate | Successful digital check-ins / all initiated digital check-ins                         | Reveals friction and failed attempts                             |
| Check-in processing time         | Median time from check-in start to confirmation                                        | Evaluates efficiency; report assisted check-ins separately       |
| Handoff accuracy                 | Valid recorded front-desk-to-triage and triage-to-provider handoffs / audited handoffs | Measures reliability of shared workflow status                   |
| Check-in-to-triage time          | Median minutes from accepted check-in to triage start                                  | Helps identify bottlenecks without assuming a causal improvement |
| Staff experience                 | Share of pilot staff reporting that the workflow supports their work                   | Captures burden and usability beyond system logs                 |
| Release-blocking defects         | Count of open critical defects affecting the core workflow or safeguards               | Informs pilot go/no-go decisions                                 |

## Quality and Safety Guardrails

- **Access-control failures:** Unauthorized patient information access must be investigated and addressed before release.
- **Status integrity:** Monitor missing, duplicate, invalid, or stale status changes.
- **Accessibility:** Track completion barriers and requests for assisted check-in; do not treat assisted use as failure.
- **Clinical escalation:** Confirm that urgent concerns follow approved staff processes rather than automated priority decisions.
- **Data quality:** Review missing timestamps and event inconsistencies before publishing operational conclusions.

## Future-Release Metrics

| Release | Capability            | Candidate Metric                                           |
| ------- | --------------------- | ---------------------------------------------------------- |
| R1.1    | Digital intake        | Required-form completion before triage                     |
| R1.1    | Rooming coordination  | Median rooming delay                                       |
| R1.1    | Patient communication | Successful delivery and comprehension of consented updates |
| R2      | Lab workflow          | Time between approved order/status milestones              |
| R2      | Checkout              | Median checkout duration                                   |
| R2      | Follow-up scheduling  | Completed bookings / visits with recommended follow-up     |
| R3      | Operational reporting | Event-data completeness and reporting accuracy             |
| R3      | Wait-time estimates   | Difference between estimated and actual waits              |

## How We Would Validate the Metrics

1. Agree on event definitions and eligible populations with clinic staff.
2. Measure pre-pilot performance using approved data.
3. Test event capture with synthetic records before any live use.
4. Compare pilot and baseline trends by visit type, busy periods, and self-service versus assisted workflows.
5. Pair quantitative data with user feedback and review adverse or unexpected outcomes.
6. Revisit product priorities based on findings, not assumptions.

**No actual improvement, cost savings, revenue uplift, or clinical outcome is claimed in this case study.**
