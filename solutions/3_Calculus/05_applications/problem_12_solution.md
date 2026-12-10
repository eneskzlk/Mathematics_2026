# Exercise 12. Complete Model and Computer Verification

## Question

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

## Solution

Let $x$ be the perpendicular depth and $y$ the length parallel to the wall, both in meters. The area is $xy$. An optimum uses the full budget since either dimension could otherwise be increased. Thus $600x+500y=30000$, giving $y=60-1.2x$ and $0<x<50$.

The objective is $A(x)=60x-1.2x^2$ in square meters. Its derivative $60-2.4x$ vanishes at $x=25$, and $A''=-2.4<0$ guarantees a unique maximum. The room should extend $25$ m from the wall and $30$ m along it. This gives $750$ square meters at cost $600(25)+500(30)=30000$ PLN.

Selecting the dimensions, counting the two perpendicular sides and excluding the existing wall form the modeling step. Eliminating $y$, differentiating and testing the critical point are the calculation. The graph and computed samples below verify the analytical result.

![Sketch for exercise 12](figures/exercise_12.svg)

| Depth (m) | Parallel side (m) | Area (square meters) |
|---:|---:|---:|
| 23 | 32.4 | 745.2 |
| 24 | 31.2 | 748.8 |
| 25 | 30.0 | 750.0 |
| 26 | 28.8 | 748.8 |
| 27 | 27.6 | 745.2 |
