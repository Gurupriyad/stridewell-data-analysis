# Web Traffic Analysis – Initial Exploration

## Project overview
This project demonstrates the first step in a reproducible data analysis workflow: loading a raw web-traffic export and checking its structure and data quality with Python and pandas.

## Project structure
```text
web-traffic-analysis/
├── data/                         # Reserved for processed/cleaned data
├── datasets/
│   └── web_traffic.csv           # Sample raw web-traffic data (40 rows)
├── notebooks/
│   └── 01_initial_exploration.ipynb
├── README.md
└── .gitignore
```

## Dataset columns
- `date`: reporting date
- `visits`: total visits
- `unique_visitors`: distinct visitors
- `bounce_rate_pct`: bounce rate percentage
- `avg_session_sec`: average session duration in seconds
- `signups`: new signups
- `paid_orders`: completed paid orders
- `top_source`: leading traffic source for the day

The sample intentionally includes data-quality issues such as missing values, a negative visit count, and a non-numeric session-duration value. These are included for exploration practice and should be investigated before analysis.

## Requirements
- Python 3
- Jupyter Notebook
- pandas

Install dependencies:
```bash
python -m pip install pandas jupyter
```

## Run the notebook
From the project root:
```bash
jupyter notebook
```
Open `notebooks/01_initial_exploration.ipynb` and run all cells. The notebook loads `../datasets/web_traffic.csv`, previews the first five rows, displays column types and non-null counts, checks missing values, and produces numeric summary statistics.

## Initial quality-check reminders
- Investigate negative visit counts.
- Review missing values before calculating metrics.
- Check columns for unexpected data types.
- Do not silently replace or remove questionable records without documenting the decision.
