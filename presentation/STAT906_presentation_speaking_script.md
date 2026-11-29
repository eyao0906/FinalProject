# STAT 906 — Presentation Speaking Script

**Deck:** `presentation-methodology-v2/presentation/Presentation.pdf`, GitHub commit `6fd8ee448c8ef31b1bf67142cd785c71ff198b64`  
**Scope:** 19 main slides + 2 technical backups  
**Target:** approximately 11 minutes, with roughly 4 minutes available in a 15-minute slot for questions and transitions.  
**Delivery:** Speak naturally; use the wording as rehearsal guidance rather than reading it verbatim.

## Slide 1 — Title (0:10)

Hello everyone. Today I'll discuss martingale control variates for American-style option pricing, we will mostly talk about the methodology of Ehrlichman and Henderson and the numerical comparison of linear and spline controls.

## Slide 2 — Why early-exercise options are harder to price (0:30)

Just for a bit background knowledge here. European options can be exercised only at maturity, but American options allow the holder to choose when to exercise. Bermudan options restrict that choice to specified dates; our experiments use monthly exercise opportunities.

This is why a European Black–Scholes terminal-payoff formula is insufficient for our contracts: we must also solve an optimal-stopping problem.

Monte Carlo handles path dependence naturally, but produces noisy simulated payoffs. The objective of reducing that noise motivates the paper.

## Slide 3 — Conventional pricing: continuation versus exercise (0:25)

For American options, the holder has a decision to make at each eligible date, should I exercise or should I hold and wait. We compare the immediate exercise payoff with the expected value of waiting.

Longstaff–Schwartz estimates that continuation value by regressing discounted future exercise cashflows on basis functions, for example a quadratic in normalized stock price.

TVR paper use a related fitted-value recursion.

Here in this project, we will use Longstaff's method to determine our exercise policy; then we implement Ehrlichman–Henderson method to address the simulation noise remaining after we have chosen that policy.

## Slide 4 — Ehrlichman–Henderson: paper overview (0:35)

Ehrlichman and Henderson aim to make simulation-based American-style option pricing more efficient, including path-dependent contracts.

They approximate option values with adaptive splines, then exploit analytically computable conditional expectations to build a mean-zero martingale as the control variate.

Subtracting that martingale from simulated payoffs can reduce variance without changing their expectation. The paper also develops lower- and upper-bound procedures.

Our study isolates its variance-reduction idea using a determined LSM policy and simpler fixed-knot splines.

## Slide 5 — What exactly are we estimating? (0:25)

We first fit an exercise policy, denoted by pi. Its stopping time, tau, is the selected exercise date, or maturity if you never exercised early.

Each simulated path produces a discounted payoff, Y, and plain LSMC averages these observations to estimate the fixed policy's value.

However, the payoffs can vary substantially across paths, making the sample mean noisy.

This motivates the control variate. A control variate is an auxiliary random variable with a known expectation, which we use to remove fluctuations from our original estimator.

In EH's method, that auxiliary variable is a mean-zero martingale evaluated at the exercise time.

The objective is to subtract its random fluctuations while preserving the expected option payoff.

## Slide 6 — The EH stopped-martingale control variate (0:35)

The key idea is to construct a control variate that closely tracks the randomness in the discounted payoff.

First, we fit a function that approximates the value of following our existing exercise policy from a given state.

At each time step, we take this fitted value and subtract its conditional expectation based on the previous information.

This difference is the martingale increment, delta M. Its conditional expectation is zero by construction.

Adding these increments produces the martingale M. We then stop it at the exercise time of each individual path.

Our new estimator is therefore the average of Y minus M at tau, instead of simply averaging Y.

Because the stopped martingale has expected value zero, both estimators target the same policy value.

The advantage is that, if M closely tracks the random part of Y, subtracting it can substantially reduce the estimator's variance.

## Slide 7 — Why an exact value function eliminates variance (0:40)

