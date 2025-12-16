# Global Wellbeing Explorer

A single Jupyter notebook that joins three wellbeing-related datasets and explores relationships between economic, health, and education indicators. This README is a reviewer’s guide to the repository structure, the data, and how to run the notebook end to end.

## Repository Layout
- `wellbeing_explorer.ipynb` — main analysis and visualizations (run top to bottom).
- `datasets/ms2_flat_file.csv` — life expectancy + health indicators (2,938 rows, 22 columns).
- `datasets/ms3_website.csv` — population snapshots scraped from the web (239 rows, 6 columns).
- `datasets/ms4_api.csv` — World Bank-style macro data (16,930 rows, 9 columns).
- `data_analysis.db` — created by the notebook when loading data into SQLite.

## What the Notebook Does
1) Inspect the structure of each CSV (columns, row/column counts, load issues).
2) Load all three datasets into SQLite tables and perform a multi-table join on country/year.
3) Build exploratory visuals from the joined data:
   - Life expectancy distribution (histogram).
   - GDP vs. life expectancy (scatter).
   - Population trends for select countries (line).
   - Literacy rate vs. poverty ratio (scatter).
   - Average GDP by development status (bar).
   - Over-time comparison of GDP, life expectancy, and literacy (multi-line).
   - GDP correlations with life expectancy and literacy (scatter overlays).
4) Summarize learnings, data assumptions, and ethical considerations (bias, sourcing, transformations).

## Dependencies
- Python 3.9+ with `pandas` and `matplotlib`; `sqlite3` is standard library.
- Optional: `jupyter` or VS Code notebooks for execution.

## Running the Analysis
1) Install prerequisites (example):
   ```bash
   python -m venv .venv && source .venv/bin/activate
   pip install pandas matplotlib notebook
   ```
2) Launch and run the notebook:
   ```bash
   jupyter notebook wellbeing_explorer.ipynb
   ```
   Execute cells sequentially; this will create or overwrite `data_analysis.db` in the repo root.

## Tips for Reviewers
- Skim the markdown cells for concise explanations of each step before re-running code.
- The join logic lives in the SQLite section; verify the join keys (country/year) and resulting column names.
- Plots depend on non-null values; if you rerun with modified data, watch for NaNs affecting visuals.
- If you only need outputs, open the notebook and view rendered cells without execution.

## Data Provenance (high level)
- Life expectancy/health: Kaggle dataset aligned with WHO sources.
- Population: Wikipedia-derived estimates/projections.
- Macro indicators (GDP, literacy, poverty, internet use): World Bank open data.
