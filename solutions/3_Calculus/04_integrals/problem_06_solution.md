# Exercise 6. When Does a Logarithm Appear from an Integral?

## Question

Compute

$$
\int\frac{2x}{x^2+5}\,dx.
$$

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

## Solution

Set $u=x^2+5$, so $du=2x\,dx$ is exactly the numerator with its differential. The integral is $\int du/u=\ln|u|+C=\ln(x^2+5)+C$ because $u>0$. Differentiation returns $2x/(x^2+5)$.
