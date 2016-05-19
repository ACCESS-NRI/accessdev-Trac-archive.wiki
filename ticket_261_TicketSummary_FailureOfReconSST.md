## Failure of ReconSST task

The stdout/stderr job logs from "UMRCF-wrapper.sh" are in the usual place,

   * accessdev:/home/548/jtl548/cylc-run/au-aa461/log/job/2015081406/ReconSST/01/job.out

   * accessdev:/home/548/jtl548/cylc-run/au-aa461/log/job/2015081406/ReconSST/01/job.err

The output from "stage_1_submit" is,

   * accessdev:/home/548/jtl548/cylc-run/au-aa461/log/job/2015081406/ReconSST/01/job.UM/xbjiq000.xbjiq.d16140.t143342.rcf.leave


The last lines of this UM output has,

```
...
+ /home/548/jtl548/umui_runs/xbjiq-140043340/umuisubmit_rcf
/jobfs/local/pbs/mom_priv/jobs/6374002.r-man2.SC[17]: /home/548/jtl548/umui_runs/xbjiq-140043340/umuisubmit_rcf: not found [No such file or directory]
+ CC=127
...
```


This indicates that for some reason the script, "umuisubmit_rcf" was deleted.
