# Exercise 2. Different Growth Rates

## Question

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

Dividing by $n^2$ gives $(3/n+1/n^2)/(1+4/n^2)\to0$ and $(2n-1/n)/(5+1/n^2)\to+\infty$. At positive infinity a rational function behaves like the ratio of leading coefficients times the power corresponding to the degree difference. Equal degrees give a finite nonzero ratio; a larger numerator degree gives unbounded magnitude with the leading sign.
