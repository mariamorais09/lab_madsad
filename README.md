# Online Shoppers Purchasing Intention - Logistic Regression (Group 7)

## Run order
1. Place `online_shoppers_intention.csv` in this folder.
2. Run the notebook top to bottom (Cells 1-14). The official sample is drawn ONCE with
   `df.sample(n=150, random_state=7)` and saved to `sample_group7.csv`; later runs only read it.
3. Outputs (tables, figures, report_numbers.json) go to `outputs/`.

## Files
- `sample_group7.csv`: official sample (150 rows). `sample_group7_processed.csv`: with log transforms and dummies.
- `requirements.txt`: library versions. Python 3.11.13.

## Decisions fixed a priori
- Response: Revenue (1 = purchase). Month_peak = Oct/Nov (reference: other months); Returning_Visitor = 1
  (reference: New + Other, since "Other" has 2 sessions and no purchases).
- log(1+x) on skewed variables; BounceRates dropped (r = 0.94 with ExitRates, VIF > 10).
- Parameter budget from EPV; backward elimination by LRT (alpha = 0.10); final model chosen with AIC/BIC.
- Influence thresholds: Cook > 4/n, leverage > 2k/n, |DFBETAS| > 2/sqrt(n), |std dev resid| > 2.
- Random seed 7 for CV, bootstrap and sampling.