To see why this works, imagine that our fitted function were actually the exact value of following the exercise policy at every date.

In that case, each martingale increment captures how the expected discounted payoff changes as new information arrives.

When we add these increments together, the terms telescope. The resulting martingale is exactly the realized payoff minus its expected value.

Now consider our control-variate estimator, **Y minus M** at the stopping time.

Since M already represents the random deviation of Y from its expectation, subtracting M removes that deviation completely.

Every adjusted path would produce the same constant which is the true fixed-policy value, and therefore giving us zero variance. So the ideal control has zero variance.

But of course in practice we don't know the exact value function and the remaining approximation error determines how much noise survives. 

So the practical objective is to construct a martingale that is highly correlated with payoff fluctuations. The stronger that relationship, the more variance we can remove.

## Slide 8 — What the martingale correction actually removes (0:35)

This plot gives an intuitive preview using 512 simulated paths from an at-the-money vanilla Bermudan put.

Starting with panel A, we plot the discounted payoff against its martingale correction.

The points follow a strong upward relationship. This means that when a path produces an unusually large payoff, the martingale generally produces a larger positive correction as well.

In panel B, we see the original plain lsmc payoff distribution. Many paths produce zero payoff because the put may remain out of the money, while other paths produce much larger payoffs. This creates substantial variation across the simulated observations.

In panel C, after subtracting the martingale, the observations are concentrated in a much narrower range.

Why does this happen? Because the correction removes much of the variation that moves together with the payoff.

So the key message is that we retain the same expected fixed-policy value, but estimate it using substantially less noisy observations.

## Slide 9 — Linear versus spline: what is being approximated? (0:35)

Our empirical experiments will first try a linear control and then extend to the paper motivated spline control. Both controls approximate the same fixed-policy value function.

A linear approximation has one slope everywhere. But for a put option, the value changes sensitivity depending on the stock price, particularly around the strike and exercise region.

A spline introduces hinge functions that allow the slope to change at selected knots.

In this schematic plot, the red spline follows the nonlinear put-like value more closely than the blue straight line. It suggests that spline control is a more flexible approximation that better captures changes in the option's value, potentially producing a more effective martingale correction.

These are illustrative curves, not actual fitted experiment results.

## Slide 10 — Why spline conditional expectations remain tractable (0:30)

One important advantage of these spline functions is that each hinge resembles a simple one-step call or put payoff.

