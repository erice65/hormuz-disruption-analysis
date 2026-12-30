# Hormuz Disruption Analysis: Chokepoint Traffic, Substitution & Cost
Analyzed how the 2026 Strait of Hormuz closure cut tanker traffic by ~90%, triggering a temporary shift to alternate routes, and spread into higher oil prices and lower cargo volumes across major global chokepoints.

## Tools 
- Python
- SQL (DuckDB-Python)
- Tableau

## Data

| Dataset | Original source | Obtained from | Notes |
|---|---|---|---|
| Daily chokepoint transits & estimated tonnage (28 chokepoints) | [IMF PortWatch](https://portwatch.imf.org) (AIS satellite vessel tracking) | [Kaggle: Global Supply Chain Monitor: Ports & Chokepoints](https://www.kaggle.com/datasets/danielaijdkx/global-supply-chain-monitor-ports-chokepoints) | Data through Dec 20, 2026 |
| Global Supply Chain Pressure Index (GSCPI) | Federal Reserve Bank of New York | Same Kaggle dataset | Monthly |
| Brent crude front-month futures (daily close) | ICE Futures Europe | [MarketWatch](https://www.marketwatch.com/investing/future/brn00/download-data?startDate=12/24/2025&endDate=12/24/2026&countryCode=uk) | 1 year data Dec 24, 2025 - Dec 24, 2026 |
| Container freight rates (referenced only) | Drewry World Container Index | [Drewry's interactive chart, accessed Dec 28, 2026](https://www.drewry.co.uk/supply-chain-advisors/world-container-index-assessed-by-drewry) | Approximate values cited in text |

## Dashboard
[View on Tableau Public](https://public.tableau.com/views/HormuzDisruptionAnalysis/Dashboard?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
[<img width="2880" height="1726" alt="dashboard" src="https://github.com/user-attachments/assets/4cf765f9-db9c-480a-8a0a-b1efde6ae9f8" />](https://public.tableau.com/app/profile/eric.escalera.lua/viz/HormuzDisruptionAnalysis/Dashboard?publish=yes)
