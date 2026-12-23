# Midterm Practice Problems 2 - Solution

> Solution to the practice problems.

## Problem 1 - lottery

```math
P = \frac{\text{favourable outcomes}}{\text{total outcomes}} = \frac{\binom{6}{3}\binom{12}{3}}{\binom{18}{6}} = 0.237, \qquad \binom nk = \frac{n!}{k!\,(n-k)!}
```

## Problem 2 - Bayes' theorem

```math
P(\text{Many Worlds}\mid\text{Success}) = \frac{P(\text{Success}\mid\text{Many Worlds})\,P(\text{Many Worlds})}{\sum_i P(\text{Success}\mid\text{Theory}_i)\,P(\text{Theory}_i)}
```

$$= \frac{0.6\cdot 0.12}{0.2\cdot 0.76+0.6\cdot 0.12+0.1\cdot 0.12} = 0.305$$

## Problem 3 - Poisson distribution

a) $EX = 14 = \lambda$, so

```math
P(X=12) = \frac{14^{12}}{12!}\,e^{-14} = 0.098
```

b) For 10 minutes $\lambda = \frac{14}{6} = \frac73 \approx 2.3$, so

$$P(X>2) = 1-P(X\le 2) = 1-P(X=0)-P(X=1)-P(X=2)$$

```math
= 1-e^{-7/3}-\frac{7/3}{1!}\,e^{-7/3}-\frac{(7/3)^2}{2!}\,e^{-7/3} = 0.413
```

## Problem 4 - density function

a) The density integrates to 1:

```math
\int_{-\infty}^{\infty} f(x)\,dx = \int_0^1 c\,x^2\,dx = \left[c\,\frac{x^3}{3}\right]_0^1 = \frac c3 = 1 \quad\Rightarrow\quad c = 3
```

b)

```math
P(X<0.1) = \int_0^{0.1} 3x^2\,dx = \left[x^3\right]_0^{0.1} = 0.1^3 = 0.001
```

c)

```math
EX = \int_0^1 3x^2\cdot x\,dx = 3\left[\frac{x^4}{4}\right]_0^1 = \frac34
```

## Problem 5 - exponential distribution

$EX = 10 = \frac1\lambda$, so $\lambda = \frac1{10}$.

a)

$$P(X<12) = 1-e^{-\frac{1}{10}\cdot 12} = 0.699$$

b) $P(X>t) = 0.01$, so $P(X\le t) = 0.99$:

```math
1-\left(1-e^{-t/10}\right) = 0.01 \;\Rightarrow\; e^{-t/10} = 0.01 \;\Rightarrow\; t = -10\,\ln 0.01 = 46.05
```

## Problem 6 - normal distribution

$X \sim N(1,\ 0.05^2)$

a)

$$P(X>1.1) = 1-F(1.1) = 1-\Phi\left(\frac{1.1-1}{0.05}\right) = 1-\Phi(2) = 1-0.9772 \approx 0.023$$

b) $P(X<t) = F(t) = 0.05$. Because $\Phi(-x) = 1-\Phi(x)$, we have $\Phi(-1.645) = 1-\Phi(1.645) = 0.05$, so

```math
\Phi\left(\frac{t-1}{0.05}\right) = \Phi(-1.645) \;\Rightarrow\; \frac{t-1}{0.05} = -1.645 \;\Rightarrow\; t = 1-0.05\cdot 1.645 = 0.918
```

## R functions

- $P(X\le t)$: `p` + name of the distribution
- $F^{-1}(t)$: `q` + name of the distribution
- $P(X=k)$ for a discrete random variable: `d` + name of the distribution
- $f(t)$ for a continuous random variable: `d` + name of the distribution
