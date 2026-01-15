# The Math Behind "Budget Billing": A Case Study in Variance Reallocation

*Marylena Bleile*
*Created in Python with Claude (API version)*

## The Setup

Suppose I'm moving to Knoxville, Tennessee for a 6-month position (January–June). The local utility company, Knoxville Utilities Board (KUB), offers two billing options:

1. **Raw billing**: Pay for actual usage each month
2. **Levelized billing**: Pay a fixed amount L each month (the rolling 12-month average), then settle up at move-out

The marketing pitch for levelized billing is "predictable payments" and "no seasonal surprises." But what's actually happening to the variance? Does smoothing reduce risk, or just move it around?

I decided to find out.

## The Model

### Climate Data

Knoxville has hot summers and cold winters. Using NOAA 1991–2020 climate normals, I computed heating degree days (HDD) and cooling degree days (CDD) for each month:

| Month | Avg Temp (°F) | HDD | CDD |
|-------|---------------|-----|-----|
| Jan   | 39.0 | 780 | 0 |
| Feb   | 43.0 | 660 | 0 |
| Mar   | 50.5 | 435 | 0 |
| Apr   | 59.5 | 165 | 0 |
| May   | 68.0 | 0 | 90 |
| Jun   | 75.5 | 0 | 315 |
| Jul   | 78.5 | 0 | 405 |
| Aug   | 78.0 | 0 | 390 |
| Sep   | 72.0 | 0 | 210 |
| Oct   | 60.5 | 135 | 0 |
| Nov   | 49.0 | 480 | 0 |
| Dec   | 42.0 | 690 | 0 |

### Usage Model

For a 1-bedroom apartment (~650 sq ft), I modeled monthly electricity usage as:

$$\text{kWh}_t = \beta_0 + \beta_1 \cdot \text{HDD}_t + \beta_2 \cdot \text{CDD}_t$$

With parameters:
- β₀ = 300 kWh (base load: lights, appliances, water heater)
- β₁ = 0.5 kWh/HDD (heat pump heating)
- β₂ = 0.4 kWh/CDD (air conditioning)

### Billing Model

Using KUB's 2024 rate structure:
- Base service charge: $20.50/month
- Energy rate: $0.1286/kWh

This gives expected monthly bills:

| Month | kWh | Expected Bill |
|-------|-----|---------------|
| Jan   | 690 | $109.23 |
| Feb   | 630 | $101.52 |
| Mar   | 518 | $87.05 |
| Apr   | 382 | $69.69 |
| May   | 336 | $63.71 |
| Jun   | 426 | $75.28 |
| Jul   | 462 | $79.91 |
| Aug   | 456 | $79.14 |
| Sep   | 384 | $69.88 |
| Oct   | 368 | $67.76 |
| Nov   | 540 | $89.94 |
| Dec   | 645 | $103.45 |

**Annual total**: $996.57  
**Monthly average (levelized payment L)**: $83.05

### Variance Model

Monthly bill variance comes from two sources:

1. **Weather variability**: Temperature deviations from normal
2. **Behavioral variability**: Personal usage patterns

I modeled this as:

$$\text{Var}(Y_t) = (\text{sensitivity}_t \times \sigma_{\text{temp},t})^2 + \sigma_{\text{behavioral}}^2$$

Where:
- σ_temp varies by month (winter months have higher temperature variance)
- Sensitivity reflects how much usage changes per degree of temperature deviation
- σ_behavioral = 50 kWh (constant)

Resulting monthly bill standard deviations:

| Month | Bill SD |
|-------|---------|
| Jan   | $13.24 |
| Feb   | $13.24 |
| Mar   | $11.27 |
| Apr   | $8.23 |
| May   | $6.93 |
| Jun   | $7.50 |
| Jul   | $7.13 |
| Aug   | $7.13 |
| Sep   | $7.50 |
| Oct   | $6.93 |
| Nov   | $9.09 |
| Dec   | $13.24 |

## The Correlation Structure

Here's where many analyses go wrong: they assume monthly bills are independent. They're not.

Weather patterns persist. A cold January predicts a cold February. This autocorrelation matters for variance calculations.

