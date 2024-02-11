----
```
#!html
<h1  style="text-align: center; color: green">APS1 Build Documentation</h1>
```
----

```
#!html
<h2  style="text-align: center; color: red">  LEGACY: THIS PAGE IS NO LONGER ACTIVELY MAINTAINED </h1>
```
----
[[PageOutline]]



**  Documentation relating to APS1 builds from [Access_NWP_Build_Procedures](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/Access_NWP_Build_Procedures#) are moved to this page. **



----

# NMOC Operational vn7.5 Global Executable on ngamai
 * **[azs, Thu 20th Aug 2015] Update to APS1 access-g global executable**
   * Fix to ..src/atmosphere/dynamics_solver/gcr_elliptic_operator-gcrell2a.F90 to avoid potential memory corruption.
   * Build using mirror repository on ngamai instead of master repository at access-svn at NCI.
   * Updated script is: ** ~access/APS1/bld_aps1_global_um7.5/bld_aps1_global_um7.5_memfix.ksh ** 


 
 * ***** SIMPLIFIED BUILD USING SCRIPT *****

  
   * [azs, Wed 10th Sept 2014 ] Alternative build method.

  
   * I have taken the UMUI generated extract and build script, combined them and did a bit of simplification/cleanup. 
   * The result is a script on ngamai: **~access/APS1/bld_aps1_global_um7.5/bld_aps1_global_um7.5_exe.ksh**
   * The script will do svn extract, followed by compilation to create an executable (plus some extras) in user's $DATADIR/bld_aps1/bin/ 

  
   * WARNING: voluminous output generated to stdout.
   * Also create lsrc/ and rsrc/ subdirectories in $DATADIR/bld_aps1/ which should be deleted after the build.


   * **NOTE - prerequisite:** user needs to set up passwordless ssh between ngamai-ngamai. This is because the script uses UKMO's fcm utility which needs it.



 * ***** BNOC build notes using SIMPLIFIED BUILD USING SCRIPT *****

  
   * [jpf, Tues 18th Nov 2014 ] 

  
   * rsync -t /g/sc/ophome/access/APS1/bld_aps1_global_um7.5/bld_aps1_global_um7.5_exe.ksh /g/sc/ophome/ashare/APS1/um/build/gl

```
diff /g/sc/ophome/access/APS1/bld_aps1_global_um7.5/bld_aps1_global_um7.5_exe.ksh /g/sc/ophome/ashare/APS1/um/build/gl/bld_aps1_global_um7.5_exe.ksh

Explanation of changes made 
1. UMDIR not required so commented out.
2. A number of files and directories were copied under operational ashare tree
a. fcm 1.5 (Had already been copied when operational APS1 suites first set up on ngamai.)
b. Ilia's gcom version
c. COMP_SWITCHES etc
d. check_n_mkdir.sh
rto@ngamai01:/g/sc/ophome/ashare/APS1/um/build
rsync -t /g/sc/ophome/access/bin/check_n_mkdir.sh .
rto@ngamai01:/g/sc/ophome/ashare/APS1/um/build/gl
rsync -t ~access/APS1/bld_aps1_global_um7.5/COMP_SWITCHES COMP_SWITCHES_7.5
rsync -t ~access/APS1/bld_aps1_global_um7.5/USR_MACH_OVRDS USR_MACH_OVRDS_7.5
rsync -t ~access/APS1/bld_aps1_global_um7.5/USR_FILE_OVRDS USR_FILE_OVRDS_7.5
rsync -t ~access/APS1/bld_aps1_global_um7.5/FCM_UMUI_BASE_CFG FCM_UMUI_BASE_CFG_7.5
rsync -t ~access/APS1/bld_aps1_global_um7.5/FCM_UMUI_MODEL_CFG FCM_UMUI_MODEL_CFG_7.5
rsync -t ~access/APS1/bld_aps1_global_um7.5/FCM_UMUI_JOB_RECFG FCM_UMUI_JOB_RECFG_7.5
rsync -rt /access/apps/gcom/sp/ilia_3.5_mpich2_273_165 /g/sc/ophome/ashare/APS1/um/build/apps/gcom/sp
3. Prexisting file.. /g/sc/ophome/APS1/um/vn7.5/linux/scripts/prg_env_vn7.5_01.ngamai.1.6.5
 updated to reflect a number of lines in ...
/access/umdir/prg_envs/prg_env_vn7.5_01.ngamai.1.6.5
```
   * Build run...

```
rto@ngamai04:/g/sc/ophome/ashare/APS1/um/build/gl
. ./bld_aps1_global_um7.5_exe.ksh > out.bld_aps1_global_um7.5_exe.20141114 2>&1
```  
   * Comparison of UM pp files created using Operational UM EXE and new test UM EXE.

```
Job output from both runs in...
http://ngamai.bom.gov.au/~rto/scs/out/APS1/samvg.2014111618/tagIndex.html
Field values were identical between the two sets of files. 
Output from file comparison in...
/g/sc/ophome/ashare/local_scripts/out.comp_model_filesNov1618
http://ngamai.bom.gov.au/~rto/scs/out/APS1/samvg.2014111618/tagIndex.html
```





 * ** *** UMUI BASED BUILD JOB *****
   * UMUI based jobs are still very relevant if any fixes or updates are required
   * Latest job that have been run tested is from ilia: xblnj (substitute that for qaaba, otherwise, instruction below are still relevant)



 * UMUI job **qaaba** have been developed for building an executable that gives bit identical result to current executable being used. This job is available from the UMUI job database on ngamai, accessible to anyone with ngamai account.
   * Programming environment (Compiler and openMPI version etc) is defined by PRG_ENV environment variable set within the job.
   * GCOM library used is defined by GCOM_PATH environment variable also set within the job
   * Both environment GCOM_PATH and PRG_ENV are set in UMUI Panel:
     *  ** *"!Input/Output Control and Resources" -- "Time Convention and SCRIPT Environment Variables".* **

       * the GCOM_PATH must be updated - a different GCOM library was used than indicated in the umui job
         * /g/sc/fs1/home/iliab/GCOM/GCOM3.5_12.1.8.273_1.6.5/linux_ifort9.0_mpich2
 * NMOC, using ngamai:/access/bin/umuix, should be able to copy the job, then process and submit it to build a Global UM vn7.5 executable that gives identical result without having to make any changes (This needs to be tested).

 * Job **qaaba** is set to extract and build in user's $DATADIR/75/.  
   * All required directories in DATADIR will be created. 
   * User need to mkdir $HOME/output/. Build output go into $HOME/output/.
    * Automatic creation of $HOME/output/ (if it does not already exist) will be added soon.
   * Users can tailor this to their own preference but not recommended. Change in general settings for adoption by everyone can be discussed.
 * Extra notes for compiling as rto user
   * Prior to opening the umui ensure that you have set DATADIR: ensure DATADIR set the same within the umui.
     * export DATADIR=/g/sc/ophome/ashare/APS1/um/build/gl
   * Open the UMUI panel 
     *  ** *"!Input/Output Control and Resources" -- "Time Convention and SCRIPT Environment Variables".* **

       * Update DATADIR        
      * rto does not have a login on nci machines hence must use replicated svn repository on ngamai  
        *  ** *"FCM Configuration" -- "FCM Options for Atmosphere and Reconfiguration".* **

         *  set Subversion URL to svn://ngamai04/access/svnrep/um/branches/dev/azs/vn75_ngamai_nwp     
 * If using nci svn repository only
   * User needs to store svn authentication to allow svn extraction from access-svn.nci.org.au repository
     * Interactively from xterm on ngamai, do "svn ls !https://access-svn.nci.org.au/svn/um"
      * If prompted for password, press "enter" and you should be prompted for USERID
       * use NCI userid, then enter NCI password
       * Type yes to store the credentials
    * This need to be done only once ( re-do if you update your NCI password).
 * Press 1. SAVE, 2. PROCESS, 3. SUBMIT



## Test runjobs for aps1 um7.5 gl exe
 * umui job **baauh** is a simplified runjob which uses current APS1 operational executable
 * umui job **baauv** is identical to **baauh** apart from the executable
 * The two jobs produce bit-identical result.
 * If you build an executable, you should make a copy of one of the runjobs, substitute the executable and run it to ensure you get the right results
 * output from job baauh and job baauv have been copied to ~access/APS1/bld_aps1_global_um7.5/ for comparisons
  * note: some editing of output to remove binary characters have been done to allow xdiff to work.
 * **NOTE- prerequisite:** User need to copy ~azs/.umsetvars_vn7.5 into their own $HOME if not already there. (This can be worked around if there is enough incentive).


----


# NMOC Operational vn7.5 Regional Executable on ngamai
From: Ilia Bermous 

Date: 17 October 2013 


***Procedure to build Operational APS1 UM7.5 R12 executable to reproduce current /g/sc/ophome/ashare/APS1/um/vn7.5/exec/AUS_UM75.exe executable as being used by NMOC*** 


A new executable is built using SVN repository sources for UM7.5 R12 stored under 
```
https://access-svn.nci.org.au/svn/um/branches/dev/iliab/r1598_vn7.5_R12_lwl
```
branch. The building procedure uses settings from
```
ls -lt /access/umdir/prg_envs/vn7.5_12.1.8.273_1.6.5
-rw-r--r-- 1 access access 785 Oct 16 10:16 /access/umdir/prg_envs/vn7.5_12.1.8.273_1.6.5
```
and GCOM3.5 library
```
ls -lt /access/apps/gcom/GCOM3.5/ngamai/bld_12.1.8.273_1.6.5_new_optns-03/lib
-rw-r--r-- 1 azs access 536788 Sep 16 13:34 libgcom.a
```
Here are the steps to build the required executable AUS_UM75.exe

**1.** Start umui or umuix. 

**2.** Open job **xblpk** and click on “**Process**” and then on “**Submit**” buttons.

With a successful completion of the building procedure the executable is located in a

```
$DATADIR/vn7.5/target/$USER/xblpk/ummodel/bin
```

directory and the corresponding building procedure log file **xblpk000.xblpk.*** is produced into a **$USER/output** directory.

An executable built with the above described procedure

```
ls -lt /g/sc/fs2/data/iliab/vn7.5/target/iliab/xblpk/ummodel/bin
-rwxr-xr-x 1 iliab apps_support 29774216 Oct 17 12:23 AUS_UM75.exe
lrwxrwxrwx 1 iliab apps_support       60 Oct 17 12:23 fcm_env.ksh -> /g/sc/data/iliab/vn7.5/target/iliab/xblpk/ummodel/fcm_env.sh
```

has been tested using a simple script R12 job (ngamai03:/g/sc/fs1/home/iliab/um_run_scripts/R12_7.5.master) and the obtained numerical results are identical in comparison with the results produced by an earlier built 

```
ls -lt /g/sc/ophome/ashare/APS1/um/vn7.5/exec/AUS_UM75.exe
-rwxr-xr-x 1 rto end_users 29872180 Sep  4 15:53 /g/sc/ophome/ashare/APS1/um/vn7.5/exec/AUS_UM75.exe
```

executable being currently used by NMOC.



**NOTE:**
If a new UM7.5 R12 executable is required to build after making some changes in the model sources then the following steps are needed to produce the new model executable:

**1.** There are basically 2 ways to implement the required source changes:

**a)** create a new branch from the branch `https://access-svn.nci.org.au/svn/um/branches/dev/iliab/r1598_vn7.5_R12_lwl` used in the job settings and its revision 6708