(The math might be a bit too much to fit in here so I'll just breifly explain the spline control from the paper)

Under geometric Brownian motion, the conditional expectation of such a payoff can be calculated analytically.

For the Asian option, the next running average depends linearly on the next stock price, so an average-based hinge can also be rewritten as a shifted stock-price hinge

This means we can construct a flexible spline martingale without expensive nested Monte Carlo simulation.

That's what makes the approach computationally practical.

## Slide 11 — Empirical setup: the same tests for all estimators (0:50)

We consider six monthly Bermudan put scenarios in this projects.

Four are vanilla puts with strike 40, we run simulations for two at-the-money cases with volatilities of 20 and 40 percent, in-the-money case starting at 36, and out-of-the-money case starting at 44.

The remaining two are arithmetic-Asian puts, both starting at 100, with strikes 95 and 115.

We also assume risk-neutral geometric Brownian motion, a six-percent interest rate, and zero dividends.

For each scenario, we use independent samples of 20,000 paths to train the exercise policy and the value approximations, followed by 5,000 validation paths.

We then run 30 independent pricing replications at both 5,000 and 20,000 paths.

More importantly, plain LSMC, linear martingale control variate, and spline martingale control variate all use the same exercise policy and the same pricing paths within each replication. So that we can directly compare the vairance of each control-variate method.

## Slide 12 — Linear martingale control: implementation (0:30)

We start by fitting the LSM exercise policy and keeping that policy fixed.

On separate training paths, we then fit a linear approximation to the policy's future payoffs.

For the vanilla option, the function depends on normalized stock price. For the Asian option, it also depends on the running average.

Under GBM, the conditional mean of the next stock price is known analytically. So the linear martingale increment effectively captures a scaled deviation of the realized stock price from its conditional mean.

We subtract the accumulated correction from each discounted payoff.

The exercise decisions remain exactly the same as in conventional LSMC.

## Slide 13 — Linear CV versus plain LSMC (0:50)

Now let's look at the results for the linear control first.

The first two numerical columns report mean price estimates. The last column gives the median variance-reduction factor, or VRF.

For the at-the-money vanilla put with 20-percent volatility, we can see the plain estimate is very close to the linear control variate with only approximate 0.006 in difference. The VRF is 2.61mea, which means although both methods produce roughly identical estimates, the adjusted payoff has roughly 2.61 times less variance.

Across the four vanilla cases, the VRFs range from 1.92 to 3.47, so the improvement is generally moderate.

For the Asian puts, we see 2.16 at strike 95, but a much larger 15.41 at strike 115.

Why do we see the difference? The effectiveness depends on how closely the linear correction tracks payoff fluctuations. In the higher-strike Asian case, the observed relationship is substantially stronger, making the linear control more effective.

Overall, the linear method reduces noise, but a single linear approximation may not capture the nonlinearities present in every scenario.

## Slide 14 — Spline martingale control: implementation (0:35)

Next, we replace the linear value approximation with additive spline functions.

We choose knots at the 25th, 50th, and 75th percentiles of the training-state distribution.

For vanilla puts, the state is the stock price. For Asian puts, we additionally include the running arithmetic average.

These hinge functions allow the fitted value to change slope across different state regions.

That flexibility is important because the option's sensitivity to its underlying state is not constant. As discussed earlier, the conditional expectations of the hinges remain analytically tractable.

Our implementation uses fixed quantile knots, so it is a simplified version of the fully adaptive MARS approach developed in the paper.

## Slide 15 — Spline CV versus plain LSMC (0:55)

Now we can see the variance reduction becomes much more substantial.

For the vanilla at-the-money case at 20-percent volatility, the spline achieves a VRF of 152.42, compared with only 2.61 for the linear control. This corresponds to approximately twelve times lower standard error using the same number of paths.

The higher-volatility and in-the-money vanilla cases also have VRFs around 150. The out-of-the-money case is lower, at 38.60, but it still shows a large improvement. For the arithmetic-Asian options, the VRFs are 94.36 and 75.27.

The main reason for this improvement is the spline's flexibility. By allowing different slopes in different regions, it can better approximate the nonlinear policy value, so its martingale correction tracks more of the payoff variation.

Importantly, these improvements occur without changing the exercise policy. The result supports the central idea of Ehrlichman and Henderson that a better value-function approximation can lead to a much more effective martingale control variate.

## Slide 16 — Vanilla spline performance: sensitivity (0:30)

This figure examines how variance reduction changes across sample sizes and option conditions. The left panel uses 5,000 pricing paths, while the right uses 20,000. Blue represents the linear control, and coral represents the spline.

We observe that spline VRFs remain close to 150 for the at-the-money and in-the-money cases, while the out-of-the-money case is lower. One possible reason is that out-of-the-money puts produce more zero-payoff paths and have different payoff sensitivities, making the remaining fluctuations harder to approximate.

We also see very similar VRFs across the two sample sizes. This is reasonable because increasing the number of paths reduces the Monte Carlo standard error, but does not necessarily change the underlying per-path variance ratio.

Finally, increasing volatility from 20 to 40 percent has little effect on the ATM spline VRF in these experiments. So the method appears robust across the tested sample sizes and volatility settings, although performance still depends on moneyness.

## Slide 17 — Precision is not policy accuracy (0:50)

This slide highlights distinction between statistical precision and pricing accuracy. On the right, the horizontal error bars show 95-percent confidence intervals for the vanilla at-the-money, 20-percent volatility case.

The blue interval for plain LSMC is relatively wide, reflecting substantial Monte Carlo uncertainty. The red spline interval is much narrower because the martingale removes most of the pathwise variation.

The dashed vertical line represents our CRR benchmark, which serves as an approximation to the theoretical optimal Bermudan price.

Notice that the plain LSMC point estimate lies slightly above this benchmark, although its wide confidence interval includes it. Meanwhile, the spline estimate lies below the benchmark, and even its much narrower confidence interval does not contain the benchmark value.

So Why does this happen?

Because the martingale control variate estimates the value of our frozen LSM exercise policy more precisely, but it does not improve the underlying exercise decisions.

Therefore, reducing Monte Carlo variance does not necessarily eliminate exercise-policy approximation error.

Finally, these confidence intervals are conditional on the fitted models and do not account for additional uncertainty from retraining.

## Slide 18 — Is the variance reduction worth the CPU cost? (0:35)

Finally, we consider whether the additional computation is worthwhile.

This plot compares CPU-adjusted efficiency, accounting for both variance reduction and computational cost. Values above one mean the method achieves better variance-per-unit-CPU performance than plain LSMC.

Across most scenarios, the spline is substantially more efficient. For example, it reaches approximately 18.5 times the baseline efficiency for the at-the-money vanilla put with 20-percent volatility.

However, notice the bottom row, the Asian put with strike 115. Here the blue linear point lies slightly to the right of the coral spline point.

IIn this case the linear control achieves approximately 8.91 times CPU-adjusted efficiency, compared with 8.10 for the spline.

Interestingly, the spline still achieves much greater variance reduction at about 75 times versus 15 time, but requires over five times as much CPU time.

So in this case, the additional computational cost slightly outweighs the additional variance reduction.

One possible explanation is that this higher-strike Asian put is relatively deep in the money, allowing a linear approximation to capture much of the relevant payoff variation without requiring the extra flexibility of a spline.

However, the efficiency difference is small and CPU timing is hardware-dependent. We should not interpret this as evidence that linear controls are generally better for in-the-money Asian puts.

Overall, the spline provides the stronger variance reduction, while computational efficiency depends on the balance between statistical improvement and additional cost.

## Slide 19 — Conclusions (0:25)

In conclusion, Ehrlichman and Henderson show that accurate policy-value functions can generate highly effective martingale control variates, with zero variance possible in the ideal case.

Our experiments find that restricted additive splines substantially outperform linear approximations in reducing variance for both vanilla and Asian Bermudan puts.

However, all three estimators, plain LSMC, LSMC with a linear martingale control variate, and LSMC with a spline martingale control variate, estimate the value of the same frozen exercise policy so **greater precision does not necessarily mean better exercise decisions.**

One important extension we have not implemented is the paper's fully adaptive MARS approach, which automatically selects spline basis functions and knot locations to better capture nonlinear relationships and interactions.

This could potentially produce more accurate value-function approximations, further improve variance reduction, and support better exercise-policy estimation, although at additional computational cost.

Thank you. I'm happy to take questions.

---

## Technical backups — only if asked

### Backup 20 — Complete lognormal hinge formula

The required conditional expectation is a one-step lognormal option-payoff expectation. We evaluate each hinge analytically from the current stock price, volatility, and time step; for the Asian average, we transform the threshold into an equivalent next-stock threshold. The exact formulas are shown here, including boundary cases. No inner simulation is required.

### Backup 21 — Scope and validation

Our implementation uses an independently trained, frozen LSM policy and fixed-quantile additive hinges. It does not implement the paper's full adaptive MARS selection, its dual upper bound, or policy re-optimization. The recorded core checks passed, and an additional five-training-fit analysis supports the main variance-reduction result while revealing training-related variability.
