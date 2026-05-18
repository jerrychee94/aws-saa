# AWS Budgets

## TLDR

AWS Budgets creates cost, usage, reservation, and Savings Plans alerts. Use it when you need notification before spending exceeds a threshold.

## Use When

- Alert when monthly cost exceeds a forecast or actual amount.
- Alert by service, account, tag, or cost category.
- Track RI or Savings Plans utilization/coverage.
- Trigger budget actions such as applying IAM/SCP changes in supported workflows.

## Do Not Use When

- You need interactive cost analysis: use [[CostExplorer]].
- You need raw billing data for Athena/BI: use [[CostAndUsageReport]].
- You need architecture recommendations: use [[TrustedAdvisor]] or [[ComputeOptimizer]].

## Exam Clues

- "Notify when spend is forecast to exceed $X" = Budgets.
- "Analyze cost trends over time" = Cost Explorer.
- "Most detailed billing report" = Cost and Usage Report.

