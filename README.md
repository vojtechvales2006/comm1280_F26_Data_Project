# Is China Catching Up to the US in the AI Race?
---
#### Group data project by Alex Rosen, Vojtech Vales and Nico Fodor
---

![Scorecard](data_analysis/figures/06_scorecard.png)

### Main Goal
Since DeepSeek-R1 launched in January 2025, headlines have claimed that China has caught up with the US in artificial intelligence. Others argue the US lead has never been larger. This project tests both claims with data. We compare the two countries on **models** (how many notable models each builds, and whether they release them openly), **compute** (how large their biggest training runs are, and whether US chip export controls changed that), the wider **ecosystem** (investment, data centers, research, patents) and **deployment** (industrial robots). Our goal is to show *where* China is catching up and where it is not.

### Research Questions
* **RQ1:** How have US and Chinese shares of the world's notable AI models changed since 2015?
* **RQ2:** Is the US still ahead at the frontier, where models need the most compute?
* **RQ3:** Beyond models, which country leads on investment, infrastructure, research, patents and robots?
* **RQ4:** Did the October 2022 US chip export controls slow China's frontier scaling?

Full hypotheses are in [`research_questions_and_hypotheses.ipynb`](research_questions_and_hypotheses.ipynb).

### Key Findings
| Finding | Evidence |
|---|---|
| China's share of notable AI models rose from **4% (2019) to 32% (2025)**; the US fell from 78% to 56% | Epoch AI, notebook 02 |
| **63%** of China's notable models since 2023 are open-weight, vs **32%** of US models | Epoch AI, notebook 02 |
| The largest US training run in 2025 used **~33x** China's compute; the costliest US model cost **~57x** China's costliest | Epoch AI, notebook 03 |
| After the Oct 2022 export controls, US frontier compute grew **~245x** (2021 to 2025) vs **~15x** for China | Epoch AI, notebook 03 |
| The US leads on private investment (**23x**), data centers (**12x**) and new AI startups (**12x**) | AI Index 2026, notebook 04 |
| China leads on AI patents (**74% vs 12%** of the world), publications (**2.4x**) and industrial robots (**8.6x**) | AI Index 2026, notebook 04 |
| The best US and Chinese models are within **2.7%** of each other on the Arena leaderboard (Mar 2026) | AI Index 2026, notebook 05 |

**Bottom line:** the US leads on everything that costs money; China leads on volume and openness; on model quality the race is nearly tied.

### Datasets
* **Epoch AI, Notable AI Models** ([epoch.ai/data](https://epoch.ai/data))
  1,011 AI models from 1950 to April 2026, each with release date, developer, country, training compute, training cost, hardware and access type (open weights, API, unreleased). Our main dataset for models and compute.
* **Stanford HAI, AI Index Report 2026** ([hai.stanford.edu/ai-index](https://hai.stanford.edu/ai-index))
  We extracted 66 US vs China data points (investment, data centers, publications, citations, patents, robots, benchmark scores) into a tidy CSV, with the PDF page and figure number for every value.

**Dimensions:** TIME (2015 to 2026), LOCATION (country of developer), ORGANIZATION (lab, industry vs academia), MODEL (compute, cost, hardware, open vs closed).

### Folder Navigation Guide
| Folder / File | Description |
|---|---|
| [`data/`](data/) | Raw and cleaned datasets, with a data dictionary |
| [`data_analysis/`](data_analysis/) | Numbered Jupyter notebooks for cleaning, analysis and charts, run in order 01 to 05 |
| [`data_story_outputs/`](data_story_outputs/) | Blog post presenting our findings for a general audience |
| [`presentations/`](presentations/) | Initial and final presentation slides |
| [`project_plan.ipynb`](project_plan.ipynb) | Who did what, and our timeline |
| [`research_questions_and_hypotheses.ipynb`](research_questions_and_hypotheses.ipynb) | Research questions and hypotheses |
| `requirements.txt` | Python packages needed to run the notebooks |

### How to Reproduce
```bash
pip install -r requirements.txt
cd data_analysis
jupyter notebook   # run 01_data_cleaning.ipynb first, then 02 to 05
```

### Limitations
* "Notable" is Epoch AI's editorial judgment, so it may undercount Chinese models with little English-language coverage.
* Many recent frontier models no longer disclose training compute, so compute comparisons rely on a smaller set of models.
* Private investment figures exclude Chinese state funding (an estimated $184B through government guidance funds, 2000 to 2023).
* Our export controls analysis is a before/after comparison, not a causal estimate.

### How Can This Be Applied Elsewhere?
The scorecard approach (comparing two countries across many measures on one log-ratio chart) works for any technology race, such as semiconductors, electric vehicles, biotech or clean energy. It shows why single headline metrics, like "number of models" or "dollars invested", can tell opposite stories about who is ahead.
