## Diagnosis of Inner Loop Minimisation in Global 4DVAR

### Introduction

#### Past study

Some papers of interest,

   * Courtier, Thepaut and Hollingsworth, 1994, QJ. A strategy for operational implementation of 4D-Var, using an incremental approach
   * Lawless and Nichols, 2006, MWR. Inner-Loop Stopping Criteria for Incremental Four-Dimensional Variational Data Assimilation

#### Questions

As a preliminary to the main investigation the penalties and the norms of their gradients are plotting for a typical 4DVAR run.

* suite ID: u-ac651
* cycle time: 20150621T12
* resolution of PFM: N216

Following shows the 3 penalties: total, background and observation,

![penalties.png](/ticket/278/TicketSummary/penalties.png)

Norms of the gradients of corresponding penalty functions are,
 
![norm_grad_penalties.png](/ticket/278/TicketSummary/norm_grad_penalties.png)

### Single observation test

In order to simplify the problem I have carried out a single-observation test,

suite ID: u-ae207



# Attachments

- [norm_grad_penalties.n108.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/norm_grad_penalties.n108.png)
- [norm_grad_penalties.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/norm_grad_penalties.png)
- [penalties.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/penalties.png)
- [penalty.n108.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/penalty.n108.png)
