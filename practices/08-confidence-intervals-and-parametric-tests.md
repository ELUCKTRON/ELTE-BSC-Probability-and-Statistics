# 08 - Confidence Intervals and Parametric Tests

> Summary of practice class 08 of Probability and Statistics. Not official material.

A point estimate says nothing about how far off it may be. This class adds two tools for a normal sample: an interval that covers the unknown mean with a chosen probability, and tests that decide between two claims about a mean. The R commands are included because the exercises are solved both by hand and in R.

## Confidence interval for the mean

> **Formula (known $\sigma$).** For $X_1,\dots,X_n \sim N(m,\sigma^2)$ the interval $`\bar X \pm u_{1-\alpha/2}\,\dfrac{\sigma}{\sqrt n}`$ contains $m$ with probability $1-\alpha$. Here $u_q$ is the $q$-quantile of $N(0,1)$; $u_{0.975}=1.96$.

> **Example.** $n = 9$, $\bar x = 20$, $\sigma = 3$, level 95%: $20 \pm 1.96\cdot\frac{3}{3} = (18.04,\ 21.96)$.

> **Method (sample size).** The full length is $`2u_{1-\alpha/2}\,\sigma/\sqrt n`$. Set it below the allowed length, solve for $\sqrt n$, square, and round **up**. With $\sigma = 3$ and length at most 2: $\sqrt n \ge 5.88$, so $n \ge 34.6$ and $n = 35$.

## How a test works

> **Definition.** $H_0$ is the claim we keep unless the data speak clearly against it, $H_1$ is what we want to show. A test statistic $T$ has a known distribution under $H_0$; if its value lands in the critical region, $H_0$ is rejected.

| | keep $H_0$ | reject $H_0$ |
|---|---|---|
| $H_0$ true | right, $1-\alpha$ | type I error, $\alpha$ |
| $H_0$ false | type II error, $\beta$ | right, power $1-\beta$ |

The level $\alpha$ (usually 0.05) is fixed first because wrongly rejecting is treated as the worse mistake. For a fixed $\alpha$, a bigger sample is the way to lower $\beta$.

> **Definition (p-value).** The chance, computed as if $H_0$ were true, of a result as extreme as ours or more. Reject when $p < \alpha$. This always agrees with the critical-region decision.

> **Mistake.** "Not rejected" is not "proved". It only means that this sample does not contradict $H_0$ strongly enough.

The question decides the tail: "is it lower?" gives $H_1: m < m_0$, "is it higher?" gives $H_1: m > m_0$, "did it change / does it differ?" gives $H_1: m \ne m_0$. Equality always belongs to $H_0$.

## One sample

> **Formula (u-test, $\sigma$ known).** $u = \dfrac{\bar X - m_0}{\sigma}\sqrt n \sim N(0,1)$ under $H_0$.

> **Formula (t-test, $\sigma$ unknown).** $`t = \dfrac{\bar X - m_0}{s_n^*}\sqrt n \sim t_{n-1}`$ under $H_0$, where $`s_n^*`$ is the corrected standard deviation (divide by $n-1$; this is what `sd()` returns).

| $H_1$ | reject if (u-test) | p-value |
|---|---|---|
| $m \ne m_0$ | $\lvert u\rvert > u_{1-\alpha/2}$ | $`2\,(1-\Phi(\lvert u\rvert))`$ |
| $m > m_0$ | $u > u_{1-\alpha}$ | $1-\Phi(u)$ |
| $m < m_0$ | $u < u_\alpha$ | $\Phi(u)$ |

For the t-test replace the normal quantiles by those of $t_{n-1}$. The two-sided u-test rejects exactly when $m_0$ lies outside the confidence interval.

> **Example (u-test).** $n=16$, $\sigma=4$, $\bar x = 48$, $H_1: m < 50$. $u = \frac{48-50}{4}\cdot 4 = -2 < -1.645$, so reject; $p = \Phi(-2) \approx 0.023$.

> **Example (t-test).** Data 10, 12, 11, 13 and $H_1: m \ne 10$. $\bar x = 11.5$, $`s^* = 1.29`$, $t = \frac{1.5}{1.29}\cdot 2 = 2.32$. The critical value is $t_{3;0.975} = 3.18$, so $H_0$ stays, although the mean looks high: four values are not much evidence.

## Two samples: choosing the test

1. Same objects measured twice? Then the samples are paired: take the differences and do a one-sample test against 0.
2. Independent and both $\sigma$ known: two-sample u-test.
3. Independent, $\sigma$ unknown: run an F-test for equal variances first. Not rejected: two-sample t-test. Rejected: Welch test.

> **Formula (F-test).** $F$ = larger corrected variance divided by the smaller one, compared with the $1-\alpha/2$ quantile of $F$; the degrees of freedom are (size $-1$) of the numerator sample, then of the denominator sample.

> **Formula (two-sample u).** $u = \dfrac{\bar X-\bar Y}{\sqrt{\sigma_1^2/n+\sigma_2^2/m}} \sim N(0,1)$.

> **Formula (two-sample t).** $t = \dfrac{\bar X-\bar Y}{s_p\sqrt{1/n+1/m}} \sim t_{n+m-2}$, with pooled variance $`s_p^2 = \dfrac{(n-1)s_1^{*2}+(m-1)s_2^{*2}}{n+m-2}`$.

> **Formula (Welch).** $`t' = \dfrac{\bar X-\bar Y}{\sqrt{s_1^{*2}/n+s_2^{*2}/m}}`$, approximately $t_f$ with a computed, usually non-integer $f$ (leave it to R).

> **Example (independent).** $n=m=10$, means 5.0 and 5.8, corrected variances 1.2 and 0.9. $F = 1.33 < 4.03$, so equal variances are plausible. $s_p^2 = 1.05$ and $t = -0.8/\sqrt{1.05\cdot 0.2} = -1.75$. For "first is lower" the limit is $t_{18;0.05} = -1.73$: reject. For "they differ" the limit is $\pm 2.10$: keep $H_0$. The question changes the answer.

> **Example (paired).** Differences 1, 2, 0, 1: mean 1, $`s^* = 0.816`$, $t = \frac{1}{0.816}\cdot 2 = 2.45 < 3.18$, so no significant change.

## The same in R

```
qnorm(0.975)                      # u quantile;  qt(0.975, df) for t
pnorm(u); pt(t, df)               # left-tail p-values
t.test(x, mu = 15, alternative = "less")
var.test(x, y)                    # F-test for equal variances
t.test(x, y, var.equal = TRUE)    # two-sample t; without it: Welch
t.test(x, y, paired = TRUE)       # paired
```
`alternative` is `"less"`, `"greater"` or `"two.sided"` and refers to the first sample.

## Methods

- 4.1 interval and sample size: known $\sigma$, normal quantile, round $n$ up.
- 4.2 one mean, one-sided then two-sided: u-test with given $\sigma$, t-test when $\sigma$ must be estimated.
- 4.3 two independent samples: F-test, then pooled t-test, one-sided.
- 4.4 only means, sizes and a known $\sigma$ given: two-sample u-test, two-sided.
- 4.5 same places on two dates: paired t-test on the differences.
