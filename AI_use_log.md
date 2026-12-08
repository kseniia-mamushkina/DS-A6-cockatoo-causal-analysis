# AI-use and verification log

**Assignment:** DS-A6 — Causal Claim and Sensitivity Analysis  
**Author:** Kseniia Mamushkina  
**Student ID:** 2026A8010351001  
**AI tool:** ChatGPT (OpenAI)

## Scope of AI assistance

ChatGPT provided assistance with Python code, statistical methods, and translation of the text into English. Specifically, AI helped:

- Search for bird-learning datasets and assess their suitability for the assignment.
- Summarize the experimental design.
- Develop the causal DAG.
- Draft code for data validation, outcome reconstruction and analysis.
- Assist with coding sex-standardized estimation, an exact randomization test, a randomization-based confidence set and leave-one-bird-out analysis.
- Prepare the PDF report.

## Advice accepted

- Standardize the group comparison to the sex composition of the full sample.
- Assess uncertainty and sensitivity to individual birds.
- Treat early cane and first-session seesaw results as exploratory comparisons.

## Advice revised or rejected

- The responsible-decision discussion was redirected from practical apparatus training toward the scientific question of whether diverse experience supports performance on new tasks.
- Strong causal conclusions were qualified by the identification assumptions, small sample and uncertainty interval.

## Student execution and verification

I executed the notebook in Google Colab and reviewed the outputs. Documented checks included:

- The source filename, SHA-256 checksum, worksheet and raw dimensions.
- Missingness, duplicate trial keys, variable ranges and consistency within birds.
- The distinction between recorded trials and empty rows after testing stopped.
- Reconstruction of criterion attainment and identification of two seesaw stopping-rule discrepancies.
- Agreement between the bird-level table and the observed group totals: 7/7 diverse-training birds and 3/6 control birds attained the cane criterion.
- Inspection of the exact-test output: 700 permitted assignments, including 35 equally or more extreme results.
- Inspection of the confidence-set table and leave-one-bird-out results.

Repeated explanations were requested for the estimand, randomization test and confidence-set construction.

## Additional AI-assisted checks

During report preparation, AI reviewed the supplied notebook outputs and compared them with the report.

The sex-standardized estimate was +53.85 percentage points, with a 95% randomization-based interval of 0–76.92 percentage points. The sharp-null test gave p = 0.050. This test was distinguished from testing a zero average effect when individual effects may differ.
