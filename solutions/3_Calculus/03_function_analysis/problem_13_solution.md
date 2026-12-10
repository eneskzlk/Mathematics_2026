# Exercise 13. A Logarithm and an Asymptote

## Question

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Solution

The domain is $(0,\infty)$, with zero at $1$, negative values before it and positive values after it. At $0^+$ the function tends to $-\infty$, giving a vertical asymptote; at infinity it tends to $0^+$ since the logarithm grows more slowly than $x$. Its derivative $(1-\ln x)/x^2$ changes from positive to negative at $e$, giving the global maximum $(e,1/e)$ and no minimum. The second derivative $(2\ln x-3)/x^3$ changes from negative to positive at $e^{3/2}$, giving inflection ordinate $3/(2e^{3/2})$. The intercept, asymptotes, turning point and change of curvature fix the qualitative sketch.

![Sketch for exercise 13](figures/exercise_13.svg)
