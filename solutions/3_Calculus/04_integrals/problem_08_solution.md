# Exercise 8. Choosing the Factors in Integration by Parts

## Question

Compute

$$
\int x\cos x\,dx.
$$

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

## Solution

Differentiating $x$ reduces it to $1$, while integrating cosine gives sine. Reversing the choices would introduce $x^2$. Parts therefore gives $x\sin x-\int\sin x\,dx=x\sin x+\cos x+C$. Differentiation cancels the extra sine terms.
