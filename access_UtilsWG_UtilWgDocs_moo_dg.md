### Version 0.0.1

1. 
```
   cd /projects/access/modules
   mkdir moose-client-wrapper
   cd /projects/access/apps
   mkdir moose-client-wrapper
```

2. 
```
   version=0.0.1
   cd /projects/access/apps/moose-client-wrapper
   mkdir 0.0.1
   cd 0.0.1
   svn checkout https://code.metoffice.gov.uk/svn/utils/access/trunk/moo
```

3. 
```
   cd /projects/access/modules/moose-client-wrapper
   touch 0.0.1
```
   the conten of 0.0.1 is,
   ```
    #%Module
    source /opt/Modules/extensions/extensions.tcl

    set name "moose-client-wrapper"
    set version "0.0.1"
    set install-contact "Jin Lee, <j.lee@bom.gov.au>; Wenming Lu <l.wenming@bom.gov.au>"
    set install-date    "19-05-16"
    set help "moose-client-wrapper"
    set url https://code.metoffice.gov.uk/svn/utils/access/trunk/moo

    set prefix "/projects/access/apps/$name/$version"

    prepend-path PATH $prefix/moo


    # Add line break after docommon to avoid warnings from module switch

    source /projects/access/modules/common

   ```

4. Note: to make a deafult version
   create a .version at /projects/access/modules/moose-client-wrapper
   in this .version,
  ```
   #%Module1.0
   set ModulesVersion $DEAULT_VER
  ```


### Version 1.0.0
1. version=1.0.0
```   
   cd /projects/access/apps/moose-client-wrapper
   mkdir 1.0.0
   cd 1.0.0
   svn checkout https://code.metoffice.gov.uk/svn/utils/access/trunk/moo
```

   The output is
   ```
    A    moo/moo
    U   moo
    Checked out revision 208.
   ```

3. 
```
   cd /projects/access/modules/moose-client-wrapper
   cp 0.0.1 1.0.0
```
   the conten of 1.0.0 is,
   ```
    #%Module
    source /opt/Modules/extensions/extensions.tcl

    set name "moose-client-wrapper"
    set version "1.0.0"
    set install-contact "Jin Lee, <j.lee@bom.gov.au>; Wenming Lu <l.wenming@bom.gov.au>"
    set install-date    "30-05-16"
    set help "moose-client-wrapper"
    set url https://code.metoffice.gov.uk/svn/utils/access/trunk/moo

    set prefix "/projects/access/apps/$name/$version"

    prepend-path PATH $prefix/moo


    # Add line break after docommon to avoid warnings from module switch

    source /projects/access/modules/common
   ```

4. Note: to make a deafult version
   in the .version,
  ```
   #%Module1.0
   set ModulesVersion 1.0.0
  ```


### Version 1.0.1
revision 449 for this version. Others just follow version 1.0.0 but updating 1.0.0 to 1.0.1.


### Version 1.0.2
revision 610 for this version. This version is for terra@bom only.
Please see
```
/g/sc/projects_lustre/pr_rdshare/apps/moose-client-wrapper
```
and
```
/g/sc/projects_lustre/pr_rdshare/modulefiles/moose-client-wrapper.
```

### Version 1.0.4
revision 1695 for this version. This version is for both raijin@nci and terra@bom.
Please see on terra
```
/g/sc/projects_lustre/pr_rdshare/apps/moose-client-wrapper
```
and
```
/g/sc/projects_lustre/pr_rdshare/modulefiles/moose-client-wrapper
```

Please see on raijin
```
/projects/access/apps/moose-client-wrapper
```
and 
```
/projects/access/modules/moose-client-wrapper
```


