## Importing VerPy beta version (version 0.8) into the access-svn utils repository

Chris Bridge has put VerPy version 0.8 in Bureau's gitlab repository,

```
git@gitlab.bom.gov.au:cbridge/VerPy.git
```

Unfortunately the Bureau's gitlab repository is not accessible from outside of Bureau's firewall. As the bulk of R&D work is done at NCI the VerPy source was imported into the following location in the access-svn utils repository,

https://access-svn.nci.org.au/svn/utils/trunk/VerPy

## Installing VerPy on Raijin

* Location of installation,
  1. ~access/????/????

* Pre-requisite Python modules,
  1. docutils

## Testing VerPy on Raijin

### Initial set-up

* VerPy makes calls to some VER scripts. But it looks like the version of VerPy Chris received is missing a script, "VerScr_GeneralPlotting". This was received from Rob Darvell and placed under VER 'build/bin' subdirectory.

  . Q. Does VerPy use IDL for plotting?

* Need to set the environment variable, GEN_BUILD_DIR which should point to the VER 'build/bin' subdirectory. E.g.
```
export GEN_BUILD_DIR=/g/data/dp9/jtl548/source/ver/r84_ver17.2_nci_mirror/build/bin
```
