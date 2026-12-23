# 04 - Expected Value and Continuous Distributions

> Summary of exercise sheet 04 of Probability and Statistics. Not official material.

This class is about expected value and variance, densities of continuous random variables, the named continuous distributions, independence and covariance, the Markov and Chebyshev bounds, and the two limit theorems.

## Expected value and variance

> **Definition.** For a discrete variable $EX = \sum_k x_k p_k$; for a variable with density $f$, $`EX = \int_{-\infty}^{\infty} x f(x)\,dx`$. In both cases $E g(X)$ is the same sum or integral with $g(x)$ in place of $x$.

> **Rule (linearity).** $E(aX+b) = aEX + b$ and $E(X+Y) = EX + EY$, even when $X$ and $Y$ are dependent.

> **Formula (variance).** $D^2X = E(X-EX)^2 = EX^2 - (EX)^2$, standard deviation $DX = \sqrt{D^2X}$, and $D^2(aX+b) = a^2 D^2X$.

Linearity is the main trick for "expected number of ..." questions: write the count as a sum of indicators $I_1 + \dots + I_n$ and add up the probabilities $P(I_j = 1)$. No joint distribution is needed.

> **Example.** Draw 3 cards without replacement from 10 cards, 4 of them red. Let $I_j$ be 1 if draw $j$ is red. Each draw on its own is red with probability $0.4$, so the expected number of red cards is $3 \cdot 0.4 = 1.2$.

Typical exercises: size-biased choice (a randomly chosen *student* lands in a big group more often, so weight each group size by its share of students), a number of successes (binomial), indicator sums, Poisson with given $P(X=0)$, and moments of simple variables.

## Discrete distributions to know

| Name | Values | $P(X=k)$ | $EX$ | $D^2X$ |
|---|---|---|---|---|
| Binomial $(n,p)$ | $0..n$ | $\binom{n}{k}p^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ |
| Poisson $(\lambda)$ | $0,1,\dots$ | $e^{-\lambda}\lambda^k/k!$ | $\lambda$ | $\lambda$ |
| Geometric $(p)$ | $1,2,\dots$ | $p(1-p)^{k-1}$ | $1/p$ | $(1-p)/p^2$ |
| Hypergeometric $(N,M,n)$ | $0..n$ | $\binom{M}{k}\binom{N-M}{n-k}/\binom{N}{n}$ | $nM/N$ | $n\frac{M}{N}(1-\frac{M}{N})\frac{N-n}{N-1}$ |

> **Example.** If $X$ is Poisson and $P(X=0) = 1/4$, then $e^{-\lambda} = 1/4$, so $\lambda = \ln 4$. Then $P(X > 1) = 1 - e^{-\lambda}(1+\lambda) = 1 - \tfrac14(1+\ln 4) \approx 0.40$, and $DX = \sqrt{\ln 4} \approx 1.18$.

## Densities and distribution functions

> **Definition.** $X$ is absolutely continuous with density $f$ if $`F(x) = P(X < x) = \int_{-\infty}^{x} f(t)\,dt`$. Then $f = F'$, $f \ge 0$, $\int f = 1$ and $P(X = x) = 0$ for every single point.

> **Rule.** Because single points have probability 0, $P(a < X \le b) = P(a \le X < b) = F(b) - F(a)$.

The typical "find $c$" exercise uses one condition: a density must integrate to 1, and a distribution function must reach 1 at the right end of the range.

> **Method (unknown constant).** 1) Write the normalising condition. 2) Solve for $c$. 3) Get $F$ by integrating $f$ (or $f$ by differentiating $F$). 4) Read probabilities as differences of $F$, clipping the interval to the range of $X$.

> **Example.** Let $`f(x) = c\,x`$ on $[0,2]$. Then $`\int_0^2 cx\,dx = 2c = 1`$, so $c = 1/2$ and $F(x) = x^2/4$ on $[0,2]$. Hence $P(-3 < X < 1) = F(1) - 0 = 1/4$.

For a geometric question like "how far is a random point in a disk from the centre?", find $F$ first by comparing areas, then differentiate.

> **Example.** Pick a point uniformly in a square of side 1 and let $Z$ be the larger of its two coordinates. $Z < z$ means both coordinates are below $z$, an area of $z^2$, so $F(z) = z^2$, $f(z) = 2z$ and $`EZ = \int_0^1 2z^2\,dz = 2/3`$.

## Continuous distributions to know

| Name | Density | $F(x)$ | $EX$ | $D^2X$ |
|---|---|---|---|---|
| Uniform $U[a,b]$ | $\frac{1}{b-a}$ on $[a,b]$ | $\frac{x-a}{b-a}$ on $[a,b]$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ |
| Exponential $Exp(\lambda)$ | $\lambda e^{-\lambda x}$, $x \ge 0$ | $1 - e^{-\lambda x}$ | $1/\lambda$ | $1/\lambda^2$ |
| Normal $N(m,\sigma^2)$ | $\frac{1}{\sqrt{2\pi}\sigma}$ $`\cdot\, e^{-\frac{(x-m)^2}{2\sigma^2}}`$ | via $\Phi$ | $m$ | $\sigma^2$ |
| Gamma $(\alpha,\lambda)$ | $\frac{\lambda^\alpha x^{\alpha-1}e^{-\lambda x}}{\Gamma(\alpha)}$, $x>0$ | no closed form | $\alpha/\lambda$ | $\alpha/\lambda^2$ |

