# Using cylc version 6

## Differences

## Setup on accessdev

The current default versions have not changed, rose 2014-05 and cylc 5.4.14. New versions installed alongside are rose 2015.02.0 and cylc 6.3.0. accessdev doesn't support the same module environment as on raijin so these are selected via environment variables rather than loading modules. 

cylc6 adds the ability to run an explicit wrapper command so it's no longer necessary to include
```
module load cylc
```
in the root section of your cylc6 suites. However if you want to test a suite with both cylc5 and cylc6, replace this line with
```
module load cylc/wrapper
```

## Running a suite with cylc6

Specify the rose and cylc versions with environment variables, either persistently or on the command line as
```
CYLC_VERSION=6.3.0 ROSE_VERSION=2015.02.0 rose suite-run
```

Alternately, you can specify the cylc version in the suite rose-suite.conf file by adding
```
[env]
CYLC_VERSION=6.3.0
```
(a value set in rose-suite.conf overrides a shell environment variable). There's no equivalent way to set the rose version.

The version environment variables are passed to raijin so that matching versions are used there.

Trying to run with the old rose and new cylc or vice-versa will cause problems due to the different log file paths if nothing else.

## Issues

### rose-bush with cylc6

rose-bush uses the default version of rose and so doesn't understand the new cylc6 log structure. It shows the cycle list properly but not the job list. This will be fixed when we make the new versions the default.
