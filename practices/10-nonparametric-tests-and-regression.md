# 10 - Nonparametric Tests and Linear Regression

> Summary of practice class 10 of Probability and Statistics. Not official material.

The earlier tests asked about a mean. The chi-square tests ask about a whole distribution: does it have a given shape, are two attributes related, do two samples behave alike? All of them compare counts we saw with counts we would expect. The class ends with fitting a straight line.

## The common idea

> **Formula (chi-square statistic).** $T = \sum \dfrac{(\text{observed}-\text{expected})^2}{\text{expected}}$. If $H_0$ holds, $T$ follows approximately a $\chi^2$ distribution. Large $T$ means a bad fit, so the critical region is always on the right: reject if $`T > \chi^2_{df;\,1-\alpha}`$.

The tests differ only in how the expected counts and the degrees of freedom are found.

> **Rule (small classes).** The approximation needs expected counts of about 5 or more. Merge neighbouring classes until that holds, and count the classes **after** merging.

## Goodness of fit

> **Method (pure).** The distribution is fully given. Expected count of class $j$ is $np_j$, degrees of freedom $r-1$ for $r$ classes.

> **Method (estimated).** Only the family is given. Estimate the $s$ unknown parameters by maximum likelihood, compute the class probabilities with them, and use $r-1-s$ degrees of freedom.

For a binomial family with known size $k$, the estimate is the average count divided by $k$: $\hat p = \bar x/k$.

> **Example (pure).** A die shows 8, 12, 9, 11, 14, 6 in 60 rolls. Each face is expected 10 times. $T = \frac{4+4+1+1+16+16}{10} = 4.2$, and $\chi^2_{5;0.95} = 11.07$: the die may be fair.

> **Example (same data, two questions).** Values 0, 1, 2 appear 30, 40, 30 times. Under Bin(2, 0.5) we expect 25, 50, 25, so $T = 1+2+1 = 4$. If $p=0.5$ was given, $df = 2$ and the limit is 5.99: keep $H_0$. If $p$ was unknown, the estimate is also $\hat p = \frac{40+2\cdot 30}{2\cdot 100} = 0.5$ and $T$ is the same, but $df = 1$ with limit 3.84: reject. Losing a degree of freedom changed the decision.

> **Mistake.** R's `chisq.test(x, p = ...)` does not know that you estimated a parameter. Compute $T$ and use `1 - pchisq(T, df)` with your own $df$.

## Independence of two attributes

Each observation falls into row $i$ and column $j$ of a contingency table. If the attributes do not influence each other, the cell probability is the product of the row and column probabilities.

> **Formula.** Expected cell count $= \dfrac{\text{row sum}\cdot\text{column sum}}{n}$, degrees of freedom $(r-1)(s-1)$.

> **Formula (2 x 2 table with cells $a,b$ over $c,d$).** $`T = \dfrac{n\,(ad-bc)^2}{(a+b)(c+d)(a+c)(b+d)}`$ with $df = 1$.

> **Example.** Cells 30, 10 over 20, 40 ($n=100$). $`T = \frac{100\,(1200-200)^2}{40\cdot 60\cdot 50\cdot 50} = 16.7 > 3.84`$, so the attributes are related.

## Homogeneity of two samples

Now there are two separate samples of sizes $n$ and $m$, sorted into the same $r$ classes with counts $\nu_i$ and $\mu_i$. $H_0$ says both come from the same distribution.

> **Formula.** $T = nm\displaystyle\sum_{i=1}^{r} \frac{(\nu_i/n-\mu_i/m)^2}{\nu_i+\mu_i}$ with $df = r-1$.

> **Example.** Counts 20, 30 and 30, 20, so $n=m=50$. $T = 2500\left(\frac{0.2^2}{50}+\frac{0.2^2}{50}\right) = 4.0 > 3.84$: the distributions differ.

> **Note.** Writing the two samples as two rows of a table and running the independence test gives the same number, so `chisq.test(rbind(a, b))` solves both. The sample sizes may differ, which is why shares are compared and not raw counts.

## Correlation and regression line

> **Formula.** With $S_{xx} = \sum(x_i-\bar x)^2$, $S_{yy} = \sum(y_i-\bar y)^2$ and $S_{xy} = \sum(x_i-\bar x)(y_i-\bar y)$, the empirical correlation is $r = \dfrac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}$.

The model is $y_i = a + bx_i + \varepsilon_i$, where the errors have mean 0 and the same variance $\sigma^2$. Least squares picks the line with the smallest sum of squared vertical distances.

> **Formula (estimates).** $\hat b = S_{xy}/S_{xx}$ and $\hat a = \bar y - \hat b\bar x$, so the line passes through $(\bar x,\bar y)$. Residuals: $\hat\varepsilon_i = y_i-\hat a-\hat b x_i$.

> **Formula (quality).** $\hat\sigma^2 = \dfrac{\sum\hat\varepsilon_i^2}{n-2}$, $D^2(\hat b) = \dfrac{\sigma^2}{S_{xx}}$, $D^2(\hat a) = \sigma^2\left(\dfrac1n+\dfrac{\bar x^2}{S_{xx}}\right)$, and $R^2 = 1-\dfrac{\sum\hat\varepsilon_i^2}{S_{yy}} = r^2$.

$R^2$ is the share of the spread of $y$ that the line explains; 1 means all points are on it.

> **Example.** Points (0,1), (1,3), (2,4), (3,6): $\bar x = 1.5$, $\bar y = 3.5$, $S_{xx} = 5$, $S_{xy} = 8$. So $\hat b = 1.6$, $\hat a = 1.1$, and the prediction at $x=4$ is 7.5. The residuals are $-0.1, 0.3, -0.3, 0.1$, their squares sum to 0.2, $\hat\sigma^2 = 0.1$, and $R^2 = 1-0.2/13 = 0.985$.

## The same in R

```
O <- c(8, 12, 9, 11, 14, 6)
chisq.test(O, p = rep(1/6, 6))        # pure goodness of fit
chisq.test(matrix(c(30, 20, 10, 40), nrow = 2), correct = FALSE)
m <- lm(y ~ x); coef(m)               # intercept and slope
predict(m, data.frame(x = 4))
summary(m); residuals(m); vcov(m)     # errors, R^2, variances
```
`matrix()` fills by column; add `byrow = TRUE` to type a table row by row.

## Methods

- 5.1 defects per sample: binomial goodness of fit, a) with a given $p$, b) with $p$ estimated (one degree of freedom less); merge the rare classes.
- 5.2 temperature and precipitation: independence test on a 3 x 3 table, $df = 4$.
- 5.3 two dice: homogeneity test, $df = 5$.
- 5.4 five points: regression line, prediction, residuals and variances in R.
