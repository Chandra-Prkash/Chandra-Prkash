# Hi, I'm Chandra Prakash

**Data scientist focused on AI evaluation: testing whether models, and the numbers behind them, can be trusted.**

I build Python tools that grade model answers, check statistical claims and turn messy data into
decisions. Every project below is checked automatically on GitHub Actions.

## AI evaluation

- **[llm-judge-audit](https://github.com/Chandra-Prkash/llm-judge-audit)**: can you trust an AI to grade other AIs? I compared GPT-4's verdicts with 65 human raters. It agrees with humans as often as they agree with each other, but it favours its own answers and changed its verdict 16% of the time when the answers swapped places
- **[llm-eval-harness](https://github.com/Chandra-Prkash/llm-eval-harness)**: grades model answers with explicit checks and measures how well human raters agree, using Cohen's kappa
- **[ai-training-math-stats-benchmarks](https://github.com/Chandra-Prkash/ai-training-math-stats-benchmarks)**: three benchmark tasks with verified solutions and automatic graders that explain why a model's answer is wrong

## Data science

- **[splitleak](https://github.com/Chandra-Prkash/splitleak)**: catches train/test leakage that date checks miss. It flags the leak in the first version of my churn model, where training outcomes ran 89 days into the test period ([live app](https://splitleak.streamlit.app/))
- **[customer-churn-rfm-sql](https://github.com/Chandra-Prkash/customer-churn-rfm-sql)**: predicts which of 23,500 customers will stop buying, using SQL and scikit-learn (ROC-AUC 0.805 on a later period). The README explains a data leak I found and fixed, and how it changed which model won ([live app](https://chandra-prkash-customer-churn-rfm-sql-app-d7p56c.streamlit.app/))
- **[ndr-audit](https://github.com/Chandra-Prkash/ndr-audit)**: explainable anomaly detection for failed deliveries. On simulated data with full coverage, 75% of its flags were right and it caught 79% of fakes; the README shows where it stops working
- **[abtest-planner](https://github.com/Chandra-Prkash/abtest-planner)**: sample size, power and confidence intervals for A/B tests, with a warning when a "significant" result comes from an underpowered test
- **[lp-scheduler](https://github.com/Chandra-Prkash/lp-scheduler)**: finds the cheapest staff schedule that meets demand, using integer programming

## Tools

Python · pandas · NumPy · SciPy · scikit-learn · SQL · Streamlit · pytest · GitHub Actions

## Background

- Generalist at Outlier, an AI training platform: 126 tasks reviewing, ranking and refining model responses
- B.Sc. in Mathematical Computing, 2025–2029 (in progress)
- Earlier: a year in operations, building Python data pipelines and reporting dashboards

**Open to remote data scientist and AI evaluation roles.**
[Portfolio](https://chandra-prkash.github.io/ai-training-math-stats-benchmarks/)
