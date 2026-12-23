# 02 - Expected Value, Distributions and Limit Theorems

> Summary of practice class 02 of Probability and Statistics. Not official material.

This class covered random variables and their expected value and variance, the standard discrete and continuous distributions, densities and distribution functions, independence and covariance, the Markov and Chebyshev inequalities, and the law of large numbers and central limit theorem.

## Random variables, expectation, variance
A random variable is a function $X : \Omega \to \mathbb{R}$, not a number. It is *discrete* if it takes finitely or countably many values.

> **Definition.** Discrete: $EX = \sum_k x_k p_k$ and $EX^2 = \sum_k x_k^2 p_k$. With density $f$: $`EX = \int_{-\infty}^{\infty} x f(x)\,dx`$.

> **Formula.** $E(aX + b) = aEX + b$, $E(X + Y) = EX + EY$ (always). $D^2X = E(X - EX)^2 = EX^2 - (EX)^2$, $DX = \sqrt{D^2X}$, $D^2(aX + b) = a^2 D^2X$.

> **Method (indicators).** To get the expected *number* of something, write it as $I_1 + \dots + I_n$ with $`I_j \in \{0, 1\}`$, then $E = \sum_j P(I_j = 1)$. Dependence between the $I_j$ does not matter.

> **Example (indicators).** 6 couples, 4 of the 12 people are picked at random. A fixed couple is fully picked with probability $\binom{10}{2}/\binom{12}{4} = 1/11$, so the expected number of complete couples is $6/11$.

> **Example (size bias).** Two groups of 10 and 30 students. A random *group* has mean size 20, but a random *student* is in a group of expected size $\frac{10 \cdot 10 + 30 \cdot 30}{40} = 25$: weight each size by the share of students in it.

> **Example (lottery sum).** 3 numbers drawn from $1..20$: each drawn number alone is uniform on $1..20$ with mean $10.5$, so the expected sum is $31.5$ by linearity.

## Discrete distributions
| Name | $P(X = k)$ | $EX$ | $D^2X$ |
|---|---|---|---|
| Indicator $(p)$ | $p$ for 1, $1 - p$ for 0 | $p$ | $p(1-p)$ |
| Binomial $(n, p)$ | $\binom{n}{k} p^k (1-p)^{n-k}$, $k = 0..n$ | $np$ | $np(1-p)$ |
| Poisson $(\lambda)$ | $\frac{\lambda^k}{k!} e^{-\lambda}$, $k = 0, 1, \dots$ | $\lambda$ | $\lambda$ |
| Geometric $(p)$ | $p(1-p)^{k-1}$, $k = 1, 2, \dots$ | $1/p$ | $(1-p)/p^2$ |
| Hypergeometric $(N, M, n)$ | $\binom{M}{k}\binom{N-M}{n-k}/\binom{N}{n}$ | $nM/N$ | $n\frac{M}{N}(1 - \frac{M}{N})\frac{N-n}{N-1}$ |

Binomial = number of successes in $n$ independent trials; hypergeometric = number of marked items in a sample *without* replacement (lottery hits); Poisson = count of rare events, with $\lambda$ the mean count (limit of the binomial with $np = \lambda$).

> **Example (Poisson from one value).** Half of the samples contain no particle: $e^{-\lambda} = 1/2$, so $\lambda = \ln 2 \approx 0.69$. Then $P(X > 1) = 1 - e^{-\lambda}(1 + \lambda) \approx 0.15$, $EX = \ln 2$ and $DX = \sqrt{\ln 2} \approx 0.83$.

## Densities and distribution functions
> **Definition.** $F(x) = P(X < x)$. $X$ has density $f$ if $`F(x) = \int_{-\infty}^x f(t)\,dt`$; then $f = F'$, $f \ge 0$, $\int f = 1$ and $P(X = x) = 0$ for every point.

> **Rule.** Because points have probability 0: $P(a < X < b) = P(a \le X \le b) = F(b) - F(a)$. A distribution function is non-decreasing, left-continuous, and goes from 0 to 1.

> **Method (unknown constant).** Use the normalisation: $\int f = 1$, or $F = 1$ at the right end of the range. Then integrate $f$ to get $F$ (or differentiate $F$), and clip intervals to the range.

> **Example.** $f(x) = x/8$ on $[0, c]$: $`\int_0^c x/8\,dx = c^2/16 = 1`$ gives $c = 4$ and $F(x) = x^2/16$ there. If instead $`F(y) = c\,y^4`$ on $(0, 2)$, then $c = 1/16$ and $P(-1 < Y < 1) = F(1) = 1/16$.

> **Example (geometric probability).** A point uniform in a disk of radius 2, $Z$ = distance from the centre. $P(Z < z)$ = area ratio $= z^2/4$, so $f(z) = z/2$ on $[0, 2]$ and $`EZ = \int_0^2 z^2/2\,dz = 4/3`$.

## Continuous distributions
| Name | Density | $F(x)$ | $EX$ | $D^2X$ |
|---|---|---|---|---|
| Uniform $U[a, b]$ | $\frac{1}{b-a}$ on $[a, b]$ | $\frac{x-a}{b-a}$ | $\frac{a+b}{2}$ | $\frac{(b-a)^2}{12}$ |
| Exponential $(\lambda)$ | $\lambda e^{-\lambda x}$, $x \ge 0$ | $1 - e^{-\lambda x}$ | $1/\lambda$ | $1/\lambda^2$ |
| Normal $N(m, \sigma^2)$ | bell curve | $\Phi(\frac{x-m}{\sigma})$ | $m$ | $\sigma^2$ |
| Gamma $(\alpha, \lambda)$ | $\frac{\lambda^\alpha x^{\alpha-1} e^{-\lambda x}}{\Gamma(\alpha)}$ | no closed form | $\alpha/\lambda$ | $\alpha/\lambda^2$ |

