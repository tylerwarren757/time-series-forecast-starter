# time-series-forecast-starter

Domain-agnostic monthly forecasting workflow — demonstrated on real, publicly verifiable data.

**[Live Demo →](https://tylerwarren757.github.io/time-series-forecast-starter/)**

---

## What This Is

A stripped-down forecasting starter kit that demonstrates the complete monthly revision cycle:

1. Generate a forward forecast (ETS or Prophet)
2. Log actuals as they arrive each month
3. Track rolling accuracy (MAPE, RMSE, bias)
4. Compare performance against a baseline plan

The demo uses **US EIA monthly electricity consumption data** — publicly available, reproducible by anyone,
and statistically representative of the challenges SaaS companies face forecasting MRR. Swap the data source, keep the workflow.

---

## Why Public Data

Synthetic data is easy to tune to look good. Real data isn't. Using EIA data means any technical evaluator
can reproduce every result independently — no trust required.

---

## Status

In progress. See [saas-forecast-kit](https://github.com/tylerwarren757/saas-forecast-kit) for the full
MRR-specific system.
