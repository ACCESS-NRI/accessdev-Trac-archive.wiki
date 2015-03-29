# Using the Totalview debugger from cylc

It's quite simple to modify a job to run the model with the debugger. See au-aa118 for an example that runs the GA6 experiment with totalview. The idea is modify the suite so that it submits the job from an xterm on accessdev. This takes care of getting the display set correctly (original idea by Nick Hannah implemented in the 7.3 UMUI).

In the suite.rc file, add
```
        pre-command scripting = """
           .... 
           module load totalview
```
``` 
[[[environment]]]
          ROSE_LAUNCHER_PREOPTS = --debug
```
```
[[[job submission]]]
     command template = xterm -hold -e "qsub -v DISPLAY,PROJECT %s"
```
and add software=totalview to the job directives, e.g.
```
[[[directives]]]
            -l = 'walltime=1000,ncpus=16,mem=24gb,software=totalview'
```

There is one unfortunate complication from the way rose implements the ulimit option. Many suites have
```
[[environment]]]
   ROSE_LAUNCHER_ULIMIT_OPTS = -s unlimited
```
to pass a `ulimit -s unlimited` setting to the job. The way this is implemented interferes with launching the debugger. Instead, remove this option and add `ulimit -s unlimited` to `raijin:$HOME/.bashrc`.

cylc seems to show the debug job in the "ready submitting now" state rather than picking up that it is actually submitted. However it does detect when it starts to run and everything seems to work.

Note that this has only been tested on debugging suites that run a single task, though it should also work for debugging one task out of a set.

## Cylc 6

Cylc 6 submits jobs differently so requires a different configuration to run totalview. As above, except now use
```
[[[job submission]]]
       command template = "qsub -v DISPLAY,PROJECT '%(job)s'"
```

It seems this isn't sufficient to get the DISPLAY set properly. However starting an xterm in the cylc wrapper script works. At the moment this is done with an alternate wrapper `~access/bin/cylc_totalview`. To use this for a debug job, create `$HOME/.cylc/global.rc` with
```
[hosts]
     [[raijin.*]]
        cylc executable = /projects/access/bin/cylc_totalview
```

Only do this temporarily because I'm not sure how it will interact with other running suites.

**TODO** Check for ROSE_LAUNCHER_PREOPTS="--debug" in job before starting the xterm?

