





----
----




----
----
## Testing APS1 Global um vn7.5 Executable build documentation

 *  i) Build of vn7.5 executable as described in Access_NWP_Build_Procedures
   produces slightly different result when tested against running executable
   
 * ii) Examine the operational exe xbkxh.exe

      > objdump -t /g/sc/ophome/ashare/APS1/um/vn7.5/exec/xbkxh.exe   > objdt_xbkxh.exe_txt

      > grep gcom  objdt_xbkxh.exe_txt

      --> the executable is built using Ilia's built of GCOM 

      /g/sc/fs1/home/iliab/GCOM/GCOM3.5_12.1.8.273_1.6.5/linux_ifort9.0_mpich2
      > copy this to ~access/apps/gcom/sp/ilia_3.5_mpich2_273_165

 * iii) Build and test of this executable by Joan returns identical result to operational executable.

 * Build jobs are as follows
   * qaaba Original build job developed for this purpose.
   * baaug Build job using gcom library from Ilia.

 * Runjobs to test the executable are as follows
   * baaua test run using aps1 exe ( /g/sc/ophome/ashare/APS1/um/vn7.5/exec/xbkxh.exe
   * baaub test run using Joan's qaajg.exe
   * baauc test run using azs's qaaba exe




----
----
## APS2 Global Exe
 * Build job (from umefa) 




----
----



----
----



----
----
#  QUICK LINKS

 * Parent Page (This page is linked from)  https://trac.nci.org.au/trac/access/wiki/AccessBom_UM_VN8.4_PS33_WorkNotes

 * [mjn's AccessUMBuild ](https://trac.nci.org.au/trac/access/wiki/AccessUmBuild)**Building and Managing ACCESS UM Executables** page



 * [Status of local implementation of UM versions ](https://trac.nci.org.au/trac/access/wiki/UMVersion_Status) page.



 * [Source Browser of UM source repository mirror on ngamai04 ](http://ngamai04.bom.gov.au:8011/um/browser)
  * [Source Browser of UM source repository at access-svn ](https://access-svn.nci.org.au/trac/um/browser)



 * [APS1 Build Procedures ](https://trac.nci.org.au/trac/access/wiki/Access_NWP_Build_Procedures) Page.


  * Test "NMOC Operational vn7.5 Global Executable on ngamai"
      * [access/azsUMworknotes](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/azsUMworknotes#) 

 * [ACCESS Main Documentation Page ](https://trac.nci.org.au/trac/access)  ( trac.nci.org.au/access )


-----