```
svn copy –r 6708 https://access-svn.nci.org.au/svn/um/branches/dev/iliab/r1598_vn7.5_R12_lwl   <new_branch>
```

then after making changes in the model sources commit the changes into the new branch or

**b)** check out the model sources from the above mentioned branch (revision 6708) into a working copy

```
svn co –r 6708 https://access-svn.nci.org.au/svn/um/branches/dev/iliab/r1598_vn7.5_R12_lwl
```

and make changes in the working location only.

**2.** The following steps are required in the original xblpk job settings

**a)** copy the original UMUI **xblpk** job into a new job <abcdef>

**b)** in the case of source changes 1a) described above the new branch should be specified in the “**User Modifications**” table of 

```
Model Selection -> FCM Configuration -> FCM Options for Atmosphere and Reconfiguration
```
 
panel or in the case of 1b) the working copy location should be specified under the “**User working copy location**” option in the same panel.


----

# NMOC Operational ACCESS-C Executable on ngamai
```
#!div class="important" 
===============###### UPDATED 1st March 2016==============
```
 * Page to track Porting of ACCESS-C to Cray [AccessC_PortToCray](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessC_PortToCray#)


 * [azs, 21/10/2013] For now, refer to Wenming's wiki:AccessCBuild; detailed one, https://trac.nci.org.au/trac/access/attachment/wiki/Access_NWP_Build_Procedures/Building%20APS1%20ACCESS-C%20Executable.docx
  * Improved version to be done later.
* [azs, 1st March 2016] Above link to document no longer current.
   * Updated link to Building APS1 ACCESS-C Executable.docx   
     * https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/access/APS1_Build_Documentation/Building%20APS1%20ACCESS-C%20Executable.docx

 * Following is recent discussion on ACCESS-C1 build:
```

From: Robin Bowen <R.Bowen@bom.gov.au>
Date: Monday, 29 February 2016 at 4:02 PM
To: Asri Sulaiman <A.Sulaiman@bom.gov.au>
Cc: Robin Bowen <R.Bowen@bom.gov.au>, Yi Xiao <Y.Xiao@bom.gov.au>, Wenming Lu <L.Wenming@bom.gov.au>, Peter Steinle <P.Steinle@bom.gov.au>, Gary Dietachmayer <G.Dietachmayer@bom.gov.au>
Subject: FW: APS2 C1 checking updates [SEC=UNCLASSIFIED]

hi Ashley
 
Xiao noted that this work needs to be tracked in the Exes WG.
Can you do so please.
 
Background to all this is R&D has been requested to provide build process
for C1 exes for porting to Australis.
It seems likely the port to Australis of ACCESS-C will be the APS1 version
first then the APS2 version later.
 
Wenming will be working to reproduce the build of C1 exes this week.
 
cheers

Robin
 

--
Robin M. Bowen    http://www.bom.gov.au
 email:R.Bowen@bom.gov.au ------        __@       __@       __@      __@
 phone :(61 3) 9669 4412         -----       _`\<,_     _`\<,_     _`\<,_
_`\<,_
 fax   :(61 3) 9669 4660  ---                  (*)/  (*)   (*) \  (*)   (*)/
(*)   (*) \ (*)
Senior Information Technology Officer,
Australian Bureau of Meteorology, Research & Development Branch,.
Collaboration for Australian Weather and Climate Research (CAWCR) with
CSIRO.
GPO BOX 1289, Melbourne, Victoria 3001, Australia
 
=================================================================================

From: Wenming  Lu
Sent: Monday, 22 February 2016 3:34 PM
To: Robin Bowen; Gary Dietachmayer
Cc: Yi Xiao; Peter Steinle
Subject: APS2 C1 checking updates [SEC=UNCLASSIFIED]
 
Hi Robin and all,
 
I have checked that
 
1. The APS1 City standard experiment in CWSlab provides the cylc suite and
building for UM and RECON binary.
However, the suite is not up-to-date as the operational ones. I did test one
SY run and it worked fine in R1.
 
2. There is an access_c suite on ngamai which should be very close to the
operational one. During the transfer, I
produced the SMS suite on ngamai and port to operation as ods and then Joan
grabbed the suite.
 
3. There is a UMUI job on ngamai laabc for building C1 and I have at
/g/sc/data/lwenming/legacy/UM_OUTDIR/laabc
all the files for manually build the executable. I also found out a doc for
building C1 which is enclosed in the mail.
 
If the plan is clear, then I will go ahead with what we need to do to make
sure the C1 will work fine in both R1 and R2.
 
=================================================================================

```
----


# NMOC Operational OPS Executable on ngamai
 * [azs, 21/10/2013] Go to Zhihong's wiki:OPS26.1_BuildProcedure


----


# NMOC Operational VAR Executable on ngamai

From: Ilia Bermous 

Date: 15 October 2013 


***Procedure of building VAR26.1 executable to reproduce currently used Ngamai 4DVAR executable by NMOC***

A required executable is built using VAR26.1 repository sources and some “additional” OPS, UM, GCOM and other files located under /access/vardir/VAR26v1.0* directories.

The following steps are required

**1.** Check out the corresponding VAR sources from the repository

```
svn co -r 1335 svn://ngamai/access/svnrep/var/branches/dev/iliab/r1331_VAR26v1.0_ngamai_porting/src
```

**2.** Go to the checked out “src” subdirectory and run a “build_var” script

```
cd src
./build_var &
```

with a successful build the required `VarProg_AnalysePF.exe` executable is located in

```
../build/bin
```

directory.

Note that corresponding log files extract.log.$$ for the extraction step and build.log.$$ for the building step are located in the “build” subdirectory. The latest executable created by the above procedure has been tested in comparison with a currently used executable from /g/sc/ophome/ashare/APS1/var/vn26.1/bin using vaaas job and the corresponding output results are identical.

With thanks to Xiao on some advices during my work on the task.


----


[-> Back to main Access NWP Build Procedure Page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/Access_NWP_Build_Procedures#) 

[WikiStart -> Back to Main access page ]
----


# Attachments

- [Building APS1 ACCESS-C Executable.docx](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/access/APS1_Build_Documentation/Building~APS1~ACCESS-C~Executable.docx)
