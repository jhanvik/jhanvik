# Hi, I'm Jhanvi Kasundra

Data scientist and analyst focused on **risk modeling, forecasting and business analytics**. I build models and dashboards that can be defended and acted on: leakage checks, out-of-sample testing, honest limitations, and a clear link to business impact.

I'm looking for roles in **risk and quantitative modeling, data science, and business analytics / BI** in data-driven organizations.

## Skills

- **Modeling and statistics:** logistic regression and WoE/IV scorecards, gradient boosting (LightGBM), time series and forecasting (stationarity tests, error-correction models, GARCH), Monte Carlo simulation, calibration, SHAP explainability, fairness checks
- **Validation and testing:** out-of-sample and expanding-window backtesting, bootstrap confidence intervals, Diebold-Mariano, Kupiec and Christoffersen tests, leakage and look-ahead checks, model documentation and monitoring plans
- **Decision analytics:** scenario and stress analysis, cutoff and net-benefit optimization, sensitivity and reverse stress testing, KPI design
- **BI and data:** SQL, Power BI (DAX), Tableau, Streamlit dashboards, spend analytics, SAP data
- **NLP and LLM:** TF-IDF, Sentence-BERT, retrieval-augmented generation, structured extraction with verification and evaluation
- **Engineering:** Python (pandas, NumPy, SciPy, scikit-learn, statsmodels), pytest, GitHub Actions CI, git, reproducible environments

## Projects

| Project | What it shows | Headline result (from the repo README) |
|---|---|---|
| [**credit-pd-scorecard**](https://github.com/jhanvik/credit-pd-scorecard) | End-to-end probability-of-default model: leakage check, WoE/IV binning, points-based logistic scorecard, LightGBM challenger, SHAP, stability, fairness check, cost-based cutoff, Streamlit demo, independent validation report | One-time locked test evaluation: scorecard AUC 0.7717, LightGBM 0.7919. The business-impact difference between the two is not statistically distinguishable (interval includes zero) |
| [**stress-testing-model**](https://github.com/jhanvik/stress-testing-model) | Macro stress test for a credit-card portfolio on FRED data: stationarity tests, error-correction model with robust errors, expanding-window backtest, three scenarios, loss translation, reverse stress test, interactive dashboard | Illustrative severe scenario: 12.9% of exposure lost over 9 quarters vs 8.6% baseline. The README also reports that the model does not beat a simple AR(1) at one step |
| [**market-risk-engine**](https://github.com/jhanvik/market-risk-engine) | VaR and Expected Shortfall (historical, normal, Monte Carlo, GARCH) with rolling backtest, Kupiec and Christoffersen tests | Normal VaR at 99%: 83 exceptions vs 44.4 expected (fails Kupiec). Historical VaR: 47, but exceptions cluster |
| [**filings-credit-memo**](https://github.com/jhanvik/filings-credit-memo) | Local-LLM extraction from SEC 10-Ks with verbatim-quote verification, refusal logic and a hand-labeled evaluation | 4/9 correct on a frozen held-out set, 0 false answers on 19 unanswerable questions. Small sets, wide intervals, reported as such |
| [**job-resume-matching-nlp**](https://github.com/jhanvik/job-resume-matching-nlp) | TF-IDF and Sentence-BERT resume-to-job matching with a skill-gap report | 61,765 TF-IDF matches over 12,353 resumes; SBERT run on a 200-resume sample |

## Working with the business

- I turn business questions into measurable targets and decisions before modeling, with the assumptions written down.
- I translate model output into choices a non-technical stakeholder can act on: approval cutoffs, loss ranges, scenario comparisons, net benefit.
- I build dashboards and KPI reporting for business users in Power BI, Tableau and Streamlit.
- I have built spend-analytics models and dashboards on integrated SAP data across 70 business units, working with procurement and business stakeholders.
- I have led cross-agency predictive analytics (classification, regression, forecasting), coordinating with teams outside my own.
- I explain model behavior and limits in plain language: reason codes, SHAP summaries, and a limitations section in every project.
- I document validation findings and monitoring plans so reviewers can challenge the work.
- I take projects end to end, from data audit to a tested, documented, runnable demo.

## How I work

- Every analysis ends in a decision, with the assumptions stated.
- Test sets are locked and touched once. Dev results are labeled as optimistic.
- Scenarios, costs and assumptions are labeled illustrative, never presented as official or real.
- Every repo has tests, CI, a pinned environment and a limitations section.

## Education

- **PhD in Business (Finance), Executive program**, expected 2029
- **Master's in Data Science**, University at Buffalo, State University of New York, 2021-2023
- **Bachelor's in Computer Engineering**, University of Mumbai, 2017-2021

## Contact

[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jhanvikasundra/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jhanvikasundra14@gmail.com)
[![Tableau](https://img.shields.io/badge/-Tableau-E97627?style=for-the-badge&labelColor=212121&logo=tableau)](https://public.tableau.com/app/profile/jhanvi.minzal.kasundra)
