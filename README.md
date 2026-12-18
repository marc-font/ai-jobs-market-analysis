# AI Jobs Market Analysis (2025–2026)

Exploratory data analysis of **1,501 AI job postings** across industries, countries and AI specializations, looking at salaries, remote work, in-demand skills and how pay relates to demand.

**Author:** Marc Font · AI student at Universitat Autònoma de Barcelona (UAB)

## Key findings

- **Average salary:** ~$193,000 USD, with the highest-paying roles in Big Tech (FAANG+), especially LLM / Generative AI engineering.
- **Most demanded role type:** AI Engineering.
- **Remote flexibility:** about **77%** of postings offer fully remote (~37%) or hybrid (~40%) work; only ~23% are on-site.
- **Top required skills:** Python first, followed by SQL, PyTorch/TensorFlow, communication, LangChain/LLM APIs, MLOps/Kubernetes and cloud platforms.
- **Salary vs. demand:** higher demand scores correlate with higher salaries, especially above a demand score of 85, and senior roles cluster at the top.

The full write-up is in [REPORT.md](REPORT.md).

## What the notebook does

[`ai_jobs_analysis.ipynb`](ai_jobs_analysis.ipynb) walks through:

1. Summary statistics for the dataset.
2. Average salary by job category.
3. Remote work distribution.
4. Top 10 required skills, parsed from the pipe-separated `required_skills` field.
5. Experience level distribution.
6. Salary vs. demand score, split by seniority.

## Dataset

The analysis uses `ai_jobs_market_2025_2026.csv` (1,501 rows), which is not redistributed in this repository. Key columns: `job_title`, `job_category`, `experience_level`, `annual_salary_usd`, `remote_work`, `required_skills`, `demand_score`, `demand_growth_yoy_pct`, `is_senior` and `is_llm_role`. To rerun the notebook, place the CSV in a `data/` folder next to it.

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook ai_jobs_analysis.ipynb
```

## Repository structure

```text
.
├── ai_jobs_analysis.ipynb  # Exploratory analysis notebook
├── REPORT.md               # Written report with findings and takeaways
├── requirements.txt
└── README.md
```

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter
