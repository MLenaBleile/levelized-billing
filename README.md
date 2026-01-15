# Levelized vs Raw Utility Billing: A Variance Analysis

Does "budget billing" actually reduce financial risk? I did the math.

## TL;DR

**No.** Total variance is mathematically identical between raw and levelized billing. This is an algebraic necessity, not a coincidence. Levelized billing doesn't reduce risk—it just moves it from monthly payments to a settlement at move-out.

## The Problem

Many utility companies offer "levelized billing" where you pay a fixed amount each month (based on your 12-month average) instead of variable bills. At move-out, you settle up: if you used more than you paid, you owe the difference; if less, you get a refund.

**Question:** Does this actually reduce variance/risk?

## The Answer

Let:
- $Y_t$ = actual bill in month $t$
- $L$ = levelized payment = (1/12) × Σ Y_t  
- $S$ = settlement = (actual usage) − (what you paid)

Your total cost under levelized billing is:

$$C_{\text{levelized}} = 6L + S = 6L + (C_{\text{raw}} - 6L) = C_{\text{raw}}$$

This isn't an approximation. The coefficient vectors are literally identical:

```python
a_raw       = [1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0]
a_levelized = [1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0]  # = 6×a_L + a_S
```

Therefore: **Var(C_levelized) = Var(C_raw)** for any covariance structure.

## What IS Different

The variance is distributed differently across time:

| Billing Type | Monthly Payments | Settlement |
|--------------|-----------------|------------|
| Raw | Moderate variance each month | N/A |
| Levelized | Zero variance (fixed $L$) | All variance here |

Interestingly, levelized billing has **lower** single-payment tail risk. Your worst-case settlement is smaller than your worst-case winter heating bill.

## Usage

```bash
pip install numpy pandas scipy matplotlib
python levelized_billing_analysis.py
```

## Example Output

```
LEVELIZED VS RAW BILLING: VARIANCE ANALYSIS
======================================================================

1. EXPECTED MONTHLY BILLS
----------------------------------------
   Jan: $ 109.23  (SD: $13.24)
   Feb: $ 101.52  (SD: $13.24)
   ...

2. VARIANCE ANALYSIS (ρ = 0.5)
----------------------------------------
   Expected settlement: $8.20

   Raw billing:
      SD(total): $38.42

   Levelized billing:
      SD(L): $4.34
      SD(S): $23.79
      SD(total): $38.42

   Variance ratio: 1.000000
```

## Key Findings

1. **Total variance is identical** — algebraically, not approximately
2. **Monthly variance is reduced to zero** under levelized billing (this is real)
3. **Settlement variance is high** — SD ≈ $24 for a 6-month lease
4. **Tail risk is actually lower** under levelized billing
5. **The choice is about preferences**, not optimization

## Files

- `levelized_billing_analysis.py` — Main analysis script
- `billing_analysis.png` — Output visualization

## Context

This analysis uses:
- Knoxville, TN climate normals (NOAA 1991-2020)
- KUB (Knoxville Utilities Board) 2024 rate structure
- AR(1) correlation model for monthly weather dependence
- 6-month lease (January–June)

Adjust the `BillingConfig` class for your own situation.

## License

MIT

## Author

MaryLena Bleile 
*Created using Claude (API, Opus 4.5)*
