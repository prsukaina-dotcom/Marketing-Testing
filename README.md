# Statistical Evaluation of Marketing Campaign Effectiveness Using A/B Testing

Master of Information Technology, Data Analysis course, Week 15 capstone, **Project 06**.
Al-Furat Al-Awsat Technical University, Technical College of Management.

## Purpose
Users were randomly shown either an **advertisement** (`ad`, n = 564,577) or a **public service announcement** (`psa`, control, n = 23,524).
This project tests whether the advertisement increased the conversion rate and by how much, and checks that the answer is robust to the statistical method and to user sub-groups.

**Research questions**
1. Is the conversion rate higher with the ad than with the PSA (H0: p_ad = p_psa, two-sided, alpha = 0.05)?
2. Is the result robust to the test, the interval method and covariate adjustment?
3. Do conversion and the ad effect vary with exposure (`total_ads`), day, or hour?

## Methods
Pooled two-proportion z-test, chi-square, Fisher exact; Wald, Newcombe and Agresti-Caffo intervals; permutation test (200,000 shuffles); bootstrap (20,000);
logistic regression (unadjusted, adjusted, interaction) with average marginal effect; Cochran-Mantel-Haenszel with Breslow-Day test over 9 exposure bands;
day/hour chi-square tests, per-day contrasts (Benjamini-Hochberg), interaction likelihood-ratio tests; power / minimum detectable effect.

## Main results
| Quantity | Value |
|---|---|
| Conversion, ad vs PSA | 2.55% vs 1.79% |
| Absolute difference | 0.77 pp (95% CI 0.59 to 0.94, Newcombe) |
| Relative lift | 43.1% |
| Odds ratio (unadjusted / adjusted) | 1.44 / 1.48 |
| z-test p-value | 1.7e-13 |
| Incremental conversions | about 4,343 |

The ad effect is concentrated among users who saw about 26-250 ads (Breslow-Day p < 0.001) and does not differ significantly by day or hour.
Exposure, day and hour are measured after assignment, so those findings are descriptive. See the report for limitations.

## Repository structure
```
analysis.ipynb      full analysis (runs top to bottom, seed 42)
requirements.txt    Python dependencies
data/               put marketing_AB.csv here (see data/README.md)
figures/            figures produced by the notebook
results/results.json  every number quoted in the report
report/             technical report (PDF + Word)
```

## How to reproduce
```bash
git clone https://github.com/<username>/<repository>.git
cd <repository>
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# download marketing_AB.csv into data/ (see data/README.md)
jupyter notebook analysis.ipynb                         # Run All
```
Tested with Python 3.12.3, pandas 3.0.6, SciPy 1.18.1, statsmodels 0.15.0. Runtime is under one minute.

## Data and licence
Dataset: "Marketing A/B Testing", Kaggle user `faviovaz`, https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing.
Check the licence on the Kaggle page before redistributing the data. The data contain only anonymised numeric user IDs.

## AI-assistance disclosure
An AI assistant (Claude, Anthropic) helped write and structure the code and draft the report. Adapt this note to the course policy.
