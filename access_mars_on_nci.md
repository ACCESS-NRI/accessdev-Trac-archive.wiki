# mars-like on NCI/ngamai

### on NCI

module load mars

** 1. operational/overseas model data **

class = OD,

expver = 1,

stream = access-g/access-r/access-dn/.../access-sy/ # access 

stream = ukgc/usavm/jmagsm/cmcgem # overseas model data from rtdb


See also

[Operational ACCESS-G/R/C data on NCI](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/opdata_on_nci#)

[Overseas model data on NCI](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/osdata_on_nci#)

** 2. research data **

export GRB_ROOT=/path/to/data/archive, default is /short/$PROJECT/$USER/opendap

ar_mars.sh to archive, where file must be pxnnn in grib format, with filename as per output from the model, and x = a..g but not pi

mars.sh to retrieve. Set GRB_ROOT to access other users' archive, eg. /share/dp9/yix548/opendap

### on ngamai

** 1. operational data in BNOC's mars archive, overseas model data in mars/rtdb **

** 2. research data **

as per NCI but with

database = opendap, # this is the default on NCI

and archive to disk with ar_opendap.sh (ar_mars to write to proper mars)
