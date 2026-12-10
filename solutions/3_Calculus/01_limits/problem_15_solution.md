# Exercise 15. Observation Versus Proof

## Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

Choose $a_n=(2/3)^n$ and the function from Exercise 7.

| $n$ | 1 | 2 | 5 | 10 | 20 |
|---|---:|---:|---:|---:|---:|
| $a_n$ | 0.666667 | 0.444444 | 0.131687 | 0.017342 | 0.000301 |

| $x$ | 2.9 | 2.99 | 2.999 | 3.001 | 3.01 | 3.1 |
|---|---:|---:|---:|---:|---:|---:|
| $f(x)$ | 1.9 | 1.99 | 1.999 | 2.001 | 2.01 | 2.1 |

The geometric decay proves $a_n\to0$. Cancellation gives $f(x)=x-1$ away from $3$, so $|f(x)-2|=|x-3|\to0$ from either side. The finite tables and sketches illustrate these arguments but do not bound every subsequent or nearby value.

![Sketch for exercise 15](figures/exercise_15.svg)
