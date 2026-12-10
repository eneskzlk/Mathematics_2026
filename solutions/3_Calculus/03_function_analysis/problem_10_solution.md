# Exercise 10. Complete Function Analysis

## Question

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Solution

The denominator is always positive. The function is odd, vanishes only at zero, and tends to zero from below on the left and above on the right. Its derivative $(1-x^2)/(1+x^2)^2$ gives decrease on $(-\infty,-1)$, increase on $(-1,1)$, then decrease on $(1,\infty)$. The absolute minimum is $(-1,-1/2)$ and maximum $(1,1/2)$. The second derivative is $2x(x^2-3)/(1+x^2)^3$. It is positive on $(-\sqrt3,0)$ and $(\sqrt3,\infty)$ and negative on the other two intervals. The inflections are $(-\sqrt3,-\sqrt3/4),(0,0),(\sqrt3,\sqrt3/4)$.

![Sketch for exercise 10](figures/exercise_10.svg)
