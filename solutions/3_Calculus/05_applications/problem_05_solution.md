# Exercise 5. Distance from Velocity

## Question

The velocity of a car during the first five seconds is described by the function

$$
v(t)=4t+2\quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

## Solution

Since velocity is the derivative of position, its integral equals the endpoint position difference. The velocity is positive throughout, so distance is $\int_0^5(4t+2)\,dt=[2t^2+2t]_0^5=60$ m. If the car reverses direction, integrate $|v|$ for total distance, splitting at sign changes; integrating $v$ still gives displacement.
