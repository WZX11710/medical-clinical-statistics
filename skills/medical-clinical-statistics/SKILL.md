---
name: medical-clinical-statistics
description: Use when analyzing medical or clinical research data, planning statistical analyses, selecting tests or models, interpreting results, or preparing publication-ready statistical tables and reports for observational studies, clinical trials, diagnostic studies, survival data, repeated measures, and subgroup analyses.
---

# Medical Clinical Statistics

## Core workflow

1. Clarify the research question, study design, population, exposure or intervention, outcomes, time points, and analysis population.
2. Inspect the data dictionary, coding, units, missingness, duplicates, impossible values, distributions, and sample sizes before modeling.
3. Define primary and secondary outcomes, hypotheses, effect measures, covariates, subgroup analyses, and multiplicity handling before inspecting inferential results.
4. Match methods to the design and data rather than choosing tests from variable type alone.
5. Report effect sizes and confidence intervals alongside p-values. Distinguish statistical significance from clinical importance.
6. Record assumptions, diagnostics, sensitivity analyses, exclusions, software, package versions, and reproducible analysis steps.

## Method selection

- Describe continuous variables using mean and standard deviation when distributional summaries support it; otherwise use median and interquartile range. Report categorical variables as counts and percentages with denominators.
- Use paired methods for repeated or matched observations and independent methods for unrelated groups.
- Use linear, generalized linear, mixed-effects, generalized estimating equation, survival, competing-risk, or diagnostic-accuracy methods according to outcome structure and study design.
- For observational causal questions, justify confounder adjustment from subject-matter knowledge. Do not select covariates solely by univariable p-values.
- For time-to-event outcomes, define time origin, event, censoring, follow-up window, proportional-hazards checks, and competing events.
- For diagnostic studies, report sensitivity, specificity, predictive values, likelihood ratios, ROC/AUC where appropriate, and confidence intervals. Account for prevalence and reference-standard limitations.
- Control family-wise error or false discovery rate when many related hypotheses are tested, and label exploratory analyses clearly.

## Quality and safety

- Never invent observations, variable meanings, sample sizes, test results, or citations.
- Do not silently drop missing data or outliers. Quantify them and justify handling.
- Check model assumptions and influential observations; use robust or alternative analyses when assumptions materially fail.
- Avoid causal language unless the design and identification assumptions support it.
- Flag sparse cells, separation, overfitting, low event counts, unstable subgroup estimates, data leakage, and post hoc analyses.
- Treat statistical guidance as research support, not individualized medical advice.

## Deliverables

Provide, as appropriate:

- a concise analysis plan with outcomes, predictors, covariates, estimands, and methods;
- a data-quality and missing-data summary;
- reproducible code in the user's chosen statistical environment;
- publication-ready tables and figures with clear denominators and units;
- assumption checks, diagnostics, sensitivity analyses, and multiplicity adjustments;
- plain-language interpretation emphasizing effect magnitude, uncertainty, clinical relevance, and limitations.
