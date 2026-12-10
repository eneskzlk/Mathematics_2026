# Exercise 11. An n-th Root

## Question

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

Factor $5^n$ inside the root to obtain $5(1+(2/5)^n)^{1/n}$. The second factor lies between $1$ and $2^{1/n}$, both tending to $1$, giving limit $5$. The dominant term is exponential, so factoring it before taking the root extracts its base.
