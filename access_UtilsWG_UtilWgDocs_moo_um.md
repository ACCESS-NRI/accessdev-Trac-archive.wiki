## User Guide - moo translator for NCI

### Introduction

Many UKMO Rose suites use Rose's built-in application, "rose_arch" to archive suite files. "rose_arch" in turn calls UKMO "moo" command to carry out archiving.

During APS3 global suite development we thought it would be best to create a script that would translate UKMO "moo" command to the equivalent for NCI. The name of the NCI "moo" is same as UKMO "moo" so that all suite definition and apps do not need to be changed.

To use NCI "moo" translator,
```
module load moose-client-wrapper
```

This simply adds the location of the "moo" script to the environment variable, $PATH.

Two environment variables are used to control where the data are retrieved and archived. The environment variables and their defaults are,

```
$STORAGE_TYPE=gdata
$STORAGE_TOP_DIR=/g/data/dp9/ukmo_mass
```

**N.B.** moo version 1.0.0 does not allow retrieval or archiving from MDSS. This functionality will be written soon.

### Command usage

```
Usage: moo <sub-command> [options] [arguments]

sub-command can be,

   help      Some help message
   mkset     Create a directory
   get       Retrieve data
   put       Archive data

options can be,

   -c=umpp, --local-file-format=umpp     Convert files to portable pp file format during archiving
   -f, --force                           Force action

arguments can be,

   For sub-command=help        none
   For sub-command=mkset       name of directory to create
   For sub-command=get/put     source files/directories and target files/directories
```
