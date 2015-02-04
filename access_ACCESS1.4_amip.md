# ACCESS 1.4 AMIP configuration

## Model description

## Build
The UMUI build/run job for the 1.4 model is **vaefa** (owned by mrd599) on accessdev. This uses a prebuilt version of the CABLE library, libcable_r1449.a from https://trac.nci.org.au/svn/cable/tags/libraries/raijin, copied to `~access/AccessModelExperimentLibrary/access1.4/CABLE2_prebuild/libcable.a`.

This jobs creates/uses an executable `~access/AccessModelExperimentLibrary/access1.4/bin/access1.4.exe`. If you're building your own executable you'll need to change this directory path.

An AMIP experiment can also use the coupled model build procedure described in [ACCESS1.4](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ACCESS1.4#).

## Run

The AMIP run configuration is basically the same as for access1.0 and 1.3. 

The job uses a script insert to run `~access/AMEL/access1.4/cable_init.sh` which copies the standard CABLE namelist file `cable.nml` to the run directory.
