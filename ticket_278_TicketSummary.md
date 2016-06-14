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
* script used to plot: raijin6:/home/548/jtl548/da/var_diag/convergence/scripts/python/J_gradJ.py

Following shows the 3 penalties: total, background and observation,

![penalties.png](/ticket/278/TicketSummary/penalties.png)

Norms of the gradients of corresponding penalty functions are,
 
![norm_grad_penalties.png](/ticket/278/TicketSummary/norm_grad_penalties.png)

I don't understand the plots at all:

   * Why does the observation cost dominate the total cost?
   * Why at certain iterations the cost and the norm of its gradient increase?
      * At its face value it suggests that the minimisation moved away from a local minimum. So this means at that iteration the direction and step size were "wrong" and so this resulted in an increase in Jo,
```
Sum[(modelob[i]-ob[i]^T) R^-1 (modelob[i]-ob[i]),{i,0,num_obs}]
```
        modelobs and modelob!^T are computed by PF and its adjoint. Does this suggest any problem with the linearised models?
   * What is the effect of mis-specified background error covariance on convergence?
 
### Single observation test

In order to simplify the problem I have carried out a single-observation test.

[An instruction from Sun on how to set up a single-ob test](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TicketSummary/SingleObTest_InstructionFromSun#)

```
From: Xudong Sun 
Sent: Friday, 10 June 2016 1:53 PM
To: Jin Lee
Subject: PseudoOb study [SEC=UNCLASSIFIED]

Hi Jin:
Example is: /home/548/xds548/cylc-run/u-ad040/app/gl_var_anal_high/2rose-app.confplot

I have found that you need following to make it work.

In VAR ENV.:
VAR_VARBC=false
VAR_MAIN_VARIANT=VAR4D_PseudoOb

In VAR name list
[namelist:var_penandgradnl]
PseudoObN=1
PseudoObRow=250
PseudoObPt=250
PseudoObTS=
PseudoObLevel=1
PseudoObY=20
PseudoObErr=
PseudoObPGE=
PseudoObLatestPGE=(
PseudoObPdBad=
PseudoObField="u"

Which set up the location, variable, obs error and which field.
(if guessmode=2, you need to remove it).


Sun
```

My set-up,

   * suite ID: u-ae207
# Attachments

- [norm_grad_penalties.n108.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/norm_grad_penalties.n108.png)
- [norm_grad_penalties.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/norm_grad_penalties.png)
- [penalties.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/penalties.png)
- [penalty.n108.png](https://accessdev.nci.org.au/trac/attachment/ticket/278/TicketSummary/penalty.n108.png)
