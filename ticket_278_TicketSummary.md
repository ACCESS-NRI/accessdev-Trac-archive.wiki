## Diagnosis of Inner Loop Minimisation in Global 4DVAR

### Introduction

#### Past study

Some papers of interest,

   * Courtier, Thepaut and Hollingsworth, 1994, QJ. A strategy for operational implementation of 4D-Var, using an incremental approach
   * Lawless and Nichols, 2006, MWR. Inner-Loop Stopping Criteria for Incremental Four-Dimensional Variational Data Assimilation

#### Related work

Xingbao has a ticket which documents his investigation of 4DVAR convergence for ACCESS-TCX (ticket #279).

#### Questions

As a preliminary to the main investigation the penalties and the norms of their gradients are plotting for a typical 4DVAR run.

* suite ID: u-ac651
* cycle time: 20150621T12
* resolution of PFM: N108 and N216
* script used to plot: raijin6:/home/548/jtl548/da/var_diag/convergence/scripts/python/pen_gradpen/J_gradJ.py

The first of the following 2 plots shows the values of 3 penalties (total, background and observation) as a function of inner loop iteration count for N216. The second, norms of the gradients of corresponding penalty functions:


![penalties.png, 15%](/ticket/278/TicketSummary/penalties.png, 15%) ![norm_grad_penalties.png, 15%](/ticket/278/TicketSummary/norm_grad_penalties.png, 15%)

Following shows same quantities but for N108:


![penalty.n108.png, 15%](/ticket/278/TicketSummary/penalty.n108.png, 15%) ![norm_grad_penalties.n108.png, 15%](/ticket/278/TicketSummary/norm_grad_penalties.n108.png, 15%)

Aspects of the plots I don't understand:

   * Why does the observation cost dominate the total cost?
   * At N216 why at certain iterations the cost and the norm of its gradient increase?
      * At its face value it suggests that the minimisation moved away from a local minimum. So this means at that iteration the direction and step size were "wrong" and so this resulted in an increase in Jo,
```
Sum[(modelob[i]-ob[i]^T) R^-1 (modelob[i]-ob[i]),{i,0,num_obs}]
```
        modelobs and modelob!^T are computed by PF and its adjoint. Does this suggest any problem with the linearised models?
   * What is the effect of mis-specified background error covariance on convergence?
 
### Single observation test

#### Background information

A single-observation test is a useful way to understand the characteristics of 4DVAR.

   * [An instruction from Sun on how to set up a single-ob test](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TicketSummary/SingleObTest_InstructionFromSun#)
   * VTDP 27 - Single Ob Tests with the VAR & AC Schemes

My set-up,

   * suite ID: u-ae207

### ToDo

* Try preliminary convergence plots for N106. J would be more smooth for the N106 resolution so search direction/step size would be less prone to be "caught" in "wrong" direction/step (?). So the cost function is more likely to decrease monotonically (?)# Attachments

- [norm_grad_penalties.n108.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/norm_grad_penalties.n108.png)
- [norm_grad_penalties.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/norm_grad_penalties.png)
- [penalties.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/penalties.png)
- [penalty.n108.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/penalty.n108.png)
