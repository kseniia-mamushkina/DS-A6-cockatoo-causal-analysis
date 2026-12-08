# DS-A6 — Causal Claim and Sensitivity Analysis

## Diverse prior experience and novel-task performance in Goffin’s cockatoos

**Author:** Kseniia Mamushkina  
**Student ID:** 2026A8010351001  
**Course:** Data Science

## Research question

How does assignment to diverse tool-use training affect the probability of reaching the cane learning criterion within ten sessions, compared with repeated training on one task?

This secondary analysis uses a randomized experiment with 13 Goffin’s cockatoos (*Cacatua goffiniana*). Seven birds received training on three tasks; six received repeated training on a single task. Both groups subsequently completed seesaw and cane transfer tests in that fixed order.

The primary outcome is cane criterion attainment: at least 10 successful trials out of 12 in each of two consecutive sessions, within ten sessions. The experimental unit is the individual bird. The target estimand is the sample average treatment effect of training assignment on this binary outcome, expressed in percentage points.

## Data source

Ibáñez de Aldecoa, P., Auersperg, A. M. I., Griffin, A. S., & Tebbich, S. (2023). Ratcheting up tool innovation in Goffin’s cockatoos (*Cacatua goffiniana*): The effect of contextually diverse prior experience. *Ethology, 129*, 133–145.

- [Article](https://doi.org/10.1111/eth.13351)
- [Public dataset: University of Vienna, PHAIDRA](https://phaidra.univie.ac.at/view/o:1620423)

The Excel file contains Phase 2 transfer-test records; Phase 1 training records are not included. The analysis reads the first worksheet and verifies the original file using SHA-256:

```text
e7e71883864320877193d899be64da0d0e6d8d2308a7acab4cbad793b3cd4b09
```

## Analysis

- Audit missingness, duplicate trial keys, variable ranges and consistency within birds.
- Reconstruct session success and criterion attainment, distinguishing recorded failures from empty rows after testing stopped.
- Specify a causal DAG and identification assumptions.
- Estimate the group difference standardized to the full sample’s sex composition: 8/13 male and 5/13 female.
- Enumerate all 700 assignments preserving the observed treatment counts within sex for a two-sided sharp-null randomization test, assuming equal probabilities for these assignments.
- Construct a 95% randomization-based confidence set for the average effect, allowing individual treatment effects to differ.
- Recalculate the estimate after excluding each bird, retaining the original sex weights.
- Examine early cane and first-session seesaw performance as exploratory outcomes.

The secondary-analysis plan was developed after inspection of the published study and data; it was not preregistered.

## Main results

| Measure | Result |
|---|---:|
| Cane criterion attainment: diverse training | 7/7 birds |
| Cane criterion attainment: single-task training | 3/6 birds |
| Unadjusted difference | +50.00 percentage points |
| Sex-standardized estimate | +53.85 percentage points |
| 95% randomization-based interval | 0.00 to +76.92 percentage points |
| Two-sided sharp-null randomization test | p = 0.050 (35/700 assignments) |
| Leave-one-bird-out estimates | +38.46 to +58.97 percentage points |

The estimated direction remained positive after every single-bird exclusion. However, the confidence interval includes zero, so a positive average effect is not firmly established. The sharp-null test concerns no effect on any bird; it is distinct from testing a zero average effect when individual effects may differ.

## Interpretation and limitations

A causal interpretation depends on the reported random assignment and the stated identification assumptions. Allocation records and Phase 1 exposure records are unavailable for independent audit. The small sample limits precision and generalization beyond these experienced, captive-reared birds and the fixed testing sequence.

Two seesaw stopping-rule discrepancies were retained and flagged. Cane stopping matched the reconstructed rule for all birds. Exploratory comparisons use the same birds and do not constitute independent replications. The analysis does not establish a particular cognitive mechanism, sex-specific treatment benefits or a general improvement in problem-solving ability.

## Core files

| File | Purpose |
|---|---|
| `DS_A6_cockatoo_causal_analysis.ipynb` | Analysis notebook, including code, tables, figures and interpretation |
| `DS_A6_Cockatoo_Causal_Analysis_Report.pdf` | Written report |
| `Ibáñez_de_Aldecoa_et_al_Dataset_Ratcheting_up_tool_innovation_in_Goffin_s_cockatoos.xlsx` | Original trial-level dataset |
| `requirements.txt` | Pinned library versions |
| `AI_use_log.md` | Disclosure of AI assistance and verification |
| `README.md` | Project overview and reproduction instructions |

## Reproduction in Google Colab

1. Open `DS_A6_cockatoo_causal_analysis.ipynb` in Google Colab.
2. Upload the original Excel file and `requirements.txt` using the runtime’s **Files → Upload** option. Preserve the Excel filename exactly as listed above.
3. Add a code cell at the top and install the recorded dependencies:

   ```python
   %pip install -r requirements.txt
   ```

4. If Colab requests a runtime restart after installation, restart before continuing.
5. Run the notebook’s cells from top to bottom. The data-loading cell checks the Excel checksum before analysis.
6. Compare the primary estimate, confidence interval, exact-test result and sensitivity estimates with the table above. Tables and figures are displayed in the notebook.

### Recorded execution environment

```text
Environment: Google Colab
Python: 3.13.18
Platform: Linux-6.6.159+-x86_64-with-glibc2.39

numpy==2.4.6
pandas==2.2.3
scipy==1.16.3
matplotlib==3.10.0
openpyxl==3.1.5
```

The notebook records seed **42**. The randomization test and confidence-set construction use exhaustive enumeration rather than Monte Carlo sampling.

## AI assistance

ChatGPT assisted with dataset discovery, methodological explanations, code, English translation and report preparation. The scope of assistance, accepted and revised advice, and verification activities are documented in `AI_use_log.md`.
