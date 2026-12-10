# Exercise 15. Recovering a Function from Its Derivative and a Condition

## Question

The function $F$ satisfies

$$
F'(x)=2xe^{x^2}
$$

and

$$
F(0)=3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

## Solution

Substitute $u=x^2$, so $du=2x\,dx$ and $F=e^{x^2}+C$. The condition gives $1+C=3$, hence $F(x)=e^{x^2}+2$. The chain rule returns $2xe^{x^2}$ and substitution at zero returns $3$.
