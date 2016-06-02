### version 0.0.8

1.
``` 
cd /projects/access/modules
mkdir suite_audit
cd /projects/access/apps
mkdir suite_audit
```  

2.
```
   version=0.0.8
   cd /projects/access/apps/suite_audit
   mkdir 0.0.8
   cd 0.0.8
   svn checkout https://code.metoffice.gov.uk/svn/utils/access/trunk/suite_audit
```


3. 
```
   cd /projects/access/modules/suite_audit
   touch 0.0.8
```
the conten of 0.0.8 is, 
```
#%Module
source /opt/Modules/extensions/extensions.tcl

set name "suite_audit"
set version "0.0.8"
set install-contact "Susan Rennie <srennie@bom.gov.au>; Wenming Lu <l.wenming@bom.gov.au>"
set install-date    "31-05-16"
set help "suite_audit"
set url https://code.metoffice.gov.uk/svn/utils/access/trunk/suite_audit/

set prefix "/projects/access/apps/$name/$version"

module load python/2.7.6
module load python/2.7.6-matplotlib
module load pythonlib/pandas/0.18.1


prepend-path PATH $prefix
append-path PATH $prefix/suite_audit

prepend-path  PYTHONPATH $prefix/suite_audit


# Add line break after docommon to avoid warnings from module switch

source /projects/access/modules/common
```

4. Note: to make a deafult version create a .version at /projects/access/modules/suite_audit in this .version, 
```
#%Module1.0
 set ModulesVersion 0.0.8
```


