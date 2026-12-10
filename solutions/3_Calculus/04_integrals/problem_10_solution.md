# Exercise 10. Definite Integral and Checking the Result

## Question

Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_0^2(x^2+1)\,dx,
$$

using

$$
1\le x^2+1\le5
$$

on $[0,2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

## Solution

Multiplying the height bounds by the interval length gives $2\le I\le10$. The antiderivative $x^3/3+x$ gives $I=8/3+2=14/3$, inside the predicted range. The bounds detect a negative answer or an implausibly large magnitude, though an in-range answer can still be wrong.
