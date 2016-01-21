
# STASH_UTILS Deployment Guide


 Larie Rikus, Wenming Lu

 21 Jan 2016
 
## Installation of stash_utils ver 0.0.9

### 1. Installation of stash_utils at /projects/access/apps/



### 2. Creation of stash_utils module at /projects/access/modules/stash_utils


### 3. Test of the installation
Open a `raijin` xterm and,
```
module load stash_utils/0.0.9
pretty_stash.py
```
You should see the output as follows,
```
Usage: pretty_stash.py [options] arg1

Options:
  --version             show program's version number and exit
  -h, --help            show this help message and exit
  -f FILENAME, --file=FILENAME
                        Read in STASH info from FILE  Default: STASHC
  -u USER, --user=USER  User ID (for job location) default: Current user
  -s SECTNUM, --section=SECTNUM
                        Number of section of stash to examine: [0]
  -x EXPT, --expt=EXPT  UMUI experiment ID (for job location)
  -S STASHMASTER, --SMDir=STASHMASTER
                        Location of pythonj stashmaster DBs [default:
                        /home/548/ljr548/python/STASHmasterDB//vUMVer
  -v UMVER, --UMVer=UMVER
                        UM Version of STASHmaster [default: 7.6]
```
