# Does FRED Retail Sales Data Predict Walmart's Revenue?

## The Question

We evaluated whether the U.S. Census Bureau's monthly retail sales index (FRED series RSXFS) — a publicly available measure of total American retail and food services spending — can predict Walmart's quarterly revenue better than a simple seasonal trend model. If it can, a portfolio manager could use it to anticipate Walmart's earnings roughly 2–4 weeks before the company reports. We tested this using 15 years of data (2010–2025) with proper out-of-sample evaluation to avoid overfitting.

## The Answer

**No.** Under current conditions, the FRED retail sales index does not reliably predict Walmart's quarterly revenue better than a simple baseline. Our baseline model — last year's same-quarter revenue plus an average growth trend — achieves a 2.35% mean absolute percentage error (MAPE), meaning it's typically off by about $3.5 billion on a ~$160 billion quarter. The best FRED-based model that uses only prior-quarter data (the only version that qualifies as a true leading indicator) achieves 2.33% MAPE — a 0.02 percentage point improvement that is statistically indistinguishable from noise (Diebold-Mariano test, p = 0.49).

There is a historical footnote worth noting: during the pre-COVID period (2012–2019), the FRED signal did improve forecasts meaningfully, reducing MAPE from 1.97% to 1.56%. But this relationship structurally broke during the pandemic and has not recovered. Relying on a signal that worked before 2020 but doesn't work now would be a mistake.

## What Should Worry You

- **The signal broke and hasn't come back.** The rolling correlation between FRED retail sales growth and Walmart revenue growth was strong (0.7–0.9) before COVID but collapsed to near zero afterward. See Figure 1 in the analysis notebook.
- **It actively hurts during disruptions.** During the COVID period (2020–2021), the FRED model's error was 1.39 percentage points *worse* than the simple baseline. Adding this signal during volatile periods amplifies mistakes rather than reducing them. See Figure 2 (subperiod MAPE comparison) in the notebook.
- **Walmart has outgrown the index.** Walmart's revenue is now driven by grocery (~60% of U.S. sales), e-commerce, and international operations. The RSXFS index covers everything from gas stations to auto dealers to restaurants — categories with little connection to Walmart's actual business. The broad index was a reasonable proxy a decade ago; it isn't anymore.
- **Model residuals are autocorrelated**, meaning the FRED model systematically misses patterns rather than making random errors. This further undermines confidence in the signal.
- **Limited statistical power.** With only 56 quarterly observations, we cannot rule out that a small real improvement exists but is too small to detect. However, an improvement too small to detect in 15 years of data is also too small to trade on.

## What Would Change Our Mind

- **A narrower retail index.** NAICS 452 (general merchandise stores) or NAICS 445 (grocery stores) would track Walmart's actual revenue drivers far more closely than total RSXFS.
- **Higher-frequency data.** Weekly retail indicators or credit/debit card transaction data would provide more observations and capture within-quarter momentum that monthly data misses.
- **Combining signals.** FRED retail sales alone explains almost none of Walmart's quarter-to-quarter variation. Pairing it with consumer confidence, CPI components, or Walmart-specific foot traffic data might capture what a single index cannot.
- **A recovery in the correlation.** If the rolling correlation between FRED and Walmart YoY growth sustains above 0.5 for four or more consecutive quarters, the signal may have regained relevance and should be re-tested.
- **A different retailer.** A pure-play U.S. brick-and-mortar retailer with less grocery, international, and e-commerce exposure (e.g., Target, Dollar General) would be a better candidate for this specific signal.
