# Exercise 13. A Multi-Layer Composition

## Question

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

Evaluation proceeds from $x$ to $x^2$, then to $\sin(x^2)$ and finally to its exponential. Differentiating the full expression first applies the outer derivative, then recursively differentiates its argument. Multiplying the three local rates gives $f'(x)=e^{\sin(x^2)}\cos(x^2)\,2x$.
