## Data files for our AI Race Group Project

### Datasets and Descriptions
---
### `raw/`
#### `epoch_notable_ai_models.csv`
* **Source:** Epoch AI, *Notable AI Models* database ([epoch.ai/data](https://epoch.ai/data)), snapshot through April 23, 2026. Licensed CC BY 4.0.
* **Size:** 1,011 rows (one per model) x 47 columns.
* Epoch includes models that were state of the art, highly cited or historically important. Key columns: `Model`, `Organization`, `Publication date`, `Country (of organization)`, `Domain`, `Training compute (FLOP)`, `Training compute cost (2023 USD)`, `Training hardware`, `Model accessibility`.

#### `ai_index_2026_us_china.csv`
* **Source:** Stanford HAI, *Artificial Intelligence Index Report 2026* (425-page PDF, [hai.stanford.edu/ai-index](https://hai.stanford.edu/ai-index)).
* **Size:** 66 rows, hand-extracted.
* Tidy (long) format: one row per value. Every row records the PDF page and figure number so it can be checked against the report.

| Column | Description |
|---|---|
| `theme` | Models, Investment, Infrastructure, Research, Patents, Open source, Robotics, Public opinion |
| `metric` | What is measured, e.g. "Private AI investment" |
| `country` | United States, China, or another country/region |
| `year` | Year the value refers to |
| `value` | The number |
| `unit` | e.g. USD billions, % of world, models |
| `pdf_page` | Page in the AI Index PDF |
| `figure` | AI Index figure number |
| `note` | Context or caveats |

#### `macropolo_ai_talent.csv`
* **Source:** [MacroPolo, Global AI Talent Tracker 2.0](https://macropolo.org/interactive/digital-projects/the-global-ai-talent-tracker/).
* **Coverage:** United States and China, 2019 and 2022.
* **Variables:** Shares of sampled top-tier AI researchers by undergraduate education and institutional affiliation.
* Selected percentages manually extracted from published charts.
* The dataset samples NeurIPS researchers rather than the entire AI workforce.

#### `ifr_robot_installations.csv`
* **Source:** [International Federation of Robotics](https://ifr.org/), World Robotics reports 2023–2025.
* **Coverage:** United States and China, 2022–2024.
* **Variables:** Annual industrial robot installations in thousands and calculated China/US ratios.

#### `ifr_robot_density.csv`
* **Source:** International Federation of Robotics, revised manufacturing employment statistics.
* **Coverage:** United States and China, 2024.
* **Unit:** Operational industrial robots per 10,000 manufacturing employees.
* Uses revised employment figures, which limit comparability with earlier density estimates.

#### `robotaxi_rides.csv`
* **Sources:** Stanford AI Index Report 2026 and Waymo's official 2024 and 2025 annual reviews.
* **Coverage:** Waymo and Apollo Go, 2024–2025.
* **Unit:** Annual autonomous rides in millions.
* Values are rounded; Apollo Go's 2025 figure is estimated.

#### Additional Stanford AI Index data
* Supplementary observations are recorded directly in `04_ecosystem.ipynb`.
* Figure 1.6.11, p. 54: highly cited AI papers.
* Figure 1.7.2, p. 57: historical AI patent shares.
* Figure 1.7.5, p. 59: AI patent forward citations.
* Historical patent shares include approximate readings from published charts.

### `clean/`
#### `models_clean.csv` (created by `data_analysis/01_data_cleaning.ipynb`)
The Epoch data with derived columns:

| Column | Description |
|---|---|
| `year` | Release year |
| `country_group` | `United States`, `China`, `US-China collab` or `Other` (a model is US or China only if built solely there) |
| `any_us`, `any_china` | True if any developing organization is in that country (the AI Index counting method) |
| `open_weights` | True if weights are publicly released |
| `sector` | `Industry` or `Academia only` |
| `compute_flop` | Training compute in floating point operations |
| `cost_usd_2023` | Estimated training compute cost (2023 USD) |
| `chip_vendor` | NVIDIA, Google TPU, Huawei, Other, Unknown |
| `export_compliant_chip` | True if trained on NVIDIA's China-specific A800, H800 or H20 |
| `is_robotics`, `is_language` | Domain flags |

#### `us_china_scorecard.csv` (created by `data_analysis/05_scorecard.ipynb`)
13 metrics with the US value, China value, US/China ratio and leader. This is the data behind the scorecard chart.
