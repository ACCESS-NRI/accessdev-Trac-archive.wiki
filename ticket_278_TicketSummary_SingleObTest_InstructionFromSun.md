## Instruction from Sun on how to set up a single-observation test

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
