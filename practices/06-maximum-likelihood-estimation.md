# 06 - Maximum Likelihood Estimation

> Summary of exercise sheet 06 of Probability and Statistics. Not official material.

This class starts with statistics: describing a sample with numbers, and estimating an unknown parameter from it, by maximum likelihood or by the method of moments.

## Sample and statistics

> **Definition.** A sample $X_1,\dots,X_n$ is a sequence of i.i.d. random variables; the observed numbers $x_1,\dots,x_n$ are one realisation. A statistic is any function of the sample.

> **Formula (location and spread).** Sample mean $\bar X = \frac1n\sum X_i$. Sample SD $S_n = \sqrt{\frac1n\sum (X_i-\bar X)^2}$, corrected SD $`S_n^* = \sqrt{\frac{1}{n-1}\sum (X_i-\bar X)^2}`$. Coefficient of variation $V = S_n/\bar X$. $k$-th sample moment $m_k = \frac1n\sum X_i^k$.

Order statistics $`X_1^* \le \dots \le X_n^*`$ give the rest: the median is the middle element (average of the two middle ones for even $n$), the range is $`X_n^* - X_1^*`$, and the mode is the most frequent value.

> **Method (sample quantile by interpolation).** Rank $(n+1)z = e + t$ with $e$ integer and $0 \le t < 1$; then $`q_z = X_e^* + t\,(X_{e+1}^* - X_e^*)`$. Quartiles are $Q_1 = q_{1/4}$, $Q_2 = q_{1/2}$, $Q_3 = q_{3/4}$ and $IQR = Q_3 - Q_1$.

> **Example.** Sorted data 2, 3, 5, 8, 9, 12, 15 ($n = 7$). For $Q_1$ the rank is $8 \cdot \tfrac14 = 2$, so $Q_1 = 3$. Median $= 8$. For $Q_3$ the rank is 6, so $Q_3 = 12$. $IQR = 9$, the fences are $3 - 13.5 = -10.5$ and $12 + 13.5 = 25.5$, so no point is an outlier.

> **Definition (boxplot).** Box from $Q_1$ to $Q_3$ with a line at the median; whiskers go to the most extreme data still within $`1.5\,IQR`$ of the box; points beyond are drawn as outliers.

> **Theorem (Glivenko-Cantelli).** The empirical distribution function $`F_n(x) = \frac1n \#\{i : X_i < x\}`$ converges to the true $F$ uniformly in $x$, with probability 1.

## Unbiased estimators

> **Definition.** An estimator $T(X)$ of $\theta$ is unbiased if $`E\,T(X) = \theta`$ for every possible value of $\theta$.

To check it, compute $`E\,T`$ with linearity and compare with $\theta$. If $`E\,T = a\theta + b`$, then $(T - b)/a$ is unbiased. This works for single observations, averages of a few observations, the sample mean, and a uniform variable on $[0,\theta]$ (built from $\bar X$).

> **Example.** Let $X_i$ have mean $m$. $T = X_1 + X_2$ has $ET = 2m$, so it is biased; $T/2$ is unbiased. For $X_i$ uniform on $[1,\theta]$, $E\bar X = (1+\theta)/2$, so $2\bar X - 1$ is an unbiased estimator of $\theta$.

> **Note.** Every single $X_i$ and every average of them is unbiased for the mean; unbiased does not mean good. $\bar X$ wins because its variance $\sigma^2/n$ shrinks with $n$.

## Maximum likelihood

> **Definition (likelihood).** $L(\theta; x) = \prod_{i} f_\theta(x_i)$ for a density, or $\prod_i P_\theta(X_i = x_i)$ for a discrete distribution. The log-likelihood is $l(\theta;x) = \ln L(\theta;x)$.

The ML estimate $\hat\theta$ is the parameter value under which the observed data are most likely. The log turns the product into a sum and has the same maximiser, so we differentiate $l$ instead of $L$.

> **Method (ML).** 1) Write $L$ as a product over the sample. 2) Take the log and simplify. 3) Solve $\partial l / \partial\theta = 0$ (one equation per parameter). 4) Check it is a maximum (sign of the second derivative, or the shape of $l$). 5) If $L$ is not differentiable in $\theta$ or the support depends on $\theta$, maximise directly instead of using derivatives.

> **Example (grouped discrete data).** $P(X=0) = \theta$, $P(X=1) = 1-\theta$, and in 10 draws we see six 0s and four 1s. $l = 6\ln\theta + 4\ln(1-\theta)$, $l' = 6/\theta - 4/(1-\theta) = 0$, so $\hat\theta = 0.6$. With a frequency table, each value contributes its log-probability times its frequency.

> **Example (continuous).** Density $f(x) = \theta x^{\theta-1}$ on $(0,1)$. $l = n\ln\theta + (\theta-1)\sum\ln x_i$, $l' = n/\theta + \sum \ln x_i = 0$, so $\hat\theta = -n / \sum\ln x_i$.

> **Example (support depends on the parameter).** $X_i$ uniform on $[0,\theta]$: $L = \theta^{-n}$ if $\theta \ge \max x_i$, else 0. $L$ decreases in $\theta$, so the best allowed value is $\hat\theta = \max x_i$. Setting a derivative to zero would find nothing here.

> **Theorem (invariance).** If $\hat\theta$ is the ML estimate of $\theta$, then $g(\hat\theta)$ is the ML estimate of $g(\theta)$.

Standard results worth remembering: binomial with known $m$ gives $\hat p = \bar x / m$; exponential gives $\hat\lambda = 1/\bar x$; normal with known $\sigma$ gives $\hat\mu = \bar x$. If the unknown is the lower end of the interval, the support depends on it, so the answer is an order statistic, not a derivative root.

> **Pitfall.** Drop factors that do not contain $\theta$ before differentiating, but do not drop the range condition: if the parameter sets where the density is non-zero, the derivative method fails.

## Method of moments

> **Method (moments).** 1) Compute theoretical moments $M_k(\theta) = E X^k$ as functions of the parameters. 2) Compute sample moments $m_k = \frac1n\sum x_i^k$ (with $m_1 = \bar x$). 3) Set $M_k(\theta) = m_k$ for as many $k$ as there are unknowns. 4) Solve the system.

> **Example.** Exponential: $EX = 1/\lambda = \bar x$ gives $\hat\lambda = 1/\bar x$, the same as ML. For a normal sample with both parameters unknown, $EX = \mu$ and $EX^2 = \sigma^2 + \mu^2$ give $\hat\mu = \bar x$ and $\hat\sigma^2 = m_2 - \bar x^2 = S_n^2$.

For a two-parameter uniform $[a,b]$: match $\frac{a+b}{2} = \bar x$ and the variance $\frac{(b-a)^2}{12} = S_n^2$, which gives $`a, b = \bar x \mp \sqrt3\,S_n`$. Compute both estimators on the same frequency table to see that they can differ.

> **Pitfall.** Moment estimates can fall outside the allowed parameter range (for example a negative probability) on small samples; ML respects the range by construction.

## Methods

- Describing data: sort, then mean, SDs, median, quartiles by interpolation, IQR and boxplot fences.
- Unbiasedness: compute $`E\,T`$ by linearity, rescale or shift to remove bias.
- ML, smooth case: log-likelihood, derivative equal to zero, check maximum.
- ML, support depends on the parameter: maximise $L$ directly, answer is a min or max of the sample.
- ML of a function of the parameter: plug $\hat\theta$ in (invariance).
- Method of moments: match the first $p$ theoretical and sample moments, solve for $p$ parameters.
