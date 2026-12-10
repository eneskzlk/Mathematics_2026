# Exercise 15. Find the Error in the Monotonicity Analysis

## Question

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

Zeros divide the domain into candidate sign intervals but do not determine the signs. For $x<-1$ both factors are negative; for $-1<x<1$ their signs differ; for $x>1$ both are positive. The proposed chart reverses every sign.

| Test point | $-2$ | $0$ | $2$ |
|---|---:|---:|---:|
| $f'(x)$ | $9$ | $-3$ | $9$ |

The function increases on $(-\infty,-1)$ and $(1,\infty)$ and decreases on $(-1,1)$. The sign changes give a local maximum $(-1,2)$ and local minimum $(1,-2)$.
