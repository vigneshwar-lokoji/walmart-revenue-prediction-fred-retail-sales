# Project Brief — YipitData AI Engineer Take-Home

## Project Description

This project evaluates whether publicly available FRED monthly retail sales data (series RSXFS) can serve as a leading indicator for predicting Walmart's quarterly revenue, compared against a naive baseline forecast. Using time-series analysis with proper out-of-sample evaluation, the goal is to determine if the retail sales signal adds real predictive value — by how much, under what conditions, and what risks or caveats a portfolio manager should be aware of before relying on it. The work involves data collection from FRED and SEC filings, careful temporal alignment to avoid look-ahead bias, expanding-window forecasting, and diagnostic analysis of when the signal works versus when it breaks down.

---

## The Customer's Question

> "Does the FRED monthly U.S. retail sales index (series RSXFS) predict Walmart's quarterly revenue better than a naive baseline? If yes, by how much and what should we worry about? If no, what evidence would change our minds?"

**Key terms:**
- **Leading indicator**: a signal that moves *before* the thing you care about
- **Naive baseline**: the simplest possible guess (e.g., same quarter last year)
- **FRED RSXFS**: monthly U.S. retail sales index published by the St. Louis Fed
- **Walmart revenue**: quarterly revenue from SEC filings (ticker WMT)
- **Time range**: 2010 through most recent available data

---

## What We Deliver

A zip file `firstname_lastname_yipitdata.zip` containing:

```
firstname_lastname_yipitdata/
├── analysis.ipynb        # Full analysis, runs end-to-end, well-commented
├── memo.md               # One-page memo for a non-technical portfolio manager
├── prompts.md            # All LLM prompts + sub-200-word reflection
└── data/
    ├── retail_sales_fred.csv
    └── walmart_revenue.csv
```

---

## The 4 Critical Pitfalls We Must Avoid

These are explicitly called out by the reviewers. Falling into any of these is a guaranteed rejection:

### Pitfall 1: No Baseline Comparison
An R² or MAPE number is meaningless without a baseline. We MUST build a naive forecast first and then prove the FRED signal beats it. If it doesn't beat it, we say so honestly.

### Pitfall 2: In-Sample Evaluation Only
We MUST NOT fit a model on all data and report fit statistics. We need out-of-sample evaluation using an expanding-window or rolling-window time-series split. No shuffled k-fold — this is time series.

### Pitfall 3: Look-Ahead Bias
Walmart reports Q3 revenue in mid-Q4. FRED data has its own release lag. We must respect actual publication dates. If a data point wasn't publicly available at the time of prediction, we cannot use it. Document assumptions about data availability clearly.

### Pitfall 4: No Explanatory Story
Even if the model works, we need to explain *why*. Is retail sales actually driving the prediction, or are both just correlated with general economic growth? Is the relationship stable or did it break during COVID?

---

## The 8 Phases

We do these one at a time. No skipping ahead.

### Phase 1: Environment Setup & Data Collection
- Set up project folder structure
- Pull FRED RSXFS monthly retail sales data (2010–present) via API
- Pull Walmart quarterly revenue (2010–present) via yfinance or SEC EDGAR
- Save as CSVs in data/ folder
- Sanity checks: shape, nulls, date ranges, data types
- **Done when:** Both CSVs exist, are clean, and cover the expected time range

### Phase 2: Data Exploration & Alignment
- Plot both time series to eyeball them
- Aggregate monthly retail sales to quarterly (decide: sum vs. mean vs. end-of-quarter — justify the choice)
- Research and document publication lags for both datasets (FRED release schedule, Walmart SEC filing dates)
- Align the two series on a common quarterly timeline
- Compute and plot year-over-year growth for both series
- Check for structural breaks (COVID, recessions, accounting standard changes like ASC 606)
- **Done when:** We have a clean merged dataframe with aligned quarterly observations, and we understand the lag structure

### Phase 3: Build the Naive Baseline
- Implement at least one naive baseline:
  - Seasonal naive: Q_revenue(t) = Q_revenue(t-4) (same quarter last year)
  - Seasonal naive with drift: add average YoY growth
- Compute out-of-sample forecast errors using expanding-window evaluation
- Choose error metric(s): MAPE, RMSE, MAE — justify the choice
- Record baseline performance numbers clearly — this is the bar to beat
- **Done when:** We have a documented baseline with out-of-sample error numbers

### Phase 4: Build the FRED Signal Model
- Test whether adding the FRED retail sales signal improves forecasts over the baseline
- Approaches to consider (pick 1-2, not all):
  - Linear regression: FRED quarterly growth → Walmart revenue growth
  - Augmented model: naive baseline + FRED signal as additional feature
  - Lagged model: does last quarter's FRED data predict this quarter's revenue (true leading indicator test)
- Use the SAME out-of-sample evaluation framework as Phase 3 (expanding window)
- Compare model errors directly against baseline errors
- Statistical significance: is the improvement real or within noise?
- **Done when:** We have a clear, comparable out-of-sample error number for the FRED model vs. baseline

### Phase 5: Diagnostics — When Does It Work and When Does It Break?
- Plot forecast errors over time for both baseline and FRED model
- Identify periods where the FRED signal helps vs. hurts
- Test stability: does the relationship hold across subperiods (pre-COVID, post-COVID, recession years)?
- Check for spurious correlation: is a third factor (GDP, consumer confidence) driving both?
- Residual analysis: are errors random or patterned?
- **Done when:** We can make a clear, falsifiable claim like "beats baseline by X% on MAPE, but only outside recession periods"

### Phase 6: Write the Memo
- One page, plain language, for a portfolio manager who took stats in college but hasn't done much since
- Structure: Question → Answer → Caveats → What would change our mind
- No jargon without explanation
- Include 1-2 key numbers and reference 1-2 figures from the notebook
- **Done when:** A non-data-scientist could read it and make an investment decision

### Phase 7: Compile the Prompt Log
- Gather all prompts from our conversation
- Write sub-200-word reflection covering:
  - What the LLM got right
  - Where I pushed back or corrected it
  - How I verified the output
- Include at least one example of catching an LLM mistake
- **Done when:** prompts.md is complete and honest

### Phase 8: Final Checks & Submission
- Restart kernel, run all cells top to bottom — zero errors
- Verify all file paths are relative (no absolute paths)
- Confirm folder structure matches the spec
- Reread memo for clarity and length
- Add requirements.txt if using non-standard packages
- Zip and name correctly
- **Done when:** The zip is ready to email

---

## What "Great" Looks Like

- A clear, falsifiable claim with a specific number
- Honest handling of the case where the signal doesn't work
- At least one insight they didn't already know (when the signal works vs. doesn't)
- Evidence in the prompt log that I caught an LLM mistake
- Clean notebook, clean memo, clean figures (1-2 good ones, not 10 mediocre ones)
- Demonstrates judgment, not just technical ability

---

## What Happens After Submission

A 60-minute Zoom call:
- First 30 min: I walk through my work
- Second 30 min: They challenge one decision I made

They want: calm technical reasoning under disagreement. Anchoring to a wrong answer = bad. Folding without resistance = bad. Updating cleanly when shown new evidence = great.

---

## Allowed Libraries

Standard: pandas, numpy, matplotlib, statsmodels, scikit-learn
Anything beyond these → add to requirements.txt

---

Now confirm you understand the project, the phased approach, and the instructions I gave you earlier. Ask any clarifying questions before we begin. Do NOT write any code yet.
---------------------------------------------------------
prompt -----2
---------------------------------------------------------

Good questions. Here are my decisions:

1. Walmart revenue source: I already have the CSV file provided with the brief. I won't be sharing the raw file with you — I'll describe the structure and what I need, and you help me write the code. The data has quarterly revenue figures for Walmart. The CSV doesn't include SEC filing dates, so for handling look-ahead bias in Phase 2, we'll document the assumption that Walmart's 10-Q filings typically lag quarter-end by 30–45 days.
2. FRED data: Same approach — I already have the CSV file. It contains monthly retail sales index values. I'll describe the structure when we get to each phase, and you help me write clean code for it.
3. End date: The CSVs cover whatever range was provided. During Phase 2, I'll inspect both date ranges myself and tell you the overlapping period. Don't hardcode any end dates — keep the code dynamic so the notebook stays reproducible.
4. Notebook structure: Single linear notebook covering Phases 1 through 5, with clear markdown section headers separating each phase. It should read top-to-bottom like a story: setup → exploration → baseline → model → diagnostics. Phase 6 (memo) and Phase 7 (prompt log) are separate files.
One more thing before we start: as I mentioned in the instructions, I won't be pasting full datasets or dataframes here. I'll describe what I'm working with, share specific snippets or errors when I need help, and you write the code patterns. I'll adapt and validate everything on my end. This way I stay hands-on with the data and you help me be efficient with the code.
Let's start Phase 1. Here's what I need: write me the initial notebook setup — imports, folder structure creation, and the code to load both CSVs with proper date parsing. The retail sales CSV has columns for date and value. The Walmart revenue CSV also has columns for date and value. Both date columns are in standard datetime format. After loading, include sanity checks: shape, dtypes, null counts, first/last few rows, and date range for both dataframes. Add clear comments explaining each step.

---------------------------------------------------------------
Prompt -3
---------------------------------------------------------------
Phase 1 is done. Everything runs clean. Here are the data details you asked about:
Walmart CSV:

* Date column contains fiscal quarter-end dates: Jan 31, Apr 30, Jul 31, Oct 31
* These are Walmart's fiscal quarters, NOT calendar quarters:
   * Q4: Nov 1 – Jan 31
   * Q1: Feb 1 – Apr 30
   * Q2: May 1 – Jul 31
   * Q3: Aug 1 – Oct 31
* Revenue values are in billions (USD)
FRED CSV:

