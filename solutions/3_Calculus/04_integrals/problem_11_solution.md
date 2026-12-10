# Exercise 11. Choose the Method First

## Question

For each integral, first write which method you choose and how you recognize it, and then compute:

1. $\int\sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.

## Solution

1. Substitute $u=3x$ because the sine argument is linear. Dividing by the inner slope gives $-\cos(3x)/3+C$.
2. On $x>0$, use parts because differentiating $\ln x$ simplifies the product. With $dv=x\,dx$, the result is $(x^2/2)\ln x-\int x/2\,dx=(x^2/2)\ln x-x^2/4+C$.
3. Substitute $u=x^2+1$ because $du=2x\,dx$. The integral becomes $(1/2)\int u^{-1/2}\,du=\sqrt{x^2+1}+C$.
