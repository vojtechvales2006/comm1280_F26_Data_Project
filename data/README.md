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
