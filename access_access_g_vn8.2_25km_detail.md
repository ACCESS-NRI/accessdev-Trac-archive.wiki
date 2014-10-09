
## Overview of Suite files

 * rose-suite.info - Contains top level information about the suite
 * rose-suite.conf - Contains the Jinja2 template variables that read into suite.rc
 * suite.rc - Cylc file that contains the scheduler information and task dependancies
 * app/
  * forecast/
    * rose-app.conf - Namelist information
  * f_short/
    * rose-app.conf - Namelist information
 * bin/
  * envfile
  * UMScr_RunUM8.2

## Location of Input Data files

Location of input data files are set in the bin/envfile.

export INPUTDATA=/projects/access/AccessModelExperimentLibrary/access_g_vn8.2_25km/data/00hd_3

export INITIAL_DUMP_DIR=$INPUTDATA/dump

export INITIAL_DUMP_FILE=iau-start-dump.${ref}

export AN_DIR=$INPUTDATA/an
export AN_FILE=analysis-increments_${REFERENCE_TIME}

export SMC_DIR=$INPUTDATA/smc
export SMC_FILE=an_smc.${REFERENCE_TIME}

Ancillary data is found in the directory defined by ANCILDIR variable in bin/envfile

export ANCILDIR=/short/dp9/ycx548/data/um/ancil/n512

## Output file

Output data is stored under the /short/$PROJECT/$USER/cylc-run/au-aa087/share/
