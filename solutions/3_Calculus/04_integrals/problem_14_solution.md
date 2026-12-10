# Exercise 14. A Piecewise-Defined Function

## Question

Let

$$
f(x)=
\begin{cases}
x+1,&-1\le x<1, \\
2,&1\le x\le3.
\end{cases}
$$

Sketch the graph, decide where to split the integral, compute

$$
\int_{-1}^{3}f(x)\,dx
$$

and verify the result geometrically.

## Solution

The graph rises linearly from $(-1,0)$ to $(1,2)$ and stays horizontal through $(3,2)$. Split at $1$, where the rule changes. The first contribution is $[x^2/2+x]_{-1}^1=2$ and the second is $2(3-1)=4$, totaling $6$. Geometrically the triangle has area $2\cdot2/2=2$ and the rectangle area $2\cdot2=4$.

![Sketch for exercise 14](figures/exercise_14.svg)
