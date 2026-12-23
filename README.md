# Hormonal therapy and recurrence-free survival in breast cancer: GBSG2 trial analysis

An end-to-end clinical data science analysis of real breast cancer trial data in Python. It covers data QC, CDISC ADaM-style datasets, survival statistics, machine learning and a patient-level prediction.

**Main result:** after adjusting for baseline differences, adjuvant hormonal therapy (tamoxifen) was associated with a **32% lower hazard of recurrence or death** (HR 0.68, 95% CI 0.53–0.88, p = 0.003) in 686 women with node-positive breast cancer.

![Kaplan–Meier curves](figures/km_by_treatment.png)

## Data
The **German Breast Cancer Study Group 2 (GBSG2)** trial: 686 patients with node-positive breast cancer and complete data, followed for recurrence-free survival (RFS) for up to 7.3 years. There are 299 events.
Source: Schumacher M. et al. (1994), *Journal of Clinical Oncology* 12:2086–2093. The dataset is distributed with the `lifelines` Python package, so no download is needed.

**Not a purely randomised comparison.** The original report covers [473 randomised patients](https://pubmed.ncbi.nlm.nih.gov/7931478/); this dataset has 686, so it includes non-randomised patients, with no flag to identify them. [Some patients were treated according to their own or their doctor's decision](https://link.springer.com/article/10.1186/s12874-026-02928-8). The treatment comparison is therefore analysed as observational.

## What the analysis does

| Step | Method | Result |
|---|---|---|
| 1. Data QC | 9 rule-based checks (completeness, ranges, plausibility) | 0 missing values; 1 record queried (premenopausal at age ≥ 60) |
| 2. CDISC-style datasets | Simplified ADaM `ADSL` and `ADTTE` (`PARAMCD`, `AVAL`, `CNSR`) with integrity checks | `adsl.csv`, `adtte.csv` |
| 3. Table 1 | Baseline characteristics by arm | Treated arm older and more often postmenopausal (76% vs 48%) |
| 4. Kaplan–Meier | KM estimates, log-rank test | 5-year RFS 58.1% vs 43.7%; log-rank p = 0.003 |
| 5. Cox regression | Multivariable Cox PH with Schoenfeld-residual checks | Nodes, grade and progesterone receptor predict risk; grade III shows possible non-proportional hazards (p = 0.04) |
| 5b. Sensitivity analysis | Cox model stratified by grade | Treatment estimate unchanged: HR 0.68 (95% CI 0.52–0.87) |
| 6. Machine learning | Cox PH vs random survival forest, 5-fold cross-validated C-index | 0.687 vs 0.694: no meaningful gain from the forest |
| 7. Patient-level output | Predicted RFS curves for one patient, with and without therapy | Example patient: 5-year RFS 43% → 56% |

![Adjusted hazard ratios](figures/cox_forest_plot.png)

## Why these choices
- **Adjusted, not just crude, comparison.** Table 1 shows imbalance between the arms: hormonal therapy was not allocated the same way across subgroups, and 76% of treated patients were postmenopausal against 48% of untreated patients. Adjusting for covariates accounts for the measured differences, but not for unmeasured ones.
- **Interpretable model over the black box.** The forest did not beat the Cox model on held-out data. A Cox model is far easier to explain to clinicians and to justify to regulators.
- **ADaM conventions.** `CNSR` = 1 means *censored*, the reverse of the raw event flag. Getting this wrong flips every survival result, so it is checked with an assertion.

## Limitations
- The hormonal therapy result is an adjusted association, not a randomised treatment effect. The original report on the randomised patients found no significant difference in recurrence-free survival by hormonal therapy. Chemotherapy duration is not in the dataset, so it is not adjusted for.
- Patients were treated in the 1980s, before HER2 testing and modern endocrine therapy, so absolute risks do not apply to today's patients.
- The "with vs without therapy" patient curves assume no unmeasured confounding.
- Validation is internal only. A clinical tool would need external validation, calibration and subgroup checks.
- This is an educational analysis and is not intended for clinical use. Software making patient-specific treatment recommendations may be regulated as a medical device (FDA SaMD, EU MDR).

## Run it
```bash
pip install -r requirements.txt
jupyter notebook gbsg2_survival_analysis.ipynb
```

## Files
- `gbsg2_survival_analysis.ipynb`: the full analysis, with outputs
- `adsl.csv`, `adtte.csv`: derived ADaM-style datasets
- `figures/`: Kaplan–Meier, forest plot and patient prediction charts

**Author:** Shamiel Quddus · BS Biotechnology · [LinkedIn](https://linkedin.com/in/shamilquddus)
