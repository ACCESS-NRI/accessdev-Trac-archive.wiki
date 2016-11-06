# Using the Totalview debugger from cylc

These instructions are for cylc6. For cylc 5 see the earlier version https://accessdev.nci.org.au/trac/wiki/access/TotalviewCylc?version=2

It's quite simple to modify a suite to run the model with the debugger. See u-aa243 for an example that runs the GA6 N48 test with totalview. 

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
     command template = "qsub -v DISPLAY,PROJECT '%(job)s'"
```
and add software=totalview to the job directives, e.g.
```
[[[directives]]]
            -l walltime=1000
            -l ncpus=16
            -l mem=24gb
            -l software=totalview
```


For totalview to be able to open windows back on accessdev the ssh communication channel must be kept open. At the moment this requires an alternate wrapper script `~access/bin/cylc_totalview` which creates a persistent xmessage window before launching cylc on raijin. To use this for a debug job, on accessdev create `$HOME/.cylc/global.rc` with
```
[hosts]
     [[raijin.*]]
        cylc executable = /projects/access/bin/cylc_totalview
```

This script checks for the line
```
ROSE_LAUNCHER_PREOPTS="--debug"
```
in the suite.rc file before running xmessage so other non-debug suites should keep running without being affected. Unfortunately it's not possible to check this on a task level so every task in the suite will create a message window, even if that task isn't using the debugger. These have to be manually closed on task completion before the next task will run.

cylc seems to show the debug job in the "ready submitting now" state rather than picking up that it is actually submitted. However it does detect when it starts to run and everything seems to work.

## Issues
There is one unfortunate complication from the way rose implements the ulimit option. Many suites have
```
[[environment]]]
   ROSE_LAUNCHER_ULIMIT_OPTS = -s unlimited
```
to pass a `ulimit -s unlimited` setting to the job. The way this is implemented in `rose-mpi-launch` interferes with starting the debugger, leading to an error message like
```
At least one program wasn't a valid executable: /projects/access/apps/rose/2016.06.1/bin/rose-mpi-launch
```
Instead, remove this option and add `ulimit -s unlimited` to `raijin:$HOME/.bashrc`.

With newer versions of openmpi, the mpirun wrapper script interferes with launching the debugger.
The work-around is to use
```
[[environment]]]
   ROSE_LAUNCHER = mpiexec
```

This means that you lose mpirun's capability of choosing the correct version so you must make sure that the runtime job loads the exact same version of openmpi as the build job.

## Intel MPI

With Intel MPI use 
```
ROSE_LAUNCHER_PREOPTS="-tv"
ROSE_LAUNCHER = mpirun
```

Other settings as for OpenMPI.
