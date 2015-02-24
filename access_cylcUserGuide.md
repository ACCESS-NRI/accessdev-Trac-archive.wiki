# Cylc User Guide

Cylc is a job meta-scheduler developed by NIWA and the UK Met Office. It is designed to handle dependencies between runs and organise run resubmissions.

Please watch the youtube talk by Hilary Oliver: http://www.youtube.com/watch?v=Mv-hBTcncKM.

# Setting up

Cylc requires passwordless connection to the supercomputer in order to submit jobs.

Passwordless access to the supercomputer is only available using a passphrase-protected `ssh-agent` set up on your local computer. Instructions for setting this up are available in the [SSH user guide](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/sshUserGuide#).

# Usage

A full user-guide for Cylc is available on the [Cylc homepage](http://cylc.github.com/cylc). Only site-specific details are listed here.

## suite.rc

Cylc jobs running on the supercomputer need to load the Cylc module before they run. NCI uses the PBS queing system - note that Cylc only supports one instance of each flag, so for things like `-l` which have multiple uses these all have to be specified in a single line.

The following root definition is recommended for jobs running on `raijin`:
```
[runtime]
    [[root]]
        initial scripting = """
            module use ~access/modules
            module load cylc
            """
        [[[remote]]]
            host = raijin.nci.org.au
        [[[job submission]]]
            method = pbs
        [[[directives]]]
            -l = "walltime=1:00,ncpus=1,vmem=500mb"
```

The directives section may be overridden as needed, but the other sections should not be set in your own job definitions.

See TotalviewCylc for notes on using the totalview debugger from within a suite.

See CylcSix for information on the differences between cylc versions 5 and 6 and how to upgrade to the new version.
