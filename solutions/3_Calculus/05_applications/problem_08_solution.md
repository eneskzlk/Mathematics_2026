# Exercise 8. Number of Requests Handled by a Server

## Question

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t)=100+20t\quad [\mathrm{requests/min}],\qquad 0\le t\le5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Solution

Integrating the arrival rate gives $[100t+10t^2]_0^5=750$ requests. Dividing by $5$ minutes gives $150$ requests/min. This is midway between $r(0)=100$ and $r(5)=200$, as expected for linear growth.
