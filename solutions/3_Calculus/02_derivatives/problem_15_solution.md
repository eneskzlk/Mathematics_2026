# Exercise 15. The Difference Quotient as a Check of the Derivative

## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

Choose $f(x)=x^2$ at $x_0=1$, where $f'(1)=2$. For nonzero $h$, $((1+h)^2-1)/h=2+h$. The three requested quotients are $3$, $2.1$, and $2.01$. The exact identity proves convergence to $2$ for every approach to zero; the three values illustrate only one finite sample.
