# Rossmann Promotion Response Model

## Problem
Rossmann allocates promotion slots uniformly across all 1,000+ stores regardless of store type. No one had tested whether different store types actually respond to promotions differently — meaning the current strategy could be generating suboptimal lift at the same cost.

## Objective
- Estimate promotion lift coefficients per store type using regression
- Identify which segments are over- or under-allocated relative to their responsiveness
- Build a store-level scorecard to prioritise slot allocation
- Simulate what reallocating slots toward high-responders would yield

## Approach
- Semi-log OLS regression (log-sales as outcome) so coefficients read directly as % lift — interpretability over predictive power was the deliberate choice here
- Ran one baseline model on the full dataset, then separate models per store type to isolate segment-level Promo and Promo2 effects
- HC3 robust standard errors throughout to handle heteroskedasticity
- Features include competition distance (log-transformed), competition tenure, school/state holidays, and store type/assortment dummies
- 20% random sample used for model fitting — dataset is large enough that estimates are stable at this fraction

## Key Results
- Promo lift varies meaningfully across store types — the gap between the highest and lowest responding segments is large enough to make uniform allocation clearly suboptimal
- Promo2 shows negative coefficients across all store types, likely a selection effect: stores enrolled in Promo2 had structurally lower baseline sales, not a causal harm from the promotion itself
- Competition tenure (CompetitionOpen_Months) has a measurable negative effect on sales — newer competitors hurt more than established ones

## Business Recommendation
Regional managers should shift from uniform slot distribution to a responsiveness-weighted allocation using the store-level scorecard. High-responding store types should receive a larger share of Promo slots; Promo2 enrollment decisions need a cleaner causal study before drawing conclusions from the negative coefficient.

## Simulation
- Compared total lift under three allocation strategies: uniform (current), proportional to store count, and weighted by segment-level lift coefficient
- Performance evaluated as aggregate % sales lift across all stores under each scenario
- Weighted allocation consistently outperforms uniform without requiring additional promotion spend

**Dataset:** [Rossmann Store Sales — Kaggle](https://www.kaggle.com/c/rossmann-store-sales)
