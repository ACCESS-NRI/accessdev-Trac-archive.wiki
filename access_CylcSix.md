# Using cylc version 6

## Differences

## Setup on accessdev

Current default versions have not changed, rose 2014-05 and cylc 5.4.14. New versions installed alongside are rose 2015.02.0 and cylc 6.3.0. accessdev doesn't support the same module environment as on raijin so these are selected via environment variables rather than loading modules. Wrappers have been set up on raijin so you don't need to load explicit versions.

Change the root section of your suite to use
```
module load cylc/wrapper
```
rather than
```
module load cylc
```

## Running a suite with cylc6

In rose-suite.conf add
```
[env]
CYLC_VERSION=6.3.0
```
or set it as an environment variable (value set in rose-suite.conf overrides shell environment variable).

To run the suite can give to give an explicit path to rose, e.g.
```
/usr/local/rose/2015.02.0/bin/rose suite-run
```
or use the ROSE_VERSION environment variable, e.g.
```
export CYLC_VERSION=6.3.0
export ROSE_VERSION=2015.02.0
rose suite-run
```

Environment variables ROSE_VERSION and CYLC_VERSION are set in the scripts that run on raijin

Trying to run with the old rose and new cylc or vice-versa will cause problems due to the different log file paths if nothing else.

## Issues

rose-bush with cylc6
