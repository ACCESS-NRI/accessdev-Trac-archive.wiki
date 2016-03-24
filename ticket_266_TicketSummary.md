## Importing VerPy beta version (version 0.8) into the access-svn utils repository

Chris Bridge has put VerPy version 0.8 in Bureau's gitlab repository,

```
git@gitlab.bom.gov.au:cbridge/VerPy.git
```

Unfortunately the Bureau's gitlab repository is not accessible from outside of Bureau's firewall. As the bulk of R&D work is done at NCI the VerPy source was imported into the following location in the access-svn utils repository,

https://access-svn.nci.org.au/svn/utils/trunk/VerPy

**N.B.** VerPy version 0.8 seems to have problems and I received a copy of version 1.1 from Adam Clayton.

**ToDo**
   a. this needs to be in repos - until MOSRS VerPy repos becomes available
   b. need testing

## Installing VerPy on Raijin

* Location of installation,
  1. ~access/????/????

* Pre-requisite Python modules,
  1. docutils

## Testing VerPy on Raijin

### Initial set-up

* To use the VerPy module set PYTHONPATH to point to the VerPy installation. E.g.

```
export PYTHONPATH=/g/data/dp9/jtl548/source/verpy/VerPy:$PYTHONPATH
```

* VerPy makes calls to some VER scripts. But it looks like the version of VerPy Chris received is missing a script, "VerScr_GeneralPlotting". This was received from Rob Darvell and placed under VER 'build/bin' subdirectory.

  . Q. Does VerPy use IDL for plotting?

* Need to set the environment variable, GEN_BUILD_DIR which should point to the VER 'build/bin' subdirectory. E.g.

```
export GEN_BUILD_DIR=/g/data/dp9/jtl548/source/ver/r84_ver17.2_nci_mirror/build/bin
```

### Plotting data in ARDFiles using VerPy

In order to test whether the ARDFiles produced by VER are correct or not I am using VerPy to read data from ARDFiles and plot the data. The generated ARDFiles are from the deterministic cycles of the Rose suite, "u-ac315" and are under,

raijin6:/g/data1/dp9/jtl548/cylc-run/u-ac315/share/data/ver/ARD_GM


Following is the commands I used to plot errors vs. forecast lead times,

```
import VerPy as ver
opts = {
      'start'   : 20150615,
      'end'     : 20150616,
      'times'   : [0,600,1200,1800],
      'stat'    : [6051,6752],
      'output'  : 'timeseries',
      'fcrs'    : [1200],
      'system'  : 'ABV',
      'type'    : 'continuous',
      'source'  : '/g/data/dp9/jtl548/cylc-run/u-ac315/share/data/ver/ARD_GM',
      'expids'  : ['u-ac315-GM'],
      'names'   : ['ARD_GM'],
      'area'    : [101,102,103],
      'grid'    : 2,
      'param'   : [(16,8,1.0)],
      'jobid'   : 'Jin',
      'confopts': 'stderr',
      'dataopts': ['equalize','K to C', 'm/s to kt', 'Pa to hPa'],
      'truth'   : 0}
ver.job.run('.',opts)
```

At the moment the command, 'ver.job.run('.',opts)' generates an error. Rob Darvell is looking into this.
