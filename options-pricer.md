---
layout: default
title: American Options Pricing and Method Convergence
---

## Model Setup and Central Ideas: GBM and risk-neutral pricing

When building this pricer, I wanted to not only model value American options (early exercise flexibility), but also see how different numerical methods approximate that value by modeling convergence to Black-Scholes benchmarks as N increases. The two methods I investigate in Python are Monte Carlo with antithetic variates, and the Cox-Ross-Rubinstein binomial tree method.

[Code on GitHub](https://github.com/swethav9/american-options-pricer)

I then investigate if, under different volatility constraints and market conditions, boundary-weighted regression improves the out-of-sample pricing accuracy and efficiency of LSMC for American puts under stochastic volatility. 

## Assumptions

- **no dividends:** dividend yield $$q = 0$$ initially to isolate out the need for dividend adjustments.
- **constant interest rate:** Initially, held constant over life of the option.
- **risk-neutral valuation:** prices computed as discounted expected payoffs under the risk-neutral measure (Q).
- **lognormal underlying:** the underlying price follows geometric Brownian motion. The terminal distribution is lognormal.
- **frictionless market:** assume no taxes, bid-ask spreads, transaction costs, or any other outside costs that cause friction.

I first started with a constant-volatility model to find benchmark values and optimal exercise, and measure numerical convergence before adding in stochastic volatility and regression layers. 
Using GBM to model stock growth + Brownian incremental uncertainty:
$$
dS_t=rS_t\,dt+\sigma S_t\,dW_t^{\mathbb Q}
$$ , 
giving terminal solution to be
$$
\[
S_T=S_0\exp\left[
\left(r-\frac{\sigma^2}{2}\right)T+
\sigma\sqrt T Z
\right],
\qquad Z\sim\mathcal N(0,1)
\]
$$
with Ito's lemma correction term for exponential symmetric random shocks. This preserves the expected growth rate: \[
\mathbb E^{\mathbb Q}[S_T]=S_0e^{rT}
\]
\[\operatorname{Median}(S_T)
=S_0e^{(r-\sigma^2/2)T}
\], 
as \(\sigma\to0\), \[
\operatorname{Median}(S_T)
=S_0e^{(r-\sigma^2/2)T}
\] \(\sigma\to0\) \[
\mathbb E^{\mathbb Q}[S_T]=S_0e^{rT}
\]

Under
## results from base inputs

| Method | Call | Put | American put |
| --- | ---: | ---: | ---: |
| Black–Scholes | 10.4506 | 5.5735 | — |
| Monte Carlo (100,000 paths) | 10.4321 | 5.5545 | — |
| CRR binomial tree (200 steps) | 10.4406 | 5.5635 | 6.0864 |

The Monte Carlo and binomial-tree prices sit close to the Black–Scholes benchmark, as they should if all three implementations are pricing the same contract under the same assumptions.

### Early-exercise premium and put–call parity

The American put is worth more than its European counterpart because it can be exercised early. The early-exercise premium is **0.5228**, the difference between the American put price from the tree and the European put price.

Put–call parity also holds as an internal consistency check: the call–put price difference is **4.8771**.

### Greeks

| Greek | Value |
| --- | ---: |
| Delta (put) | -0.363169 |
| Gamma | 0.018762 |
| Vega | 0.375240 |

Delta measures sensitivity to the underlying price, Gamma measures how quickly Delta itself changes, and Vega measures sensitivity to volatility.

## Convergence

Plotting pricing error against computational effort on log–log axes gives a straight line whose slope is the convergence rate.

- **Monte Carlo:** the fitted slopes are **-0.4926** (call) and **-0.5056** (put), very close to the theoretical $$-1/2$$ rate. This is the signature of Monte Carlo error shrinking like $$1/\sqrt{N}$$: quadrupling the number of paths only halves the error.
- **Binomial tree:** the fitted slopes are **-0.9994** (call) and **-1.0005** (put), very close to $$-1$$. Tree error shrinks like $$1/N$$, so doubling the number of steps roughly halves the error — a faster rate than Monte Carlo for this problem.

### Antithetic variates

Pairing each random draw with its mirror image (antithetic variates) reduced the estimator variance by **49.56%** for the call and **42.31%** for the put, giving more accurate prices for the same number of paths at no extra modelling cost.

## Limits

These results rest on the Layer 1 assumptions above. Constant volatility cannot reproduce the volatility smile seen in market prices, a zero dividend yield is unrealistic for many underlyings, and frictionless continuous trading is an idealisation. Monte Carlo prices also carry sampling error, and the binomial tree approximates continuous time with discrete steps. Relaxing these assumptions — in particular allowing volatility itself to be stochastic — is the natural next layer.

[← Back to home](/)
