
----
```
#!html
<h3 style="text-align: center; color: green"> Status of local implementation of UM versions</h3>
<h3 style="text-align: center; color: blue"> Testing UKMO PS34 Global N768L70 ENDGame Build and Run jobs </h2>
<h3 style="text-align: center; color: red"> UNDER CONSTRUCTION - - Work in trying out ps34 and the writing of this documentation currently on-going</h2>
```
----
[[PageOutline]]
# UKMO Documentation on Parallel Suite 34 (PS34)
 
 * This is published on collab wiki with this url: ​http://collab.metoffice.gov.uk/twiki/bin/view/Support/ParallelSuite34
  * Note: Login into collab wiki ( http://collab.metoffice.gov.uk ) is required to access PS34 page.
  * Files accociated with "Global N768L70 (ENDGame)" have been downloaded and available on raijin and ngamai in:
   *  ~access/downloads/ 

# Building executable

##   Requires patching standard UM VN8.5  with UM PS34 Patch and JULES PS34 Patch

###     azs's local um ps34 branch

  * Apply patches from vn8.5_PS34_Global_and_EG_Configuration_patch.tgz
   * Create branch from trunk at vn8.5 and apply patch. URL=!https://access-svn.nci.org.au/svn/um/branches/dev/axs599/um8.5_ps34


 * In finalising my local ps34 branch, the following also requires consideration
   * !https://access-svn.nci.org.au/svn/um/branches/dev/vn8.5/local_changes
   * !https://access-svn.nci.org.au/svn/um/branches/dev/vn8.5/metoffice_patches 

 * List of changes in ...vn8.5/local_changes compared to trunk@vn8.5
   ```

Modified files (14):
    fcm-make/meto-x86-ifort/inc/um-atmos.cfg
    fcm-make/meto-x86-ifort/inc/x86-ifort-mpich.cfg
    src/script/control/qsatmos      src/script/control/make_parexe.pl
    src/script/control/qsresubmit   src/script/control/qsoasissetup

    src/atmosphere/dynamics_advection/set_halos.F90
    src/atmosphere/convection/shallow_conv-shconv5a.F90
    src/atmosphere/convection/deep_conv-dpconv5a.F90

    src/configs/machines/linux-ifort-nci/ext_libs/gcom_mpp.cfg
    src/configs/machines/linux-ifort-nci/ext_libs/netcdf.cfg    
    src/configs/machines/linux-ifort-nci/ext_libs/gcom_serial.cfg
    src/configs/machines/linux-ifort-nci/ext_libs/drhook.cfg    
    src/configs/machines/linux-ifort-nci/machine.cfg

New files: 11
    fcm-make/linux-ifort-nci/inc/um-scm.cfg      
    fcm-make/linux-ifort-nci/inc/um-atmos.cfg
    fcm-make/linux-ifort-nci/inc/ifort-nci.cfg   
    fcm-make/linux-ifort-nci/inc/um-utils.cfg
    fcm-make/linux-ifort-nci/um-scm-debug.cfg    
    fcm-make/linux-ifort-nci/um-atmos-debug.cfg
    fcm-make/linux-ifort-nci/um-utils-safe.cfg
    fcm-make/linux-ifort-nci/um-scm-safe.cfg
    fcm-make/linux-ifort-nci/um-atmos-safe.cfg   
    fcm-make/linux-ifort-nci/um-scm-high.cfg
    fcm-make/linux-ifort-nci/um-atmos-high.cfg


    ```
   * Merge local changes to my working copy of !https://access-svn.nci.org.au/svn/um/branches/dev/axs599/um8.5_ps34 and commit it.
   ```
    cd /g/sc/data/azs/ps34/um8.5_ps34
    svn merge  https://access-svn.nci.org.au/svn/um/branches/dev/vn8.5/local_changes
    svn commit
   ```
   * Inspect !https://access-svn.nci.org.au/svn/um/branches/dev/vn8.5/metoffice_patches
    * This branch contains 2 modified sources
     * src/script/control/qsoasissetup 
     * src/atmosphere/dynamics_advection/set_halos.F90
    * Both already in "local_changes"

###   azs's local jules ps34 branch

  * Apply patch from JULES_um8.5_PS34_Global_Configuration_patch.tgz
   * Create branch from trunk (tagged at vn8.5) and apply patch. URL=!https://access-svn.nci.org.au/svn/jules/branches/dev/axs599/jules8.5b_ps34






# Run Job


* TO--BE--ADDED



# 4th section


* TO--BE--ADDED












