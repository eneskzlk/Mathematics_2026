# Exercise 10. A Cable Through Water and Land

## Question

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

## Solution

Let $x$ be the downstream distance from the point directly opposite $A$ to the landing, and let $k>0$ be the land cost per meter. The underwater length is $\sqrt{100^2+x^2}$ and land length $500-x$ for $0\le x\le500$. Landings outside this segment can only add length relative to an endpoint. The cost is $C=k(2\sqrt{10000+x^2}+500-x)$. Its derivative is $k(2x/\sqrt{10000+x^2}-1)$, strictly increasing because $C''=20000k/(10000+x^2)^{3/2}>0$. Solving $2x=\sqrt{10000+x^2}$ gives $x=100/\sqrt3$ m. Lay $200/\sqrt3$ m underwater and $500-100/\sqrt3$ m on land, costing $k(500+100\sqrt3)$.
