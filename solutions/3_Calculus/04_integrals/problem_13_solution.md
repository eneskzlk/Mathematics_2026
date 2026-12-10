# Exercise 13. An Integral Depending on the Upper Limit

## Question

Let

$$
F(x)=\int_0^x(t^2+1)\,dt.
$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

## Solution

Evaluating at the bounds gives $F(x)=x^3/3+x$, hence $F'(x)=x^2+1$, the integrand at the upper endpoint. For a small positive increment $h$, the added area is a strip of width $h$. Its average height approaches $x^2+1$ by continuity, so the area change divided by $h$ approaches that same height.
