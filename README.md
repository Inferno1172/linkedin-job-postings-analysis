# LinkedIn Job Postings Analysis

An exploratory data analysis project investigating how job opportunities differ across industries, locations, experience levels, compensation and remote-work arrangements using a LinkedIn job postings dataset.

**Technologies:** Python, pandas, NumPy, Matplotlib

**Academic module:** Programming for Data Analytics (Singapore Polytechnic)

## Approach

- Inspect four source tables, each containing 123,849 job-posting records, and assess missing values and data types.
- Merge the related tables by `job_id` and infer industry and experience categories from job-title keywords.
- Standardise salary estimates to an annual basis when supported by the pay period; use hierarchical median imputation for incomplete salary, application and view counts.
- Visualise job distribution, salary ranges, engagement, experience levels, remote-work availability and location differences across industries.

## Findings and limitations

The notebook reveals substantial incompleteness in the original salary fields: only 6,280 of 123,849 records in the explored source table contain a reported median salary. It also documents missing values in applications, remote-work indicators and experience levels. The resulting visualisations are useful for comparing broad patterns, but inferred industries and experience levels, imputed salaries, and the treatment of missing remote-work flags as non-remote should be considered when interpreting them.

## Repository structure

- [`PDAS Assignment.ipynb`](PDAS%20Assignment.ipynb) — full exploratory analysis, preprocessing and visualisations.
- `datasets/` — required local input files (not included in this repository).

## Getting started

Install the notebook dependencies:

```bash
python -m pip install jupyter pandas numpy matplotlib
```

Obtain the original LinkedIn postings data used for the assignment and place the four CSVs in `datasets/` as `postings1.csv`, `postings2.csv`, `postings3.csv` and `postings4.csv`. The notebook expects the original table schemas; an unrelated copy of a LinkedIn dataset may not be compatible.

```bash
jupyter notebook "PDAS Assignment.ipynb"
```

Open the notebook from the repository root and run the cells in order. The committed notebook also contains existing analysis outputs for inspection.
