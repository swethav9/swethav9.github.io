---
layout: default
title: American Options Pricing and Method Convergence
---

## Central Ideas: GBM and risk-neutral pricing

When building this pricer, I wanted to not only model value American options (early exercise flexibility), but also see how different numerical methods approximate that value by modeling convergence to Black-Scholes benchmarks as N increases. The two methods I investigate in Python are Monte Carlo with antithetic variates, and the Cox-Ross-Rubinstein binomial tree method.

[Code on GitHub](https://github.com/swethav9/american-options-pricer)

I then investigate the different volatility constraints and market conditions under which boundary-weighted regression improves the out-of-sample pricing accuracy and efficiency of LSMC for American puts under stochastic volatility. 

### setting up the model
I first started with a constant-volatility model to find benchmark values and optimal exercise, and measure numerical convergence before adding in stochastic volatility and regression layers. 
I modeled the stock using geometric Brownian motion (GBM) under the risk-neutral measure $$\mathbb{Q}$$:
$$
dS_t = rS_t\,dt + \sigma S_t\,dW_t^{\mathbb{Q}}
$$
The first term is expected growth over an infinitesimal interval; the second adds uncertainty through a Brownian increment with variance $$dt$$. Multiplying both by $$S_t$$ makes this proportional, so $$\sigma$$ is volatility of percentage returns and prices stay positive.
The drift is the risk-free rate $$r$$. Under the Black–Scholes assumptions, dynamic hedging eliminates exposure to the stock's random movement, creating a locally riskless portfolio that must earn the risk-free rate — so the stock's real-world expected return drops out of the pricing problem. An option's price is a replication cost, not a forecast.
The exact terminal solution is
$$
S_T = S_0 \exp\left[\left(r - \tfrac{1}{2}\sigma^2\right)T + \sigma\sqrt{T}Z\right], \qquad Z \sim \mathcal{N}(0,1)
$$
The $$-\tfrac{1}{2}\sigma^2$$ term is the Itô correction. Exponentiating symmetric shocks produces a positively skewed distribution where large positive outcomes pull the arithmetic mean up; the correction offsets this, preserving $$\mathbb{E}^{\mathbb{Q}}[S_T] = S_0 e^{rT}$$ while the median falls as volatility rises. As $$\sigma \to 0$$, the stock follows a deterministic growth path.
I deliberately excluded dividends throughout ($$q = 0$$). With nonnegative rates this gives the exact identity $$C_A = C_E$$ for calls — an extra validation check — and removes dividend-driven early exercise, isolating the put exercise problem I actually want to study.

### Black–Scholes pricing
I implemented Black–Scholes first, as an independent analytical benchmark to measure the errors of every numerical method after it. The exact European prices are
$$
C_E = S_0\Phi(d_1) - Ke^{-rT}\Phi(d_2), \qquad P_E = Ke^{-rT}\Phi(-d_2) - S_0\Phi(-d_1)
$$
where
$$
d_1 = \frac{\ln(S_0/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}}, \qquad d_2 = d_1 - \sigma\sqrt{T}
$$
The quantity $$d_2$$ measures the expected log-price position relative to the strike in standard-deviation units: current log-moneyness plus expected log-growth, divided by uncertainty accumulated over the option's life. Since log prices are normal, $$\Phi(d_2) = \mathbb{Q}(S_T > K)$$ is the risk-neutral probability of finishing in the money. The gap between $$d_1$$ and $$d_2$$ comes from the two legs of the payoff: the strike payment is fixed whenever the option finishes in the money, but the stock received is worth more the further above the strike it finishes. Weighting outcomes by terminal stock price shifts the argument by $$\sigma\sqrt{T}$$, producing $$d_1$$ — which is also why $$\Phi(d_1)$$ is the call's Delta. The formula reads as: present value of stock received on exercise, minus present value of strike paid.
My benchmark ($$S_0 = K = 100$$, $$r = 5\%$$, $$\sigma = 20\%$$, $$T = 1$$) gives European call 10.4506 and put 5.5735. I checked put–call parity independently:
$$
C_E - P_E = S_0 - Ke^{-rT} = 4.8771
$$
Both sides match. Parity is a no-arbitrage identity — portfolios with identical terminal payoffs have identical present values — and it stays valid under stochastic volatility even when the Black–Scholes formulas no longer apply, so it remains a check in later layers.
3. Monte Carlo pricing
Black–Scholes evaluates the European pricing expectation analytically. I implemented Monte Carlo to estimate the same expectation in a framework that can later accommodate stochastic volatility and path-dependent exercise decisions. Under risk-neutral valuation,
$$
V_0 = \mathbb{E}^{\mathbb{Q}}\left[e^{-rT} g(S_T)\right]
$$
I generated $$N$$ independent terminal prices from the exact GBM solution and averaged their discounted payoffs:
$$
\hat{V}N = \frac{1}{N}\sum{i=1}^{N} Y_i, \qquad Y_i = e^{-rT} g(S_T^{(i)})
$$
Each path is one possible future outcome; discounting puts it in present-value terms, and averaging approximates the expectation. Because European vanilla payoffs depend only on the terminal price, sampling directly from the GBM distribution eliminates time-discretisation error — the estimator is unbiased under the model, with uncertainty only from finite sampling. I quantified that uncertainty with the standard error and approximate 95% confidence intervals:
$$
\widehat{SE}(\hat{V}_N) = \frac{s_Y}{\sqrt{N}}, \qquad CI_{95\%} = \hat{V}_N \pm 1.96\,\widehat{SE}(\hat{V}_N)
$$
The standard deviation $$s_Y$$ measures dispersion across individual payoffs; the standard error measures uncertainty in their mean. These intervals capture sampling uncertainty conditional on the model — not model misspecification, and not errors from estimating an exercise policy. That distinction becomes central later.

### Monte Carlo convergence research
A single simulated price landing close to Black–Scholes is weak evidence of accuracy. I wanted to know how reliably pricing errors decrease as computational effort increases. For independent payoffs with variance $$\sigma_Y^2$$, the variance of the sample mean is $$\sigma_Y^2/N$$, so
$$
SE(\hat{V}_N) = \frac{\sigma_Y}{\sqrt{N}} = O(N^{-1/2})
$$
Independent sampling errors partially cancel when averaged — and the square root is expensive: halving the standard error requires quadrupling the paths. Fitting a log–log regression of standard error against path count, my estimated slopes were −0.4984 for calls and −0.4989 for puts, against the theoretical −0.5.
But the factor $$1/\sqrt{N}$$ is already built into the standard-error formula, so matching that slope is only partial validation. I therefore also measured root mean squared error across independent repetitions against the analytical benchmark. With 20 repetitions, RMSE slopes were −0.4903 for calls and −0.4358 for puts; increasing to 100 repetitions moved the put slope closer to −0.5, showing how much sampling variability there is in estimating convergence itself. At 500,000 paths, mean prices were within roughly 0.04–0.05% of Black–Scholes.
This precision-versus-accuracy distinction is the point. In LSMC, more evaluation paths can produce an extremely precise estimate of a suboptimal exercise policy while leaving systematic regression bias untouched.

### Antithetic variates and variance reduction
Monte Carlo's convergence cost motivated a first variance-reduction experiment: can I reduce estimator variance at the same number of payoff evaluations? Since the normal distribution is symmetric, both $$Z$$ and $$-Z$$ are valid shocks, so I generated paired terminal prices from opposite shocks and averaged each pair's discounted payoffs into a single observation $$A_i = (Y_i^+ + Y_i^-)/2$$. A favourable move for one leg is generally unfavourable for its pair, and the resulting negative covariance reduces the variance of the average:
$$
\mathrm{Var}(A_i) = \frac{\sigma_Y^2}{2}(1 + \rho_Y)
$$
Here $$\rho_Y$$ is the correlation between paired payoffs. The shocks are perfectly negatively correlated, but the nonlinear payoff prevents perfect cancellation. With $$M = N/2$$ independent pairs, the standard error divides by $$\sqrt{M}$$, not $$\sqrt{N}$$ — a detail that matters for honest reporting.
The 10,000-path experiment produced variance reductions of 49.56% for calls and 42.31% for puts; across the full convergence experiment, averages were about 50.29% and 41.55%, corresponding to standard-error reductions of roughly 29% and 24%. Crucially, the convergence slope stayed at approximately −0.5: antithetic pairing shrinks the constant multiplying the error rate, shifting the log–log error curve down without steepening it. Greater precision at the same budget, same asymptotic order. This is my first concrete example of the kind of efficiency improvement I will investigate through boundary-weighted regression.
### American options and the binomial tree
American options add a decision: at every moment, the holder must judge whether exercising beats retaining the remaining optionality. Mathematically this is an optimal stopping problem,
$$
V_0^A = \sup_{\tau \in \mathcal{T}_{[0,T]}} \mathbb{E}^{\mathbb{Q}}\left[e^{-r\tau} g(S_\tau)\right]
$$
where the stopping time $$\tau$$ must be chosen using only information available at that time — picking the best exercise date after seeing a whole simulated path would be look-ahead bias.
I implemented a Cox–Ross–Rubinstein (CRR) binomial tree, solving a discrete approximation by backward induction. Dividing maturity into $$n$$ steps of $$\Delta t = T/n$$, the up and down factors are
$$
u = e^{\sigma\sqrt{\Delta t}}, \qquad d = e^{-\sigma\sqrt{\Delta t}}
$$
producing log-price moves of magnitude $$\sigma\sqrt{\Delta t}$$ that match GBM's variance over one interval to leading order. Their reciprocal relationship ($$ud = 1$$) makes the tree recombine: up-then-down reaches the same node as down-then-up. The risk-neutral up probability,
$$
p = \frac{e^{r\Delta t} - d}{u - d},
$$
is chosen so the expected growth over one step matches the risk-free rate: $$pu + (1-p)d = e^{r\Delta t}$$. At maturity each node is worth its payoff; moving backwards, each node's continuation value is the discounted risk-neutral expectation of its successors,
$$
H_{i,j} = e^{-r\Delta t}\left[pV_{i+1,j+1} + (1-p)V_{i+1,j}\right],
$$
and for an American put I compared continuation against immediate exercise:
$$
V_{i,j} = \max\left\{(K - S_{i,j})^+, \; H_{i,j}\right\}
$$
Higher volatility raises the value of waiting, by preserving the chance of further declines; higher rates raise the benefit of receiving the strike early. Where those incentives balance defines the optimal exercise boundary, $$K - S^(t) = H_t(S^(t))$$. My 200-step tree gives an American put of 6.0864 and an early-exercise premium of 0.5228 over the European price from the same tree — the premium isolates the value of exercise flexibility itself.
This is the central connection to my research. The tree computes continuation values directly from successor nodes. LSMC approximates them by regression, so prediction errors can change exercise decisions. Everything after this layer is about controlling that error.

### Binomial tree convergence research
A finite tree approximates both continuous price dynamics and continuous exercise opportunities, so I investigated how its error behaves as the lattice refines. For European options, Black–Scholes gives an exact reference, and my benchmark error behaves as
$$
E_n = \left|V_n^{\mathrm{CRR}} - V_{\mathrm{BS}}\right| \approx \frac{c}{n}
$$
The CRR construction matches GBM's local drift and variance, and the accumulated discretisation error for this vanilla problem is approximately first-order: doubling the steps roughly halves the error, giving an expected log-error slope of −1.
I also observed an odd–even oscillation from the alignment of terminal nodes with the strike. In my at-the-money benchmark, an even number of steps places a terminal node exactly at $$K$$, where the payoff has a kink; an odd number places the strike between two nodes. The two configurations approximate that kink differently, producing alternating errors — at 199 steps the European put error was +0.00881, at 200 steps −0.00999. Fitting odd and even sequences separately isolates convergence from oscillation: slopes of −0.9994 (even) and −1.0005 (odd), closely matching the theoretical first-order rate.
For the American put there is no exact benchmark, so I tracked stabilisation of the early-exercise premium instead: 0.62791 at 10 steps, 0.52285 at 200, 0.51746 at 2000. That is numerical stabilisation, not measured convergence to a known price — and I keep the language honest about the difference. The refined tree will serve as my constant-volatility reference for LSMC; matching exercise grids across methods will help separate regression error from exercise-discretisation error.

### Greeks and numerical differentiation
I calculated the Greeks to understand how option values respond to changing market conditions, and how those sensitivities become hedging decisions. With $$\phi$$ the standard normal density, the analytical European Greeks include
$$
\Delta_C = \Phi(d_1), \qquad \Delta_P = \Phi(d_1) - 1, \qquad \Gamma = \frac{\phi(d_1)}{S_0\sigma\sqrt{T}}, \qquad \nu = S_0\phi(d_1)\sqrt{T}
$$
Delta is directional exposure — the stock position for a locally Delta-neutral hedge. Gamma measures how rapidly that hedge must change. Vega's dependence on $$\phi(d_1)$$ reflects volatility exposure concentrating near the strike, where exercise is most uncertain. Theta and Rho capture sensitivity to time decay and interest rates. My benchmark gives call Delta 0.636831, put Delta −0.363169, and Gamma 0.018762; note $$\Delta_C - \Delta_P = 1$$, another parity check.
I independently approximated the same derivatives by central finite differences — repricing either side of a small bump $$h$$ — and by Monte Carlo. Bump size is its own numerical trade-off: large bumps add approximation error, small bumps amplify floating-point and sampling noise. For Monte Carlo Greeks I reused identical random shocks across bumped valuations (common random numbers), so the two valuations are positively correlated and the variance of their difference falls. That same principle will let me compare competing exercise policies precisely on shared out-of-sample paths. All ten analytical Greeks fell inside the Monte Carlo 95% intervals.

### Convergence synthesis — accuracy per unit of computation
The experiments revealed two fundamentally different error sources. Monte Carlo error is statistical: the European GBM estimator is unbiased, standard error falls as $$O(N^{-1/2})$$, and the exponent is largely insensitive to the dimension of the state space. Tree error is deterministic discretisation: systematic, falling as $$O(n^{-1})$$ in my benchmark.
Comparing exponents alone suggests the tree converges faster. But efficiency also depends on the cost of resolution. Direct terminal-price Monte Carlo needs roughly linear work, $$W_{\mathrm{MC}} = O(N)$$. A recombining tree processes a growing number of nodes per level, $$W_{\mathrm{CRR}} = O(n^2)$$. Halving Monte Carlo error takes about four times the paths; halving tree error takes twice the steps, which is also roughly four times the node calculations. Expressed against computational work $$W$$, both error relationships scale as
$$
E(W) = O(W^{-1/2})
$$
That comparison is about asymptotic operation counts — actual runtime still depends on implementation, error constants, and hardware. The distinction sharpens under stochastic volatility: adding variance as a second state variable makes lattices substantially more complex, while Monte Carlo absorbs extra stochastic factors and keeps its sampling-rate exponent.
The antithetic experiment showed improvement without a faster rate. In a general error relationship $$E(N) \approx cN^{-\alpha}$$, the coefficient $$c$$ sets the height of the log-error curve and $$\alpha$$ its steepness. Reducing $$c$$ buys accuracy at the same sample size; increasing $$\alpha$$ improves how fast extra computation pays off. Boundary-weighted regression primarily targets accuracy of the estimated exercise policy at a given training budget — whether it also improves the empirical exponent is an open question my research is designed to answer.

### What Layer 1 establishes, and what comes next
Layer 1 establishes a constant-volatility framework where exact results (Black–Scholes, parity), statistical estimates (Monte Carlo with confidence intervals), and numerical approximations (the tree) are clearly separated and cross-checked. The next stage introduces Heston stochastic volatility:
$$
dS_t = rS_t\,dt + \sqrt{v_t}S_t\,dW_t^S, \qquad dv_t = \kappa(\theta - v_t)\,dt + \xi\sqrt{v_t}\,dW_t^v, \qquad dW_t^S dW_t^v = \rho\,dt
$$
Instantaneous variance $$v_t$$ mean-reverts to $$\theta$$ at speed $$\kappa$$; $$\xi$$ controls variance-of-variance, and $$\rho$$ captures dependence between price and variance shocks. The exercise boundary becomes a surface $$S^*(t, v)$$: two paths at the same stock price can now have different optimal decisions. Heston still has a semi-analytical European solution, but American exercise needs a numerical optimal-stopping method, so I will use LSMC to approximate the conditional continuation value $$H_t(S_t, v_t)$$ by regression.

[← Back to home](/)
