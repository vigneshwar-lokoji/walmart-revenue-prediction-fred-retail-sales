# Walmart Revenue Prediction Using FRED Retail Sales Data

Evaluating whether the FRED monthly U.S. retail sales index (RSXFS) can serve as a leading indicator for predicting Walmart's quarterly revenue — and whether a portfolio manager could use it to anticipate earnings before the company reports.

## Key Finding

**No.** The FRED retail sales index does not reliably predict Walmart's quarterly revenue better than a simple seasonal trend baseline. The best lagged model (which uses only prior-quarter data genuinely available before Walmart reports) achieves 2.33% MAPE vs. the drift baseline's 2.35% MAPE — a difference that is statistically indistinguishable from noise (Diebold-Mariano test, p = 0.49).

There is a historical footnote: during the pre-COVID period (2012-2019), the FRED signal did improve forecasts meaningfully (MAPE from 1.97% to 1.56%). But this relationship structurally broke during the pandemic and has not recovered.

## Methodology

- **Data:** 15 years of quarterly data (2010-2026), 64 overlapping fiscal quarters
- **Baseline:** Seasonal naive with expanding drift (2.35% MAPE over 56 out-of-sample quarters)
- **Signal models:** Standalone OLS, augmented (drift + FRED residual correction), and lagged variants — all evaluated with expanding-window out-of-sample forecasting
- **Temporal alignment:** FRED monthly data aggregated to Walmart's fiscal quarter calendar (Nov-Jan, Feb-Apr, May-Jul, Aug-Oct), not standard calendar quarters
- **Look-ahead bias prevention:** Lagged model uses only prior-quarter FRED data available before Walmart's 10-Q filing
- **Statistical testing:** Diebold-Mariano test for equal predictive accuracy

## Why the Signal Breaks

1. **Rolling correlation collapse** — Walmart-FRED YoY growth correlation was 0.7-0.9 pre-COVID, now near zero
2. **Business mix shift** — Walmart's revenue is driven by grocery (~60%), e-commerce, and international operations, none of which track broad U.S. retail closely
3. **Signal hurts during disruptions** — During COVID, the FRED model's error was 1.39 percentage points worse than the baseline
4. **Weak within-period correlations** — Any apparent overall relationship is largely driven by shared COVID-era volatility

## Project Structure

```
├── analysis.ipynb          # Full analysis notebook (Phases 1-5), runs end-to-end
├── memo.md                 # One-page memo for a non-technical portfolio manager
├── Prompts.md              # All LLM prompts used during development
├── reflection.md           # Sub-200-word reflection on LLM usage
├── walmart_revenue.csv     # Walmart quarterly revenue from SEC filings
├── retail_sales_fred.csv   # FRED RSXFS monthly retail sales index
└── README.md
```

## How to Run

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib statsmodels scikit-learn jupyter
jupyter notebook analysis.ipynb
```

The notebook runs end-to-end with no manual intervention. All file paths are relative.

## What Would Change the Conclusion

- A narrower retail subsector index (NAICS 452 general merchandise or NAICS 445 grocery) instead of total RSXFS
- Higher-frequency data (weekly retail indicators or credit/debit card transaction data)
- Combining FRED with other signals (consumer confidence, CPI components, foot traffic data)
- A different retailer more tightly coupled to total U.S. retail (e.g., Target, Dollar General)
- A sustained recovery in the rolling correlation above 0.5 for 4+ consecutive quarters