> **Rule (normal).** $X \sim N(m, \sigma^2) \Rightarrow (X - m)/\sigma \sim N(0, 1)$, and $\Phi(-z) = 1 - \Phi(z)$. A quantile: solve $\Phi(\frac{t-m}{\sigma}) = p$ with the inverse table, e.g. $\Phi^{-1}(0.1) = -1.28$.

> **Example (exponential).** Mean lifetime 2000 hours, so $\lambda = 1/2000$. $P(X < 1000) = 1 - e^{-0.5} \approx 0.39$, $P(X > 3000) = e^{-1.5} \approx 0.22$. The time by which 25% have failed: $1 - e^{-t/2000} = 0.25$, $t = -2000 \ln 0.75 \approx 575$ hours.

> **Example (normal).** $X \sim N(50, 4^2)$: $P(52 < X < 58) = \Phi(2) - \Phi(0.5) \approx 0.977 - 0.691 = 0.286$. Warranty for lifetimes $N(8, 1.5^2)$ years with at most 5% failing inside it: $(t - 8)/1.5 = -1.645$, so $t \approx 5.5$ years.

> **Example (moment).** $X \sim U[0, 3]$: $EX = 1.5$, $EX^2 = D^2X + (EX)^2 = 0.75 + 2.25 = 3$, so $E(X - 1)^2 = EX^2 - 2EX + 1 = 1$.

## Independence and covariance
> **Definition.** $X_1, \dots, X_n$ are independent if $P(X_1 \in I_1, \dots, X_n \in I_n) = \prod_i P(X_i \in I_i)$ for all intervals; equivalently the joint distribution function, pmf or density factors into the marginals.

> **Formula.** $`\mathrm{cov}(X, Y) = E[(X - EX)(Y - EY)] = E(XY) - EX\,EY`$, $`R(X,Y) = \frac{\mathrm{cov}(X,Y)}{DX\,DY}`$, and $`D^2(aX + bY) = a^2 D^2X + b^2 D^2Y + 2ab\,\mathrm{cov}(X, Y)`$.

Independent implies covariance 0 (not conversely). Sums and linear combinations of independent normals are normal.

> **Example.** $X \sim N(1, 2^2)$, $Y \sim N(4, 1)$ independent, $W = X - 2Y + 5$. $EW = 1 - 8 + 5 = -2$, $D^2W = 4 + 4 \cdot 1 = 8$ (the minus sign is squared away). $P(W \le 0) = \Phi(2/\sqrt{8}) \approx \Phi(0.71) \approx 0.76$.

> **Example (variance 1).** $X = \pm 1$ with probability $1/2$ each has finitely many values and $D^2X = 1$; a Poisson(1) variable has infinitely many values and also variance 1.

## Inequalities and limit theorems
> **Theorem (Markov).** $X \ge 0$, $\varepsilon > 0$: $P(X \ge \varepsilon) \le EX / \varepsilon$.

> **Theorem (Chebyshev).** $P(|X - EX| \ge \varepsilon) \le D^2X / \varepsilon^2$.

Both give only upper bounds, valid for every distribution; Chebyshev is usually sharper because it uses the variance. To use it for a one-sided question, enlarge the event: $P(X \ge EX + t) \le P(|X - EX| \ge t)$.

> **Example.** $X \ge 0$ with $EX = 4$, $DX = 2$. Markov: $P(X \ge 12) \le 1/3$. Chebyshev: $P(X \ge 12) \le P(|X - 4| \ge 8) \le 4/64 \approx 0.06$. Wire lengths with SD 0.1 m: $P(|X - m| \ge 0.5) \le 0.01/0.25 = 0.04$.

> **Theorem (LLN, CLT).** For i.i.d. $X_i$ with mean $m$ and variance $\sigma^2$: the average tends to $m$ with probability 1, and $\frac{X_1 + \dots + X_n - nm}{\sigma\sqrt{n}}$ is approximately $N(0, 1)$.

The CLT exercises (sum or average of many independent items) were marked as not part of the exam. The method: the average has mean $m$ and standard deviation $\sigma / \sqrt{n}$; standardise and read $\Phi$, or solve for $n$ and round up.

## Common mistakes
- Using the mean as the exponential parameter: mean 2000 means $\lambda = 1/2000$.
- Subtracting variances for $X - Y$: they add (for independent variables).
- Forgetting to clip an interval to the range of $X$ before using $F$.
- Treating "after time $t$" as $F(t)$ instead of $1 - F(t)$.
- Reading a Markov or Chebyshev bound as the exact probability.

## In one minute
- $EX$ by sum or integral; linearity always holds; $D^2X = EX^2 - (EX)^2$.
- Expected counts: sum of indicator probabilities.
- Know the tables: binomial, Poisson, geometric, hypergeometric; uniform, exponential, normal, gamma.
- Density questions: normalise to find the constant, $F$ by integrating, probabilities as $F(b) - F(a)$.
- Normal: standardise, use $\Phi(-z) = 1 - \Phi(z)$ and the inverse table for quantiles.
- Independent: means and variances of linear combinations follow from linearity and the $a^2$ rule.
- Markov and Chebyshev bound tails without knowing the distribution; the CLT approximates sums by a normal.