* Date column is the 1st of every month (e.g., 2025-11-01 represents November 2025's total)
* Values are total U.S. retail and food services sales in millions (USD)
* Monthly frequency
Now let's start Phase 2: Data Exploration & Alignment. Here's what I need:

1. Plotting code for both raw time series on separate axes (different units — billions vs. millions, so don't put them on the same y-axis).
2. Fiscal-quarter aggregation for FRED data. This is critical — do NOT use standard `.resample("QE")` because that gives calendar quarters (Jan–Mar, Apr–Jun, etc.) which don't match Walmart's fiscal calendar. The FRED monthly data needs to be grouped into Walmart's fiscal quarters:
   * Nov + Dec + Jan → Walmart Q4 (mapped to Jan 31 quarter-end date)
   * Feb + Mar + Apr → Walmart Q1 (mapped to Apr 30 quarter-end date)
   * May + Jun + Jul → Walmart Q2 (mapped to Jul 31 quarter-end date)
   * Aug + Sep + Oct → Walmart Q3 (mapped to Oct 31 quarter-end date) Use sum as the aggregation method — we want total retail sales across the three months in each fiscal quarter, since Walmart's revenue is also a total for the quarter.
3. Year-over-year growth rates for both the aggregated FRED quarterly series and Walmart revenue. Use pct_change(4) since we're on quarterly frequency and want same-quarter-prior-year comparison.
4. A look-ahead bias note. Walmart's 10-Q filings are typically submitted 30–45 days after the fiscal quarter ends. FRED retail sales data is released about 2 weeks after the reference month. Document these lags as comments in the code — we'll use them to build the proper prediction timeline in later phases.
5. Structural break check. After plotting the YoY growth rates, visually flag any obvious breaks — particularly around COVID (2020 Q1–Q3) and any pre/post periods where the relationship between the two series visually shifts.
Trim both series to the overlapping date range after alignment. Give me the code in one block with clear section comments.

-----------------------------------------------------------------
prompt -4
-----------------------------------------------------------------

I forget to update an important detail in the previous instructions that the date in both data sets is in strings not a integers, for which i come across an error in  code cell of fiscal quarter aggregation, so make changes according to it, if needed in the following code cells too.
-----------------------------------------------------------------
Prompt -5
-----------------------------------------------------------------
Phase 2 is done. Everything looks correct — fiscal quarter alignment is clean, 64 overlapping quarters, YoY growth rates check out manually. I fixed the axis formatting on the raw time series plot.
Key observation from Phase 2: YoY growth correlation between the two series is 0.055 for the full period and only 0.264 excluding COVID. That's very weak. This tells us upfront that the FRED signal may not beat a naive baseline — and that's a valid finding. We don't force a positive result.
Now let's start Phase 3: Build the Naive Baseline.
Here's what I need:

1. Two naive baseline models:
   * Seasonal naive: forecast = same fiscal quarter last year's actual revenue. So the prediction for Q1 FY2017 is simply Q1 FY2016's actual revenue.
   * Seasonal naive with drift: forecast = same quarter last year + average YoY dollar growth computed from all available training history up to that point. The drift term should be expanding — not computed from the full dataset, which would leak future information.
2. Expanding-window out-of-sample evaluation:
   * Start training window at the first point where we have enough history to make a forecast (after 4 quarters of YoY data exist).
   * At each step: use only data available up to that point to generate the forecast for the next quarter. Then record the actual vs. predicted.
   * Slide forward one quarter. Repeat until the end of the dataset.
   * Collect all out-of-sample forecast errors.
3. Error metrics — compute all three, we'll decide which to lead with:
   * MAPE (Mean Absolute Percentage Error) — interpretable for the memo audience
   * RMSE (Root Mean Squared Error) — penalizes large misses
   * MAE (Mean Absolute Error) — in dollar terms
4. Output I want to see:
   * A clean print of MAPE, RMSE, MAE for both baselines
   * A plot showing actual Walmart revenue vs. both baseline forecasts over time (out-of-sample predictions only, not fitted values)
   * A plot of forecast errors over time for both baselines — this becomes the benchmark visual for Phase 4
5. Important constraints:
   * No future data leakage. The drift calculation at each step must use only data up to that point.
   * The first few out-of-sample predictions will start around 2012 or 2013 depending on how much warm-up history we need. Document when the out-of-sample window begins and why.
   * Comment clearly which data the model "knows" vs. "predicts" at each step.
Give me the code in one block with section comments. After the code, tell me what out-of-sample MAPE range you'd consider "hard to beat" for a quarterly revenue forecast like this — I want context for interpreting the baseline numbers.

------------------------------------------------------------------
Prompt - 6
------------------------------------------------------------------
Phase 3 is done. Baseline numbers are locked:

* Seasonal Naive: 3.32% MAPE
* Seasonal Naive + Drift: 2.35% MAPE
* 56 out-of-sample quarters, starting 2012-04-30
The drift baseline at 2.35% MAPE is our bar to beat. Given the weak correlation from Phase 2 (0.055 full, 0.264 ex-COVID), I'm not expecting the FRED signal to dramatically outperform. If it doesn't beat the baseline, that's a valid finding — we report it honestly.
Now let's start Phase 4: Build the FRED Signal Model.
Here's what I need — three approaches, same expanding-window evaluation framework as Phase 3:

1. Standalone FRED regression:
   * Simple OLS: use FRED quarterly YoY retail sales growth to predict Walmart YoY revenue growth
   * At each expanding window step: fit OLS on training data, predict next quarter's YoY growth, convert back to a revenue dollar forecast
   * This is the weakest test but we include it as a reference point
2. Augmented model (this is the main one):
   * Use the seasonal naive + drift forecast as a base, then add FRED YoY retail sales growth as an additional feature to explain the drift model's residual error
   * In other words: can FRED tell us where the baseline will be wrong?
   * Same expanding-window OLS at each step — train on residuals up to time t, predict residual at t+1, adjust the drift forecast
3. Lagged FRED model:
   * Instead of same-quarter FRED data, use previous quarter's FRED YoY growth to predict this quarter's Walmart revenue
   * This is the true "leading indicator" test — it uses only information that would genuinely be available before Walmart reports
   * Test both standalone and augmented versions with the 1-quarter lag
For all three approaches:

* Use the exact same expanding-window out-of-sample framework from Phase 3
* Compute MAPE, MAE, RMSE — same metrics so we can compare directly
* No shuffled cross-validation — this is time series
Output I want:

* A comparison table: all models side by side (Seasonal Naive, Drift, Standalone FRED, Augmented, Lagged Standalone, Lagged Augmented) with MAPE, MAE, RMSE
* A plot overlaying actual revenue vs. the best-performing FRED model vs. the drift baseline — so we can visually see if there's any improvement
* A plot of forecast errors over time: drift baseline errors vs. best FRED model errors side by side — to see if the FRED model helps in specific periods even if overall MAPE is similar
* Diebold-Mariano test or similar: is the difference between drift baseline and best FRED model statistically significant? With 56 observations, I suspect it won't be — report the p-value honestly
After the code, tell me: given the results, what's your honest assessment of whether the FRED signal adds value? I want your reasoning, not just a yes/no.

-----------------------------------------------------------------
Prompt - 7
-----------------------------------------------------------------
Two things before we move on.

**Phase 4 fixes needed:**

1. The forecast comparison plot and error plot should use the **lagged** model as the primary FRED comparison, not the contemporaneous one. The customer's question is about a "leading indicator" — that means information available *before* Walmart reports. The contemporaneous model uses same-quarter data, which defeats the purpose. Keep the contemporaneous results in the comparison table for completeness, but the visual story should center on the lagged model vs. drift baseline. Update both plots accordingly.

2. Add a short markdown cell after the comparison table that explicitly states: "The contemporaneous FRED model (2.13% MAPE) shows modest improvement but requires same-quarter data, making it impractical as a leading indicator. The lagged model (2.33% MAPE), which uses only prior-quarter data available before Walmart reports, shows no meaningful improvement over the drift baseline (2.35% MAPE). The Diebold-Mariano test confirms this difference is not statistically significant (p=0.49)." This is for the reviewer reading the notebook — they shouldn't have to figure this out themselves.

Now let's start Phase 5: Diagnostics — When Does It Work and When Does It Break?

The overall finding from Phase 4 is clear: the FRED signal doesn't meaningfully beat the baseline. Phase 5's job is to explain *why* and identify *under what conditions* the answer might be different. Here's what I need:

1. **Subperiod analysis:**
   - Split the out-of-sample period into three windows: pre-COVID (2012–2019), COVID (2020–2021), post-COVID (2022–2026)
   - Compute MAPE for both drift baseline and lagged FRED model within each subperiod
   - Does the FRED signal help in any specific regime even if it fails overall?

2. **Quarter-specific analysis:**
   - Compute MAPE by fiscal quarter (Q1, Q2, Q3, Q4) for both drift baseline and lagged FRED model
   - Is the FRED signal more useful for specific quarters — e.g., Q4 holiday season where retail spending swings more?

3. **Rolling correlation:**
   - Plot a 12-quarter rolling correlation between Walmart YoY growth and FRED YoY growth
   - This shows whether the relationship is stable, strengthening, or weakening over time
   - If it's trending toward zero, that's evidence the signal is becoming less useful as Walmart's business mix changes (more e-commerce, more grocery, more international)

4. **Spurious correlation check:**
   - The concern: both Walmart revenue and FRED retail sales grow over time because the economy grows. The YoY transformation partially removes this, but they could still be correlated through a common factor (GDP, inflation, consumer confidence) without FRED *causing* any predictive relationship
   - Plot a scatter of FRED YoY growth vs. Walmart YoY growth with a regression line, coloring dots by time period (pre-COVID, COVID, post-COVID). This makes it visually obvious whether any apparent relationship is driven by a few COVID outliers or is consistent across periods

5. **Residual analysis on the lagged FRED model:**
   - Plot residuals over time — are they random or do they show autocorrelation?
   - If residuals are autocorrelated, the model is missing a systematic pattern and the OLS standard errors are unreliable
   - A quick Durbin-Watson or Ljung-Box test would confirm

6. **"What would change our mind" analysis:**
   - This is for the memo. Based on everything we've seen, write a markdown summary cell listing the specific conditions under which the FRED signal *might* become useful:
     - A more targeted retail subsector index (e.g., NAICS 452 general merchandise) instead of total RSXFS
     - Higher frequency data (weekly instead of monthly)
     - Combining FRED with other signals (consumer confidence, credit card spending data)
     - A different retailer whose revenue is more tightly coupled to total U.S. retail (e.g., a pure-play brick-and-mortar retailer without Walmart's grocery/international diversification)

Keep figures to 3-4 maximum. Each one should tell a distinct part of the story. Give me the code in one block with clear section comments.

-----------------------------------------------------------------
Prompt -8
-----------------------------------------------------------------

Phase 5 is done. The diagnostic story is clear and strong. Now let's start Phase 6: Write the Memo.
I need a `memo.md` file. Here are my requirements:
Audience: A portfolio manager who took stats in college but hasn't touched it much since. No jargon without immediate plain-language explanation. No code. No formulas.
Length: One page. If printed, it should fit on a single sheet. That means roughly 400–600 words. Do not exceed this.
Structure — use these four sections with clear headers:

1. The Question
   * What were we asked to evaluate? Frame it in business terms, not technical ones.
   * One short paragraph.
2. The Answer
   * Lead with the bottom line: No, the FRED retail sales index does not reliably predict Walmart's quarterly revenue better than a simple baseline under current conditions.
   * Give the key numbers: drift baseline MAPE of 2.35%, best lagged FRED model at 2.32%, difference not statistically significant (p=0.49).
   * Mention the pre-COVID finding: the signal did work historically (MAPE improvement from 1.97% to 1.56% during 2012–2019), but the relationship structurally broke during COVID and has not recovered.
   * Keep it to two short paragraphs maximum.
3. What Should Worry You
   * The rolling correlation between FRED retail sales growth and Walmart revenue growth was strong (0.7–0.9) pre-COVID but collapsed to near zero post-COVID
   * The signal actively hurts during economic disruptions — during COVID the FRED model's error was 1.39 percentage points worse than the simple baseline
   * Walmart's business mix has shifted: more grocery, more e-commerce, more international revenue — making broad U.S. retail sales a weaker proxy than it used to be
   * Residuals show autocorrelation, meaning the model misses systematic patterns
   * Small sample size (56 quarters) limits our statistical power to detect small improvements
   * Keep this to bullet-style short sentences or a tight paragraph. Don't over-explain.
4. What Would Change Our Mind
   * A more targeted retail subsector index (e.g., NAICS 452 — general merchandise stores) instead of total RSXFS, which includes gas stations, auto dealers, restaurants that have nothing to do with Walmart
   * Higher-frequency data (weekly retail indicators) that could capture within-quarter momentum
   * Combining FRED with other signals — credit card transaction data, consumer confidence, or Walmart-specific foot traffic data
   * If the rolling correlation recovers above 0.5 for a sustained period (4+ quarters), the signal may regain predictive value and should be re-evaluated
   * A different retailer whose revenue is more tightly coupled to total U.S. retail — Walmart's diversification makes it a harder target for this specific signal
Tone: Confident, direct, honest. Don't hedge excessively or use academic qualifiers. Say "the signal does not beat the baseline" not "the signal may not necessarily outperform the baseline in all cases." The portfolio manager wants a clear recommendation, not a dissertation.
References: Mention "see Figure X in the analysis notebook" for the rolling correlation chart and the subperiod MAPE comparison. Don't embed images — just reference them.
Give me the complete memo.md content ready to save as a file.


-----------------------------------------------------------------
Prompt - 9
-----------------------------------------------------------------