I modeled this as AR(1):

$$\text{Corr}(Y_s, Y_t) = \rho^{|s-t|}$$

where ρ ≈ 0.5 is a reasonable estimate for month-to-month weather correlation.

The correlation matrix looks like:

```
        Jan   Feb   Mar   Apr   May   Jun   Jul   Aug   Sep   Oct   Nov   Dec
Jan    1.00  0.50  0.25  0.12  0.06  0.03  0.02  0.01  0.00  0.00  0.00  0.00
Feb    0.50  1.00  0.50  0.25  0.12  0.06  0.03  0.02  0.01  0.00  0.00  0.00
Mar    0.25  0.50  1.00  0.50  0.25  0.12  0.06  0.03  0.02  0.01  0.00  0.00
...
```

Key observation: months within your lease (Jan–Jun) are correlated with each other, but weakly correlated with the other half of the year (Jul–Dec).

## The Mathematics of Settlement

Let Y_t denote the bill in month t. Define:

- **Raw billing total**: $C_{\text{raw}} = \sum_{t=1}^{6} Y_t$
- **Levelized payment**: $L = \frac{1}{12}\sum_{t=1}^{12} Y_t$
- **Settlement**: $S = C_{\text{raw}} - 6L$

### Expected Settlement

$$\mathbb{E}[S] = \mathbb{E}[C_{\text{raw}}] - 6\mathbb{E}[L] = \sum_{t=1}^{6}\mathbb{E}[Y_t] - \frac{6}{12}\sum_{t=1}^{12}\mathbb{E}[Y_t]$$

$$= \sum_{t=1}^{6}\mathbb{E}[Y_t] - \frac{1}{2}\sum_{t=1}^{12}\mathbb{E}[Y_t]$$

$$= \frac{1}{2}\left(\sum_{t=1}^{6}\mathbb{E}[Y_t] - \sum_{t=7}^{12}\mathbb{E}[Y_t]\right)$$

Plugging in:
- E[Jan–Jun] = $506.49
- E[Jul–Dec] = $490.09

$$\mathbb{E}[S] = \frac{1}{2}(506.49 - 490.09) = \$8.20$$

So I expect to **owe** about $8 at settlement. This makes sense: my lease covers more heating months than cooling months, and heating months are above the annual average.

### Variance of Settlement

This is where it gets interesting. Rewrite S as:

$$S = \sum_{t=1}^{6} Y_t - \frac{1}{2}\sum_{t=1}^{12} Y_t = \frac{1}{2}\sum_{t=1}^{6} Y_t - \frac{1}{2}\sum_{t=7}^{12} Y_t$$

Let A = Σ Y_{Jan–Jun} and B = Σ Y_{Jul–Dec}. Then S = ½(A − B).

$$\text{Var}(S) = \frac{1}{4}\text{Var}(A - B) = \frac{1}{4}\left[\text{Var}(A) + \text{Var}(B) - 2\text{Cov}(A,B)\right]$$

Under AR(1) correlation with ρ = 0.5:

- Var(A) = sum of covariances within Jan–Jun block
- Var(B) = sum of covariances within Jul–Dec block  
- Cov(A,B) = sum of cross-covariances between the two blocks

The cross-covariance Cov(A,B) is small because June and July are separated by the correlation decay. As ρ increases, months within each half become more correlated (increasing Var(A) and Var(B)), but the two halves remain weakly correlated (Cov(A,B) stays small).

**Result**: Var(S) ≈ 566, giving SD(S) ≈ $23.79

Compare this to the individual monthly SDs of $7–13. The settlement concentrates roughly six months of variance into a single payment.

## The Variance Equality Result

Here's a surprising fact: the **total** variance is identical under both billing schemes.

To see why, express everything as linear combinations of Y = (Y_1, ..., Y_12):

**Raw billing**: $C_{\text{raw}} = \mathbf{a}_{\text{raw}}^\top \mathbf{Y}$ where $\mathbf{a}_{\text{raw}} = (1,1,1,1,1,1,0,0,0,0,0,0)$

