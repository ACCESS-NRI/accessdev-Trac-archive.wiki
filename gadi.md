## ACCESS Gadi Transition

Gadi is NCI's new high performance computer, expected to come online in November-December 2019

[[PageOutline]]

### Information from NCI


[ NCI Information and Transition Timeline ](https://opus.nci.org.au/display/Help/Preparing+for+Gadi )

[ Gadi Software Stack - /apps ](https://opus.nci.org.au/display/Help/Gadi+Software+Catalogue )

[ Gadi Installation Progress ](https://nci.org.au/media/gadi-installation-progress )

### Important Changes from Raijin

* New node size - each node has 48 CPUs, large jobs must have a cpu count that's a multiple of this
* No /short space - Persistent storage is only available on /g/data
* New /scratch space - Very large (!) quotas, but files will be automatically deleted after 90 days
* Only latest /apps modules - Old versions of modules currently on Raijin will not be moved to Gadi, see above link for list

### Important Notes from Gadi
* You may update the default **$PROJECT** and **$SHELL** at **$HOME/.config/gadi-login.conf**
* You must use full name **accessdev.nci.org.au** to log into accessdev on gadi: **accessdev** is not recognised on gadi; however, on accessdev, you may use either **gadi** or the full name **gadi.nci.org.au**
* When generating keys on Gadi for passwordless communication, please use **ssh-keygen -t rsa**, do not use **dsa** option.
* Check your project carefully as it may not have copied correctly from Raijin to Gadi
 
1)	Your gadi:/home/<#>/<username>                 group ownership
        Use chgrp to change this,             chgrp <default_gid> ~<username>         eg    chgrp dp9 ~rmb548.
        You may want to add    -R     to do all the sub-directories and files            eg    chgrp -R dp9  ~rmb548.

2)	Your        gadi:~<username>/.config/gadi-login.conf               default login group
        Edit this file to contain the default project you require.
        This also contains your default SHELL so you can reset it if you want.
        Note resetting your SHELL is not advised as the use of tcsh or ksh may not be fully supported.

3)	Also check and correct your /g/data/<project> files as well if you have created any from Gadi this week
        Similarly for any directories and files on gadi:/scratch.


### Configuring ACCESS Jobs for Gadi

The ACCESS support team will be providing instructions for running ACCESS on Gadi once we have more information. You can contact us by emailing cws_help@nci.org.au

#### Rose/Cylc (UM vn10 / ACCESS 2 or later)

The exact settings required to run a Rose/Cylc suite on Gadi will depend on the initial setup of the suite. There are two things you must do - first set up Rose to run suites on Gadi's /scratch disk, which only needs to be done once, second set up the Cylc configuration of each suite you want to run to talk to Gadi.

We should in time have a list of configurations pre-configured to run on Gadi

1. Set up Rose to run jobs from /scratch/$PROJECT/$USER/cylc-run by default:

   Add to **~/.metomi/rose.conf**:
```
[rose-suite-run]
root-dir=gadi*=/scratch/a12/abc123 # Replace with your project / user id
root-dir{share/cycle}=gadi*=/scratch/a12/abc123
root-dir{share}=gadi*=/scratch/a12/abc123
root-dir{work}=gadi*=/scratch/a12/abc123
```
   You may wish to send the 'share' outputs, which include the model output files, to /g/data instead of /scratch

2. Set up the HPC task in your Rose suite. This will vary depending on the suite you're using, but should be something like this for a GA job

   Copy site/nci_raijin.rc to **site/nci_gadi.rc**, and edit to set up **HPC** and **UMBUILD_RESOURCE**, then set SITE in your rose configuration to 'nci_gadi'

   Some GA suites check to make sure that the site is in a pre-approved list, if you run into errors you can just edit the site/nci_raijin.rc file instead and leave SITE unchanged in your rose configuration

   Note you must request access to disk for all projects you're using - this is done here using Cylc's Jinja template system
