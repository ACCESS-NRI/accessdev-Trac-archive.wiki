




# Access BoM vn8.4 PS33 for APS2 work notes

  * [Tue 17/6/2014] Start testing PS33 Build job **baata** starting from ukmo's basis_qbfea
    * prg_env=~access/umdir/prg_envs/rj_273_165
    * openMP
    * https://access-svn.nci.org.au/svn/um/branches/dev/azs/vn84_wrk/vn84_PS33
    *


 




  * [Mon 16/6/2014] vn8.2 UMUI build job (raijin) **qaadf** --> **baanf**
    * ~access/umdir/prg_envs/prg_env_rj_82_165
    * linux-openmpi-ifort-bom
    * openMP
    * !https://access-svn.nci.org.au/svn/um/branches/dev/sza/azs_vn8.2
    * !https://access-svn.nci.org.au/svn/jules/tags/ukmo/8.2
    * /projects/access/apps/gcom/4.2/mpich_ifort12.1.8.273_1.6.5.openmp 


  * Job to run qaadf.exe : **baang** 


  * **baanh**: same job as baang, but use same exe as xbjin ( /short/dp9/ycx548/data/um/bin/n512/umefa.exe). This is to try and build an vn8.2 executable that give same result as umefa.exe.
    * xbjin uses the following programming environment (/home/548/ycx548/.um_82_env )
       * module add intel-fc/12.1.8.273
       * module add intel-cc/12.1.8.273
       * module load openmpi/1.4.3





-----



 * Decision to revisit vn8.4 for use in APS2 work ( as well as for Daily job using Daily Downloaded UKMO I.C )

 * Access BoM version to be based on UKMO's [Parallel Suite ](http://collab.metoffice.gov.uk/twiki/bin/view/Support/ParallelSuites) [33](http://collab.metoffice.gov.uk/twiki/bin/view/Support/ParallelSuite33)

 * Pick up from previous vn8.4 work (UMUI JOB **baarv** )
    * UM source from !svn://solar4/access/svnrep/um/tags/um8.4/vn84_stmax_min_mdi
    * Jules source from !file:/_access/svnrep/jules_sync_trunk R236
    * %gcom_path = /projects/access/apps/gcom/GCOM4.4/raijin/bld_mpp_12.1.8.273_1.6.5
    * prg_env = ~access/umdir/prg_envs/prg_env_rj_84_165 


 * PS33 is UKMO's first ROSE based Parallel Suite, no UMUI basis files related to it is available on collab wiki
   * Jin Lee in contact with Douglas Boyd to get basis files 

 * [Wed 4/6/2014] Initial work and start this wiki page.




-----
#  QUICK LINKS

 * Parent Page (This page is linked from) [access/UMVersion_Status](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/UMVersion_Status#)



 * [mjn's AccessUMBuild ](https://trac.nci.org.au/trac/access/wiki/AccessUmBuild)**Building and Managing ACCESS UM Executables** page



 * [Status of local implementation of UM versions ](https://trac.nci.org.au/trac/access/wiki/UMVersion_Status) page.



 * [Source Browser of UM source repository mirror on ngamai04 ](http://ngamai04.bom.gov.au:8011/um/browser)
  * [Source Browser of UM source repository at access-svn ](https://access-svn.nci.org.au/trac/um/browser)



 * [APS1 Build Procedures ](https://trac.nci.org.au/trac/access/wiki/Access_NWP_Build_Procedures) Page.


  * Test "NMOC Operational vn7.5 Global Executable on ngamai"
      * [access/azsUMworknotes](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/azsUMworknotes#) 

 * [ACCESS Main Documentation Page ](https://trac.nci.org.au/trac/access)  ( trac.nci.org.au/access )



 * [ Raijin-user-guide ](http://nci.org.au/services-support/getting-help/raijin-user-guide) ( !http://nci.org.au/services-support/getting-help/raijin-user-guide )

 * [Running sms on NCI/BOM supercomputer](https://trac.nci.org.au/trac/access/wiki/wml548sms20120926)  Wenming's wml548sms20120926
-----



