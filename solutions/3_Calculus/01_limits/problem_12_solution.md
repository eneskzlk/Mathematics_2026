# Exercise 12. Exponential Function Limit

## Question

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

Put $u=3x$. The base is positive near zero, and the expression is $((1+u)^{1/u})^3$. Its inner logarithm is $\ln(1+u)/u\to1$ from either side. The inner limit is the continuous-variable version of Exercise 5, so the result is $e^3$.
