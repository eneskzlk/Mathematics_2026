# Exercise 5. The Classical Limit Leading to the Number $e$

## Question

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

Taking logarithms gives $n\ln(1+1/n)\to1$, since $\ln(1+u)/u\to1$ by the derivative of the logarithm at $1$. Exponentiation gives $e$. At $n=1,10,100,1000$ the terms are approximately $2,2.59374,2.70481,2.71692$, approaching $2.71828$. Finite samples cannot control the entire remaining tail.
