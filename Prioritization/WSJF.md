# WSJF (Weighted Shortest Job First)

WSJF is a prioritization method used in SAFe (Scaled Agile Framework) to maximize economic benefit by delivering the highest value in the shortest time. It helps teams decide what to build first based on cost of delay and job duration.

⭐ 1. WSJF Formula

WSJF Score = Cost of Delay ÷ Job Size

To avoid formatting issues, here is the GitHub‑safe version:

WSJF Score = Cost of Delay / Job Size

⭐ 2. WSJF Components

WSJF uses four inputs:

Business Value — How much the feature contributes to business goals.
Time Criticality — How urgent the feature is.
Risk Reduction / Opportunity Enablement — How much the feature reduces risk or enables future work.
Job Size — How big or complex the work is (effort).
⭐ 3. WSJF Formula (Expanded)
WSJF Score = (Business Value + Time Criticality + Risk Reduction) / Job Size

Higher scores → higher priority.

⭐ 4. WSJF Scoring Scale (Recommended)

Use a simple 1–10 scale for each component:

1–3 → Low
4–7 → Medium
8–10 → High

Job Size also uses 1–10, where:

1 = very small
10 = very large

⭐ 5. WSJF Template (Reusable)

Feature Name:
Business Value:
Time Criticality:
Risk Reduction / Opportunity Enablement:
Job Size:
WSJF Score:
Notes / Assumptions:

You can reuse this template for any feature.

⭐ 6. WSJF Examples (Clinic Use Case)

Here is a GitHub‑safe table you can paste directly:

| Feature                 | Business Value | Time Criticality | Risk Reduction | Job Size | WSJF Score | Notes                                      |
| ----------------------- | -------------- | ---------------- | -------------- | -------- | ---------- | ------------------------------------------ |
| Digital Check-In        | 10             | 9                | 6              | 3        | 8.33       | Critical workflow; reduces front-desk load |
| Status Timeline         | 8              | 7                | 5              | 2        | 10.00      | High value; small job size                 |
| Triage Priority Scoring | 9              | 8                | 7              | 5        | 4.80       | Safety-critical; medium complexity         |
| Wait Time Accuracy      | 6              | 6                | 4              | 3        | 5.33       | Improves transparency                      |
| Auto-Scheduling         | 5              | 4                | 3              | 4        | 3.00       | Delighter; not urgent                      |
| Custom Dashboard Themes | 2              | 1                | 1              | 2        | 2.00       | Cosmetic; low value                        |

⭐ 7. How PMs Use WSJF in Real Work

WSJF helps PMs:

Prioritize features based on economic value
Avoid building low‑value, high‑effort items
Make trade‑offs during sprint planning
Align teams on what delivers the most impact fastest
Support SAFe PI Planning

It’s especially useful when:

You have many competing features
You need to justify prioritization to leadership
You’re working with engineering teams using SAFe
You want to balance value vs. effort objectively

⭐ 8. WSJF Best Practices

Keep scoring consistent across teams
Use relative scoring (compare features to each other)
Revisit WSJF after new discovery or research
Don’t inflate scores to “force” priority
Use Job Size realistically — it drives the denominator

⭐ 9. WSJF Anti‑Patterns

Avoid these mistakes:

Giving every feature high Business Value
Ignoring Job Size (this breaks the formula)
Using WSJF without stakeholder alignment
Treating WSJF as the only prioritization method
Scoring features without data or rationale