```
# Add projects you need storage access to in this list
{% set storage_projects = ['access', 'w35'] %}

[ runtime ]
    [[ HPC ]]
         init-script = """
             module purge
             export PATH=~access/bin:$PATH
             module use ~access/modules

             module load openmpi/4.0.1
             ulimit -s unlimited
         """
         [[[ remote ]]]
             host = gadi
         [[[ job submission ]]]
             method = pbs
         [[[ directives ]]]
             -q = normal
             -l ncpus = 1
             -l walltime = 1:00:00
             -l mem = 4 gb
             # -l storage = [ '+'.join(['scratch/'+p+'+gdata/'+p for p in storage_projects]) ]
             -W umask = 0022
         [[[ environment ]]]
             UMDIR = ~access/umdir
             ROSE_TASK_N_JOBS = ${PBS_NCPUS:-1}
             UM_SIGNALS=''


    [[ UMBUILD_RESOURCE ]]
         inherit = HPC
         init-script = """
             module purge
             export PATH=~access/bin:$PATH
             module use ~access/modules

             module load intel-compiler/2019.3.199
             module load openmpi/4.0.1
             module load gcom/7.0_ompi.4.0.1
             module load fcm
             module load netcdf
             module load drhook
             module load grib-api
             module load libpng
             module load openjpeg
             module load zlib
             ulimit -s unlimited
         """
        [[[ directives ]]]
            -q = express
            -l ncpus    = 6
            -l mem      = 12gb
        [[[ environment ]]]
            ROSE_TASK_OPTIONS = -f fcm-make2.cfg

```


#### UMUI (UM vn7 / ACCESS 1)

A hand edit script will apply most of the required changes to central data paths and modules needed to run a UMUI job on Gadi, however you will need to manually change run output paths

**Configuration Modifications:**

Under **User Information and Target Machine -> Target Machine**, set:
 * **Number of processors E-W and N-S** so that their product is a multiple of 48 (the number of cores per node on Gadi)
 * **Machine Name** as 'gadi'

Under **!Input/Output Control and Resources -> Time Convention and SCRIPT Environment Variables**, set:
 * **DATAM** to the output directory for model outputs (e.g. '/g/data/$PROJECT/$USER/umui/$RUNID')
 * **DATAW** to the output directory for log files & namelists (e.g. '/scratch/$PROJECT/$USER/umui/$RUNID')
These can be set to the same path if desired'

Under **!Input/Output Control and Resources -> User hand edit files**, add a new entry to the end  '~access/gadi/handedits/um7.3' and put a 'Y' in the second column to enable it

Under **FCM Configuration -> FCM Extract and Build directories and Output levels**, set:
 * **Target machine root extract directory (UM_ROUTDIR)** to a path on /scratch (e.g '/scratch/$PROJECT/$USER/um_builds'). Note the build system adds on '$USER/$RUNID' to this path automatically.

### Configuring PBS Jobs for Python for Gadi

Gadi - ACCESS infrastructure - Question on conda module

I have been able to successfully submit a Python (2.7.15) job to PBS, but it appears that I need to source my .bashrc that has been modified by the `conda init` command for it to work.

This seems a bit NQR, so I am asking if I have got it right?  Is this really what I need to do to run a python 2.7.15 script?

Griff.

Improved Improved snippet (Courtesy of Belinda) using `source` instead of `conda`:
```
qsub << QSUB
module use /g/data/hh5/public/modules
module load conda/analysis27-18.10
source activate analysis27-18.10

python --version

python << EOF
import numpy as np
print np.version
EOF

QSUB
```

Improved snippet with `conda` diagnostic information (Courtesy of Belinda):
```
qsub << QSUB
module use /g/data/hh5/public/modules
module avail conda
module load conda/analysis27-18.10

conda list
conda info
conda info --envs

source activate analysis27-18.10

python --version

python << EOF
import numpy as np
print np.version
EOF

QSUB
```

Working snippet below:
```
qsub << QSUB
source ${HOME}/.bashrc

module use /g/data/hh5/public/modules
module avail conda
module load conda/analysis27-18.10

conda list
conda info
conda info --envs

conda activate analysis27-18.10

python --version

python << EOF
import numpy as np
print np.version
EOF

QSUB
```


### Transition work progress

[[gadi/transition/access modules]]

[[gadi/transition/Nwp]]


### Comnnections to external hosts/systems

#### gadi datamovers

gadi-dm.nci.org.au      or if needing to reference a specific one   gadi-dm-[01-06].nci.org.au

#### UKMO / JASMIN

I have no information at this time and I will be discussing the issue with Milton Woods.  I populate this section when I get it.  I have sent a friendly email to Joao Teixeira as an intial step.  Griff.  2019-11-21.

Joao Teixeira has responded with an invitation to review the "set of instructions to help UM Partners into joining JASMIN and access MASS ahead of the GC4 assessment.".  

```
These are not yet finalised (they need reviewing) but since you are going through this process at the moment they could possibly be useful for you? Feel free to point out anything that I may have miss and that you find important for people at BoM 😊
https://code.metoffice.gov.uk/trac/jumps/wiki/JASMIN
```
