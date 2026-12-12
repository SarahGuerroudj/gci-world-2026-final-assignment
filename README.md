# GCI World 2026 Final Assignment

This repository contains the materials and workspace for the GCI World 2026
September final assignment using Company A's telecom dataset.

## Objective

Build a data-driven machine learning proposal that:

- identifies a client-specific business problem through market analysis and EDA,
- develops at least one appropriate machine learning or statistical model,
- explains the model name, evaluation metric, and score,
- quantifies the expected business impact, and
- recommends a concrete, evidence-backed implementation.

## Repository layout

```text
Final Assignment/
├── README.docx
├── ENG_Company _A_ Dataset Overview.docx
├── tutorial.ipynb
└── telecom/
    ├── Client.csv
    └── Record.csv
docs/
├── final_assignment_tutorial.pdf
├── Final Assignment — Practical Guide & Examples.pdf
└── README.docx.pdf
slides/
notebooks/
references/
requirements.txt
```

The original course materials and dataset are preserved in `Final Assignment/`.
Place the reproducible analysis notebook in `notebooks/` and the final PDF
presentation in `slides/`.

## Dataset

The `telecom` folder contains two large CSV files:

- `Client.csv`: customer attributes and a churn target
- `Record.csv`: historical usage records

The dataset overview and tutorial notebook explain available fields and show
how to begin. The `churn` column indicates churn between 31 and 60 days after
the observation date.

## Local setup

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Start Jupyter:

```powershell
jupyter notebook "Final Assignment/tutorial.ipynb"
```

## Required deliverables

1. **Slides:** PDF, up to 15 slides, maximum 10 MB.
2. **Notebook:** reproducible `.ipynb`, `.py`, or `.zip`.
3. **References:** on-slide citations and a matching Omnicampus reference list.

Submission files must use the Omnicampus account name:

- `[OmnicampusAccountName].pdf`
- `[OmnicampusAccountName].ipynb`

## Submission checklist

- [ ] Market context and client-specific pain point are explicit
- [ ] EDA is based on the actual telecom dataset
- [ ] At least one appropriate model is named and evaluated
- [ ] Metric and score are written clearly on slides
- [ ] Quantitative model insights inform the business proposal
- [ ] Proposal impact and assumptions are quantified
- [ ] Charts are readable and cited where appropriate
- [ ] External sources and generative-AI chat URLs are cited
- [ ] Slides and notebook use the account-name file convention

## Important dates

- **Submissions open:** October 8, 2026, 12:00 UTC
- **Deadline:** November 28, 2026, 11:30 UTC
- Late submissions are not accepted.

## Academic integrity

Discussion is allowed, but direct copying is not. All external data, methods,
visualizations, text, and generative-AI use must be cited.