> **Rule (standardising).** If $X \sim N(m,\sigma^2)$ then $(X-m)/\sigma \sim N(0,1)$, so $P(X < x) = \Phi\big(\frac{x-m}{\sigma}\big)$. Use $\Phi(-z) = 1 - \Phi(z)$ for negative arguments.

> **Pitfall.** The exponential is given by its mean in word problems: mean 6000 km means $\lambda = 1/6000$, not 6000. Also note $Exp$ is memoryless, which makes "fails after" questions one-liners.

> **Example.** Lifetime is exponential with mean 5 years. $P(X < 2) = 1 - e^{-2/5} \approx 0.33$. The time by which the first 10% have failed solves $1 - e^{-x/5} = 0.1$, so $x = -5\ln 0.9 \approx 0.53$ years.

> **Example.** Heights are $N(170, 10^2)$. $P(160 < X < 185) = \Phi(1.5) - \Phi(-1) = 0.9332 - 0.1587 \approx 0.77$. A cut-off $c$ with only 5% above it needs $(c-170)/10 = 1.645$, so $c \approx 186.5$.

Typical exercises: a uniform $F$, exponential waiting times with a quantile, normal probabilities, and a normal quantile for a warranty period.

## Independence and covariance

> **Definition.** $X_1,\dots,X_n$ are independent if the joint distribution function (or joint pmf, or joint density) factors into the product of the marginals.

> **Formula.** $`\mathrm{cov}(X,Y) = E(XY) - EX\,EY`$, correlation $`R(X,Y) = \frac{\mathrm{cov}(X,Y)}{DX\,DY}`$, and $`D^2(X+Y) = D^2X + D^2Y + 2\,\mathrm{cov}(X,Y)`$.

> **Pitfall.** Independent implies covariance 0, but covariance 0 does not imply independent. And for a difference the variances still add: $D^2(X-Y) = D^2X + D^2Y$ when independent.

A linear combination of independent normal variables is again normal, which is how 2.16 is solved: compute the new mean and variance, then standardise.

> **Example.** $X \sim N(1,4)$ and $Y \sim N(3,1)$ independent, $W = 2X - Y$. Then $EW = 2 - 3 = -1$ and $D^2W = 4\cdot 4 + 1 = 17$, so $P(W > 0) = 1 - \Phi(1/\sqrt{17}) \approx 1 - \Phi(0.24) \approx 0.40$.

## Bounds and limit theorems

> **Theorem (Markov).** For $X \ge 0$ and $\varepsilon > 0$: $P(X \ge \varepsilon) \le EX/\varepsilon$.

> **Theorem (Chebyshev).** For finite variance: $P(|X - EX| \ge \varepsilon) \le D^2X/\varepsilon^2$.

> **Theorem (LLN and CLT).** For i.i.d. $X_i$ with mean $m$ and variance $\sigma^2$, the average tends to $m$ with probability 1, and $\frac{X_1+\dots+X_n - nm}{\sigma\sqrt{n}}$ is approximately $N(0,1)$ for large $n$.

Markov and Chebyshev give an upper bound only; compare with the exact value when the distribution is known. The CLT turns questions about a sum or average of many independent items into a normal calculation.

> **Method (CLT).** 1) Sum $S_n$ has mean $nm$ and standard deviation $\sigma\sqrt n$ (an average has $m$ and $\sigma/\sqrt n$). 2) Standardise the bounds. 3) Read $\Phi$. 4) If $n$ is the unknown, set the standardised bound equal to the given quantile and solve for $n$, rounding up.

> **Example.** Parcels weigh on average 2 kg with standard deviation 0.5 kg; 100 parcels are loaded. $S$ has mean 200 and SD $0.5 \cdot 10 = 5$, so $P(S > 210) \approx 1 - \Phi(2) \approx 0.023$. Chebyshev alone would only say $P(|S-200| \ge 10) \le 25/100 = 0.25$.

> **Example.** How many items with SD 4 must be averaged so the average is within 1 of the mean with probability 0.95? Need $1 \cdot \sqrt n / 4 \ge 1.96$, so $n \ge 61.5$, i.e. $n = 62$.

## Methods

- Expected count: write it as a sum of indicators and use linearity.
- Unknown constant in $f$ or $F$: normalise to 1, then integrate or differentiate.
- Geometric probability: compute $F$ as an area ratio, then differentiate.
- Named distribution: identify it, translate the given mean to the parameter, use the table.
- Normal probability or quantile: standardise and use $\Phi$ (or its inverse).
- Linear combination: linearity for the mean, $a^2$ rule plus covariance for the variance.
- Sum of many i.i.d. items: CLT; for a guaranteed bound without a distribution: Markov or Chebyshev.
