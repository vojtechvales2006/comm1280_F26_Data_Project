# Who's Winning the AI Race? It Depends Where You Look
*By Alex Rosen, Vojtech Vales and Nico Fodor*

In January 2025 a little-known Chinese lab called DeepSeek released a model that matched OpenAI's best, reportedly for a fraction of the cost. Nvidia lost nearly $600 billion in market value in a day, and headlines declared that China had caught up.

Had it? We spent the semester trying to answer that with data. Our conclusion: **the question has no single answer, because the US and China are winning different races.**

---

## 1. China makes a growing share of the world's important models

Epoch AI, an independent research group, tracks every AI model it judges "notable": state of the art, widely cited or historically important. Of the 777 notable models released from 2015 to 2025, we tagged each by the country that built it.

![Share of notable AI models](../data_analysis/figures/01_model_share.png)

In 2019, China built just **4%** of the world's notable models. By 2025 it built **32%**. The US share fell from **78%** to **56%** over the same period. The US still releases more notable models every year (58 vs 33 in 2025), but the gap is closing fast.

(As a check, we re-counted the data the way the Stanford AI Index does and got 60 US and 35 Chinese models for 2025, almost exactly the Index's 59 and 35.)

## 2. China gives its models away

The biggest difference is not how many models each country builds, but what it does with them.

![Open weights share](../data_analysis/figures/02_open_weights.png)

From 2023 to 2025, **63%** of China's notable models were released with open weights, meaning anyone can download, run and modify them. Only **32%** of US models were. Alibaba's Qwen family alone has more than 113,000 derivative models on Hugging Face, and by early 2026 Chinese models made up 41% of downloads on the platform. China is competing for **adoption**, not just benchmark wins.

## 3. At the frontier, the US is still far ahead

Training the most capable models takes enormous computing power, and here the picture flips.

![Frontier compute](../data_analysis/figures/03_frontier_compute.png)

In 2025 the largest US training run used about **33 times** the compute of the largest Chinese run. The most expensive US model in the data, xAI's Grok 4, used roughly **$388 million** of compute. DeepSeek-R1 used about **$6.8 million**.

The timing matters. In October 2022 the US banned exports of advanced AI chips to China. From 2021 to 2025, the largest US training run grew about **245x**. China's grew about **15x**. Since the controls, Chinese labs in the data have trained on cut-down "export-compliant" Nvidia chips and on Huawei's domestic Ascend chips. A before-and-after comparison cannot prove the controls caused the gap, but the pattern matches what the controls were designed to do.

## 4. Money vs volume

Outside of models, the same split repeats. Using figures from the Stanford AI Index Report 2026:

![Ecosystem](../data_analysis/figures/04_ecosystem.png)

The US attracted **$285.9 billion** in private AI investment in 2025, **23 times** China's $12.4 billion (though China's state funds, an estimated $184 billion since 2000, are not counted). The US also has 12 times as many data centers and 12 times as many newly funded AI startups.

China, meanwhile, publishes more than twice the US share of AI research, earns more of the world's AI citations, and holds **74%** of newly granted AI patents worldwide, against 12% for the US.
However, China is also closing the gap in research influence. In 2021, the US led China by 31 papers among the world's 100 most-cited AI papers. By 2024, that lead had narrowed to just five.

![Research influence](../data_analysis/figures/04_research_impact.png)

Patent statistics tell a more complicated story. Although China dominates patent grants, the US accounts for approximately 52% of forward citations to AI patents granted between 2010 and 2024, compared with China's 30%. Producing more patents does not necessarily mean producing more influential inventions.

![Patent trends](../data_analysis/figures/04_patent_trends.png)

![Patent citations](../data_analysis/figures/04_patent_citations.png)

Human capital reveals another narrowing gap. According to MacroPolo, China's share of sampled top-tier AI researchers by undergraduate education increased from 29% in 2019 to 47% in 2022. Meanwhile, the US lead in institutional affiliation narrowed from 48 to 14 percentage points.

![AI talent](../data_analysis/figures/04_ai_talent.png)

China is increasingly competitive not only in research output, but also in developing the human capital behind that research.

## 5. China builds the robots

![Robots](../data_analysis/figures/05_robots.png)

The physical side of AI is not close. China installed **295,000** industrial robots in 2024, **8.6 times** the US and more than the rest of the world combined. Its share of global installations has grown from 21% in 2013 to 54%.

Yet the picture changes when we account for the size of each country's manufacturing workforce. Using revised IFR employment data for 2024, the US had 307 operational industrial robots per 10,000 manufacturing employees, compared with China's 166.

![Robot density](../data_analysis/figures/04_robot_density.png)

China dominates in the absolute scale of new installations, while the US leads in robot density.

Autonomous ride-hailing provides another perspective. In 2025, Waymo recorded approximately 15 million rides, compared with an estimated 11 million for Baidu's Apollo Go.

![Robotaxi deployment](../data_analysis/figures/04_robotaxis.png)

Both companies are expanding rapidly, but their performance illustrates why leadership in industrial automation does not necessarily translate into leadership across every application of AI.

## The scorecard

Put everything on one chart and the pattern is clear.

![Scorecard](../data_analysis/figures/06_scorecard.png)

**The US leads on everything that costs money:** compute, investment, data centers and startups. **China leads on volume:** papers, patents, robots and open models. And on the measure that matters most to users, model quality, the two are **nearly tied**: as of March 2026 the best US model led the best Chinese model by just 2.7% on the Arena leaderboard.

So is China catching up? On resources, no, and export controls may be widening that gap. On output, it already has in several areas. What makes the race remarkable is that China is getting near-frontier results while spending a small fraction of what the US spends.

---

### Methods and sources
- **Epoch AI, Notable AI Models** (data through April 2026). Models are assigned to the US or China only when built solely in that country; joint US-China models are excluded from the comparison.
- **Stanford HAI, AI Index Report 2026.** Every figure we used is listed with its page and figure number in `data/raw/ai_index_2026_us_china.csv`.
- **Hugging Face, State of Open Source AI (Spring 2026)** and MIT Technology Review (Feb 2026), for open-model download and derivative figures.
- **Limitations:** "notable" is Epoch's judgment and may undercount Chinese models with little English coverage; many recent models no longer disclose training compute; private investment totals exclude Chinese state funding.
- **[MacroPolo Global AI Talent Tracker 2.0](https://macropolo.org/interactive/digital-projects/the-global-ai-talent-tracker/)**, for AI researcher education and institutional affiliation in 2019 and 2022.
- **[International Federation of Robotics](https://ifr.org/)**, World Robotics reports and revised 2024 robot density statistics.
- **[Waymo](https://waymo.com/blog/)**, 2024 and 2025 annual reviews, for autonomous ride-hailing volumes.
- **Additional limitations:** Historical patent shares include approximations from published charts. The talent dataset samples NeurIPS researchers rather than the entire AI workforce. Robotaxi comparisons represent individual companies rather than national industries.

All code is in the `data_analysis/` folder.