**Levelized payment**: $L = \mathbf{a}_L^\top \mathbf{Y}$ where $\mathbf{a}_L = \frac{1}{12}(1,1,1,1,1,1,1,1,1,1,1,1)$

**Settlement**: $S = \mathbf{a}_S^\top \mathbf{Y}$ where $\mathbf{a}_S = \frac{1}{2}(1,1,1,1,1,1,-1,-1,-1,-1,-1,-1)$

**Levelized total**: $C_{\text{level}} = 6L + S = (6\mathbf{a}_L + \mathbf{a}_S)^\top \mathbf{Y}$

Computing $6\mathbf{a}_L + \mathbf{a}_S$:

$$6 \times \frac{1}{12}(1,1,...,1) + \frac{1}{2}(1,1,1,1,1,1,-1,-1,-1,-1,-1,-1)$$
$$= \frac{1}{2}(1,1,...,1) + \frac{1}{2}(1,1,1,1,1,1,-1,-1,-1,-1,-1,-1)$$
$$= (1,1,1,1,1,1,0,0,0,0,0,0)$$
$$= \mathbf{a}_{\text{raw}}$$

**The coefficient vectors are identical.**

This means $C_{\text{level}} = C_{\text{raw}}$ not just in expectation, but as random variables. They're the same linear combination of the same underlying randomness. Therefore:

$$\text{Var}(C_{\text{level}}) = \mathbf{a}_{\text{raw}}^\top \Sigma \mathbf{a}_{\text{raw}} = \text{Var}(C_{\text{raw}})$$

This holds for **any** covariance structure Σ. It's an algebraic identity, not a coincidence.

## What's Actually Different

If total variance is identical, what's the point?

The difference is in **how that variance is distributed across payments**:

| Billing Type | Payments 1–6 | Settlement |
|--------------|--------------|------------|
| Raw | 6 draws, SD $7–13 each | N/A |
| Levelized | 6 fixed payments of $83.05 | 1 draw, SD $24 |

Under raw billing, you face moderate uncertainty every month. Under levelized billing, you face zero uncertainty for six months, then all of it at once.

### Tail Risk Comparison

Which has worse tail risk? Let's look at 95th percentiles:

**Raw billing, worst month (January)**:
- E[Y_Jan] = $109.23
- SD = $13.24
- 95th percentile: $109.23 + 1.645 × $13.24 = **$131**

**Levelized billing, settlement**:
- E[S] = $8.20
- SD = $23.79
- 95th percentile: $8.20 + 1.645 × $23.79 = **$47**

Surprisingly, levelized billing has **lower** worst-case single payments. Your settlement, even at the 95th percentile, is less than your worst winter month would have been.

## Monte Carlo Verification

I ran 10,000 simulations with ρ = 0.5 to verify:

```
Raw Billing Total (6 months):
  Mean:   $506.37
  SD:     $38.80
  5th %:  $442.56
  95th %: $571.70

Settlement:
  Mean:   $7.95
  SD:     $23.82
  5th %:  -$31.35  (refund!)
  95th %: $47.44

Probability of owing money at settlement: 62.5%
Probability of getting a refund: 37.5%
```

## Conclusions

1. **Levelized billing genuinely reduces monthly variance**—to zero, in fact. This is real, not an illusion.

2. **But the variance doesn't disappear.** It concentrates in the settlement. You're trading six moderate surprises for one potentially larger surprise.

3. **Total variance is identical** under any correlation structure. This is algebraically necessary given how settlement is defined.

4. **Levelized billing has lower single-payment tail risk.** Your worst settlement is smaller than your worst raw month.

5. **The choice is about preferences, not optimization.** There's no free lunch. Do you prefer:
   - Predictable monthly payments + settlement uncertainty?
   - Variable monthly payments + no settlement?

For my 6-month lease, I'm choosing raw billing. I'd rather know my costs as I go than face a settlement when I'm moving out. But that's a preference—the math says neither option dominates the other.

## Code

The full analysis code (Python) is available at [link]. Key dependencies: numpy, pandas, scipy, matplotlib.

---

*MaryLena Bleile is an AI Research Scientist specializing in causal inference and reinforcement learning. She's currently finishing a book on optimal control using causal agents.*
