**Methods**
To model viral load, mean receptor binding avidity, fitness, and case fatality risk from SEIRH model. 

Below is the system of ordinary differential equations for the SIRHS model:
For number of exposure, i = 1,
(dS_1)/dt=-(βS_0 I_total)/N+ ωR_0+ ωH_0

For i ≥ 2,
(dI_i)/dt=(βS_(i-1) I_total)/N- γI_i- σI_i
(dR_i)/dt=γI_i-ωR_i
(dH_i)/dt=σI_i-ωH_i
(dS_i)/dt=-(βS_(i-1) I_total)/N+ ωR_i+ ωH_i
where β is the transmission rate, 𝛾 is the recovery rate, 𝜎 is the hospitalization rate, and 𝜔 is the rate of waning immunity. 

The rate of change of the mean receptor binding avidity is therefore given by:
dV/ⅆt=k_v  (d((〖dI〗_tot⁄(dt))∕I_tot)/dV

Viral load, L,  is the amount of virus in an infected person’s blood, which is assumed to follow triangle distribution or normal distribution and is directly proportional to  infectivity. (Viral load is not directly proportional to disease severity):

 L(d,k)=(l/k)*Triangle(a,c,b),   eq1

where a, b, c are the lower bound, upper bound, and mode of the triangle distribution, l indicates maximum viral load, d is days since symptom onset, and k represents the immunity level when the more times of exposure, the lower the viral load and less the infectivity. The lower bound is the start day when viral load increases, upper bound is the date when viral load reduce to zero; whereas, mode is the date when the load reaches the maximum.

Viral load is associated with disease severity. Assume it follows non-linear relationship.

Probability of clinical visit for testing on day t after infected by a virus whose maximum viral load is l, p(t,l), is assumed to follow a similar relationship as infectivity except those people who are contact-traced before their symptom onsets:. 

 p(t,l)α L(d,k)  eq2

To refer to the delay between symptom onset and testing, it is assumed (wild guess) that a function of delay follows negative binomial distribution g2=negbin(r,p). Thus, duration(?) becomes testing

 duration(t,l)=negbin(r=1 ,p(t,l)),  eq3


Assuming testing is immediately followed by isolation, the proportion of cases that are not hospital isolated on day t is 1 – the fraction of cases that went to hospital for testing ∑_(d=0)^t▒〖duration(d,l).〗 The expected number of secondary infections is calculated as:

R(l)=∑_(t=0)^Tmax▒〖(1 – ∑_(d=0)^t▒duration(d,l) )× beta(t,l)〗,   eq4

Where Tmax is the date when viral load becomes zero.
   
Where R(l) is the fitness. Then the evolutionary rate (eq5) is proportional to (dR(l))/dl.
If you use continuous function you may have an analytical solution of this (dR(l))/dl.