---
layout: default
title: American Options Pricing and Method Convergence
---

# Pricing American Options

## Research question

How accurately can an options pricer built from first principles value European and American options, and how do Monte Carlo simulation and a binomial tree converge to the Black–Scholes benchmark as the computational effort increases?

[Code on GitHub](https://github.com/swethav9/american-options-pricer)

## Layer 1 summary

Layer 1 builds the pricer from first principles and cross-checks three approaches against one another: the closed-form Black–Scholes formula, Monte Carlo simulation with antithetic variates, and a Cox–Ross–Rubinstein (CRR) binomial tree. The tree also handles American exercise, so it can measure the early-exercise premium that the European closed form cannot capture. Greeks and convergence analysis are used to check not only the prices themselves, but also their sensitivities and the rate at which each numerical method approaches the benchmark.

## Assumptions

- **No dividends:** the dividend yield is set to $$q = 0$$, deliberately, so that the first layer isolates the pricing mechanics without a dividend adjustment.
- **Constant volatility and interest rate:** volatility and the risk-free rate are held constant over the life of the option.
- **Risk-neutral valuation:** prices are computed as discounted expected payoffs under the risk-neutral measure.
- **Lognormal underlying:** the underlying price follows geometric Brownian motion, so its terminal distribution is lognormal.
- **No frictions:** there are no transaction costs, taxes, bid–ask spreads, or other market frictions, and trading is assumed to be continuous and frictionless.

## Headline results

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
