# Hormuz Disruption Analysis: Chokepoint Traffic, Substitution & Cost
Analyzed how the 2026 Strait of Hormuz closure cut tanker traffic by ~90%, triggered a temporary shift to alternate routes, and spread into higher oil prices and lower cargo volumes across major global chokepoints.

## Tools 
- Python (pandas, matplotlib) in Google Colab
- SQL (DuckDB): CTEs, window functions, conditional aggregation
- Tableau Public: parameters, parameter actions, calculated fields, maps

## Data

| Dataset | Original source | Obtained from | Notes |
|---|---|---|---|
| Daily chokepoint transits & estimated tonnage (28 chokepoints) | [IMF PortWatch](https://portwatch.imf.org) (AIS satellite vessel tracking) | [Kaggle: Global Supply Chain Monitor: Ports & Chokepoints](https://www.kaggle.com/datasets/danielaijdkx/global-supply-chain-monitor-ports-chokepoints) | Data through Dec 20, 2026 |
| Global Supply Chain Pressure Index (GSCPI) | Federal Reserve Bank of New York | Same Kaggle dataset | Monthly |
| Brent crude front-month futures (daily close) | ICE Futures Europe | [MarketWatch](https://www.marketwatch.com/investing/future/brn00/download-data?startDate=12/24/2025&endDate=12/24/2026&countryCode=uk) | 1 year data Dec 24, 2025 - Dec 24, 2026 |
| Container freight rates (referenced only) | Drewry World Container Index | [Drewry's interactive chart, accessed Dec 28, 2026](https://www.drewry.co.uk/supply-chain-advisors/world-container-index-assessed-by-drewry) | Approximate values cited in text |

## Dashboard
[View on Tableau Public](https://public.tableau.com/app/profile/eric.escalera.lua/viz/HormuzDisruptionAnalysis/Dashboard)
[<img width="100%" alt="Hormuz Disruption Analysis dashboard" src="https://github.com/user-attachments/assets/4cf765f9-db9c-480a-8a0a-b1efde6ae9f8" />](https://public.tableau.com/app/profile/eric.escalera.lua/viz/HormuzDisruptionAnalysis/Dashboard)

## Background
The Strait of Hormuz is the world's most important oil chokepoint. In 2024, about 20 million barrels per day of oil passed through it, roughly 20% of global petroleum consumption and more than a quarter of seaborne oil trade. Only Saudi Arabia and the UAE have pipelines that bypass the strait, with an estimated ~2.6M b/d of available capacity, so about 87% of Hormuz oil has no alternate route (my calculation from [EIA figures](https://www.eia.gov/todayinenergy/detail.php?id=65504)). Around 84% of the crude passing through the strait in 2024 went to Asian markets, led by China, India, Japan, and South Korea.

The 2026 conflict began on **Feb 28, 2026**. A short-lived April ceasefire was followed by a U.S. naval blockade of Iranian ports from **Apr 13**. The Islamabad Memorandum, signed **Jun 17**, reopened the strait to limited traffic, but it collapsed on **Jul 8**, and the blockade returned on **Jul 14** ([hormuz.now timeline](https://hormuz.now/timeline), [CFR](https://www.cfr.org/articles/strait-hormuz-us-iran-maritime-flash-point)).

**Questions:**
1. How severe and persistent was the disruption at Hormuz?
2. Did shipping shift to alternate routes, and did those routes replace the lost supply?
3. Which regions absorbed the loss?
4. What did it cost, in oil prices, supply chain pressure, and freight rates?
5. Did the disruption spread beyond oil into broader trade?

## Method
- **Baseline:** 2026 compared to the same calendar weeks of 2025, which avoids seasonality (e.g., Arctic routes) and earlier disruptions (COVID, the 2023–24 Red Sea crisis).
- **Phases:** pre-war (weeks 1–8), early war (10–24), June ceasefire (25–28), late war (29–51, beginning with the blockade's return on Jul 14). Week 9 is excluded from traffic phases because it contains both pre-war and war days.
- **Pre-war adjustment (difference-in-differences):** each chokepoint's 2026 vs. 2025 gap in the pre-war weeks is subtracted from its war-period gap, separating the war's effect from trends already underway.
- **Counts vs. tonnage:** transit counts treat every ship equally; PortWatch's estimated tonnage (payload utilization × deadweight tonnage, inferred from AIS draft) shows how much was actually carried.
- **Cost measures:** weekly Brent averages against the pre-war level; the NY Fed's monthly **Global Supply Chain Pressure Index (GSCPI)**, which combines shipping costs (e.g., Baltic Dry Index, container rates, airfreight) with manufacturing survey data (delivery times, backlogs, inventories) and is measured in standard deviations from its historical average (0 = normal); and Drewry container rates as a reference.
- **Brent week 9:** counted as pre-war, since its trading days (Feb 23–27) all fall before the war began.
  
## Key Findings
<p align="center">
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/ad97ef8f-31a5-4d3c-8d6a-6940641ef557" />
</p>

1. **Hormuz closure was near-total and persistent.** Tanker transits fell ~87% (≈48 fewer per day) and tanker tonnage ~90%, with cargo traffic down a similar 85–90%. Traffic briefly returned during the June ceasefire (~30% of normal tonnage) but has not recovered since it collapsed.
2. **Substitute routes surged briefly and replaced only a small share.** Yucatan, Cape of Good Hope, and Panama tanker traffic rose in the early war (at most ≈+12 tankers/day combined vs. ≈48 lost at Hormuz) but returned close to 2025 levels by the late war. The Cape surge was mostly in ship counts (+26%) rather than oil carried (+8%), and the data did not support large-scale rerouting of Saudi oil via the Red Sea.
<p align="center">
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/8375b112-cb26-4e15-8c66-cfc4dbf27cba" />
</p>

3. **Asia absorbed the supply loss.** Malacca Strait tanker transits stayed ~15–17 per day below adjusted 2025 levels all year (~20%), while tanker tonnage fell 31–37%, meaning the largest, fully loaded tankers carrying Gulf crude to Asia were disproportionately lost.
<p align="center">
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/3d663724-d368-4626-b6d0-997b43dfc182" />
</p>

4. **Oil prices tracked access to the strait.** Brent averaged ~50% above its pre-war level in the early war, eased to ~14% during the June ceasefire, and rose to ~44% in the late war (peak ~$111/bbl), though prices were already rising before the war.
<p align="center">
<img width="50%" src="https://github.com/user-attachments/assets/da1840f2-e8c4-4fd8-b28e-483185bcff55" />
</p>

5. **Global supply chain pressure rose sharply and stayed elevated.** The NY Fed's GSCPI held within about ±0.35 standard deviations of its historical average through most of 2025, rose to ~+0.5 by December 2025, then nearly tripled to ~+1.7 by April 2026. It eased to just under +1 during the June ceasefire and has stayed between +1 and +1.5 since, with a slight downward trend. The war compounded pressure that was already building, rather than causing it alone. For reference, the index peaked above +4 during COVID.

6. **The disruption spread to non-oil trade in the late war.** Cargo tonnage fell 16–23% on major routes (Malacca, Cape of Good Hope, Panama, Bab el-Mandeb) in the second half of 2026, while container freight rates roughly doubled from mid-May onward (Drewry WCI). This is consistent with higher shipping costs reducing trade, though other 2026 factors may also contribute.

## Disruption Playbook: What a Supply Chain Team Should Watch
| Signal | What it means | Response |
|---|---|---|
| Chokepoint traffic drops more than 25% below adjusted baseline | Disruption underway | Map supplier and lane exposure to that chokepoint |
| Alternate routes rise, but tonnage rises less than ship counts | Rerouting is partial; supply is not fully replaced | Do not assume lead times will normalize; plan for loss, not just delay |
| Oil prices spike and ease with access to the strait | Energy and input costs follow the conflict | Review energy-linked contracts and surcharges |
| Container freight rates climb weeks later and stay high | Delayed cost pass-through to all shipped goods | Expect higher landed costs on non-oil inputs; revisit budgets and reorder points |
| Cargo tonnage falls on routes far from the chokepoint | The shock is spreading into broader trade | Increase safety stock for affected inputs; qualify secondary suppliers |
| GSCPI stays above +1 for several months | Delays and cost pressure are broad, not limited to one route | Monitor supplier on-time delivery across all regions; build lead-time buffers into reorder points |

## Limitations
- **AIS gaps:** ships that switch off their transponders (common in conflict zones) aren't counted, so measured drops at Hormuz may overstate the true decline.
- **Estimated tonnage:** capacity is PortWatch's model estimate from AIS draft data, not measured cargo weight.
- **Baseline:** Hormuz traffic was already declining in late 2025 (PortWatch averaged ~55 transits/day in Dec 2025 vs. a pre-crisis average of ~85), so the 2025 baseline is lower than normal in its final weeks, which makes the late-war effect look smaller than it was. The pre-war adjustment also assumes pre-war gaps would have continued without the war.
- **Double counting:** one ship can pass several chokepoints (e.g., Yucatan and Panama), so gains across routes can't simply be added together.
- **Correlation, not causation:** price and cargo trends coincide with the war, but other 2026 factors also contributed (e.g., the IEA's record 426M-barrel emergency oil stock release in March likely dampened Brent prices).
- **Status thresholds** on the dashboard (±10%, −25%) are judgment-based cutoffs.
- **GSCPI is monthly, global, and revised:** it can't show week-level reactions or single out the war's effect, and past readings can change as underlying data is revised.

## Improvements
- Compare weekly freight rate indices to cargo tonnage to separate cost-driven from demand-driven declines
- Country-level exposure: Gulf exporters with pipeline bypasses (Saudi Arabia, UAE) vs. without (Kuwait, Iraq, Qatar)
- Comparative case study with the 2023–24 Red Sea attacks and Panama Canal drought
- Automated weekly refresh pulling directly from the IMF PortWatch API

## Notebook
- [View the analysis notebook in Google Colab](https://colab.research.google.com/drive/1C4shdiDIhVQuPpuFFh5VXS8Hbb9uD2oy?usp=sharing)
- A copy ([`Hormuz_Disruption_Analysis.ipynb`](https://github.com/erice65/hormuz-disruption-analysis/blob/main/python/Hormuz_Disruption_Analysis.ipynb)) is also included in this repository.

## Reproducing
1. Download the Kaggle dataset (link above) into a `data/` folder.
2. Download Brent front-month futures (BRN00) from MarketWatch for Dec 2025 – Dec 2026 and save as `data/FUTURE_UK_IFEU_BRN00.csv`.
3. Update the file paths in the notebook's import cell and run all cells.

*Raw data files are not included in this repository: the Kaggle dataset's license is listed as "Other" without further terms, and MarketWatch data is for personal use.*
