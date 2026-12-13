## Data analysis notebooks for our AI Race Group Project

This folder contains the Jupyter notebooks used to clean, analyze and visualize our data. Run them in order: `01` creates the clean dataset that the others read. All charts are saved to `figures/`.

---

### `01_data_cleaning.ipynb` (Alex)
- Loads the raw Epoch AI dataset and builds `data/clean/models_clean.csv`
- Key steps: parse dates, tag each model's country group, flag open-weight models, parse chip vendor from training hardware, flag export-compliant NVIDIA chips
- Data quality checks: missing values by column, date coverage

### `02_model_output.ipynb` (Alex)
- **RQ1 / H1:** notable models per year and share by country, 2015 to 2025
- Validates our counts against the Stanford AI Index (we get 60 US and 35 Chinese models for 2025 vs the Index's 59 and 35)
- Top labs in each country since 2023
- **H3:** open-weight share by country
- Key outputs: `figures/01_model_share.png`, `figures/02_open_weights.png`

### `03_compute_and_export_controls.ipynb` (Vojtech)
- **RQ2 / H2:** largest training run per year for each country (log scale)
- **RQ4:** growth in frontier compute from 2021 to 2025, before vs after the October 2022 export controls
- Chips used by Chinese labs before and after the controls
- Most expensive training runs in each country
- Key output: `figures/03_frontier_compute.png`

### `04_ecosystem.ipynb` (Nico)
- **RQ3 / H4:** private investment, new AI companies, data centers, publications, citations and patents
- Industrial robot installations and China's share of global installs
- Key outputs: `figures/04_ecosystem.png`, `figures/05_robots.png`

### `05_scorecard.ipynb` (all)
- Combines the results of notebooks 02 to 04 into 13 US vs China ratios
- Key outputs: `figures/06_scorecard.png`, `data/clean/us_china_scorecard.csv`

### Overall Project Focus
Whether China is "catching up" depends on the measure. The US leads on money and frontier compute; China leads on research volume, patents, robots and open models; model quality is nearly tied.
