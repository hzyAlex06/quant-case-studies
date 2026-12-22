# Quantitative Finance & Empirical Asset Pricing Case Studies

**Author:** Ziyou (Alex) He · B.Econ&Fin, The University of Hong Kong (HKU Business School)  
**Interactive Portfolio:** [https://alexheziyou.com/projects](https://alexheziyou.com/projects) · **LinkedIn:** [linkedin.com/in/alexheziyou](https://www.linkedin.com/in/alexheziyou/)

This public repository hosts four standalone empirical finance case studies — each delivered as an **executed, richly annotated Jupyter Notebook** (with theoretical background, literature context, derivations, formatted tables, embedded plots, and academic references), a multi-page **working-paper PDF report** (abstract, JEL codes, KaTeX-typeset equations, booktabs tables, running headers, and references), and compact **aggregated portfolio-level JSON data** so every notebook runs out of the box.

## Case Studies

| Case Study | Sample & Source | Interactive Web Lab | Jupyter Notebook | PDF Report |
| :--- | :--- | :---: | :---: | :---: |
| **Empirical Test of Unconditional & Conditional CAPM** | 1963–2024 · WRDS (CRSP, Compustat, FF) | [Live ↗](https://alexheziyou.com/projects/capm-empirical-test) | [`.ipynb`](./notebooks/capm-empirical-test.ipynb) | [`.pdf`](./reports/capm-empirical-test.pdf) |
| **Two-Asset Mean-Variance Optimization (In-Sample vs. OOS)** | 1963–2026 · WRDS (`ff.factors_monthly`) | [Live ↗](https://alexheziyou.com/projects/mean-variance-optimization) | [`.ipynb`](./notebooks/mean-variance-optimization.ipynb) | [`.pdf`](./reports/mean-variance-optimization.pdf) |
| **Sloan (1996) Accruals Anomaly & FF3 Alpha** | 1990–2024 · WRDS (CRSP, Compustat, FF) | [Live ↗](https://alexheziyou.com/projects/sloan-accruals-anomaly) | [`.ipynb`](./notebooks/sloan-accruals-anomaly.ipynb) | [`.pdf`](./reports/sloan-accruals-anomaly.pdf) |
| **Financial Time-Series Analysis (AAPL, GOOG, IBM, MSFT)** | 2010–2016 · Public daily closing prices | [Live ↗](https://alexheziyou.com/projects/equity-time-series-lab) | [`.ipynb`](./notebooks/equity-time-series-lab.ipynb) | [`.pdf`](./reports/equity-time-series-lab.pdf) |

## Repository Layout

```text
quant-case-studies/
├── notebooks/   # Executed Jupyter Notebooks (.ipynb) with theory, discussion & embedded charts
├── reports/     # Working-paper PDF reports (.pdf) with abstracts, JEL codes, KaTeX & booktabs tables
└── data/        # Compact aggregated JSON datasets (portfolio-level only)
```

## Running the Notebooks Locally

```bash
git clone https://github.com/hzyAlex06/quant-case-studies.git
cd quant-case-studies
pip install pandas numpy matplotlib jupyter
jupyter notebook notebooks/
```

Every notebook automatically reads from `../data/<dataset>.json` locally (and falls back to `https://alexheziyou.com/downloads/data/<dataset>.json` if opened standalone outside this repository).

## Data & Academic Disclaimer

- **Aggregated outputs only:** In compliance with academic and vendor data licensing (WRDS / CRSP / Compustat), **no raw or stock-level licensed records** are included in this repository — only aggregated portfolio-level summaries, regression statistics, and factor series.
- **Educational purpose:** All analyses represent personal academic research for educational and portfolio purposes only and do not constitute investment advice.
