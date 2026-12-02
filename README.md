# Hi, I'm Jhanvi Kasundra

Data scientist and analyst focused on **credit risk, market risk and business analytics**. I build models and dashboards the way a bank would have to defend them: leakage checks, out-of-sample testing, honest limitations, and a clear link to business impact.

I'm looking for roles in **credit risk modeling, quantitative / market risk, business analytics and BI, and data science in banking and fintech**.

**Python · SQL · scikit-learn · LightGBM · statsmodels · Streamlit · pytest · GitHub Actions · Power BI (DAX) · Tableau**

Day to day I also build BI work: Power BI and Tableau dashboards and spend analytics on enterprise SAP data.

## Projects

| Project | What it shows | Headline result (from the repo README) |
|---|---|---|
| [**credit-pd-scorecard**](https://github.com/jhanvik/credit-pd-scorecard) | End-to-end probability-of-default model: leakage check, WoE/IV binning, points-based logistic scorecard, LightGBM challenger, SHAP, stability, fairness check, cost-based cutoff, Streamlit demo, independent validation report | One-time locked test evaluation: scorecard AUC 0.7717, LightGBM 0.7919. The business-impact difference between the two is not statistically distinguishable (interval includes zero) |
| [**stress-testing-model**](https://github.com/jhanvik/stress-testing-model) | Macro stress test for a credit-card portfolio on FRED data: stationarity tests, error-correction model with robust errors, expanding-window backtest, three scenarios, loss translation, reverse stress test, interactive dashboard | Illustrative severe scenario: 12.9% of exposure lost over 9 quarters vs 8.6% baseline. The README also reports that the model does not beat a simple AR(1) at one step |
| [**market-risk-engine**](https://github.com/jhanvik/market-risk-engine) | VaR and Expected Shortfall (historical, normal, Monte Carlo, GARCH) with rolling backtest, Kupiec and Christoffersen tests | Normal VaR at 99%: 83 exceptions vs 44.4 expected (fails Kupiec). Historical VaR: 47, but exceptions cluster |
| [**filings-credit-memo**](https://github.com/jhanvik/filings-credit-memo) | Local-LLM extraction from SEC 10-Ks with verbatim-quote verification, refusal logic and a hand-labeled evaluation | 4/9 correct on a frozen held-out set, 0 false answers on 19 unanswerable questions. Small sets, wide intervals, reported as such |
| [**job-resume-matching-nlp**](https://github.com/jhanvik/job-resume-matching-nlp) | TF-IDF and Sentence-BERT resume-to-job matching with a skill-gap report | 61,765 TF-IDF matches over 12,353 resumes; SBERT run on a 200-resume sample |

## How I work

- Every analysis ends in a decision: a cutoff, a loss figure, a scenario range, with the assumptions stated.
- Test sets are locked and touched once. Dev results are labeled as optimistic.
- Scenarios, costs and assumptions are labeled illustrative, never presented as official or real.
- Every repo has tests, CI, a pinned environment and a limitations section.

## Contact

[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jhanvikasundra/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jhanvik99@gmail.com)
[![Tableau](https://img.shields.io/badge/-Tableau-E97627?style=for-the-badge&labelColor=212121&logo=tableau)](https://public.tableau.com/app/profile/jhanvi.minzal.kasundra)
