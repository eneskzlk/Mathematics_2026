# Exercise 7. Exponential Growth

## Question

Assume the model

$$
N(t)=N_0e^{kt},\qquad k>0.
$$

1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

## Solution

Differentiating $N_0e^{kt}$ gives $kN_0e^{kt}=kN(t)$. For a positive initial population, doubling over an interval $T$ requires $N(t+T)/N(t)=e^{kT}=2$. Thus $T=\ln2/k$. The starting population cancels because the model grows by a fixed multiplicative factor over any interval of a given length.
