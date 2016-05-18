
1. cd /projects/access/modules
   mkdir moose-client-wrapper
   /projects/access/apps
   mkdir moose-client-wrapper

2. version=0.0.1
   cd /projects/access/apps/moose-client-wrapper
   mkdir 0.0.1
   cd 0.0.1
   svn checkout https://code.metoffice.gov.uk/svn/utils/access/trunk/moo

3. cd /projects/access/modules/moose-client-wrapper
   touch 0.0.1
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
