----
[[PageOutline,azwiki]]
```
#!html
<h1 style="text-align: left; color: blue">azwiki AZS TEST</h1>
<h1 style="text-align: left; color: blue">   ------------------------</h1>
<font face="verdana" color="green">
```
[[PageOutline]]





# ---- AZS TEST PAGE ---















```
#!htmlcomment
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
                                         Comment Block.
 - Can contain <tags> and &entities; that will not be escaped in the output.

            ############    000 AZS's TEST PAGE    ############
            ############    000 AZS's TEST PAGE    ############
            ############    000 AZS's TEST PAGE    ############
            ############    000 AZS's TEST PAGE    ############
            ############    000 AZS's TEST PAGE    ############
ooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
ooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
ooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
```
----

```
#!div class="important" 
===============###### ACCESS PORTALS==============
```



# PORTALS 

## *'APS3 Portal  and WGs *
   * ACCESS Main Page
      *  https://accessdev.nci.org.au/trac/wiki/access                           

   * APS3 Portal on ngamai trac
      * http://ngamai04.bom.gov.au:8011/APS1/wiki/APS3                   

   * APS3 Working Groups
      * **[SuiteWG]** APS3 Suites portal    http://ngamai04.bom.gov.au:8011/APS1/wiki/APSSuiteWG         
      * **[ExeWG]** APS3 Executables WG portal  http://ngamai04.bom.gov.au:8011/APS1/wiki/APSExeWG 
      * **[UtiWG]** APS3 Utilities portal  http://ngamai04.bom.gov.au:8011/APS1/wiki/APSUtilsWG                    

  * **[NWP-WG]** NWP WG (APS) main page - ngamai trac
     * http://ngamai04.bom.gov.au:8011/APS1                                                                 



 * misc notes - https://accessdev.nci.org.au/trac/wiki/access/azcmdnotes


## Rose Stem : ROSESTEM
  * Old notes from Oct 2014
       * https://accessdev.nci.org.au/trac/wiki/access/RoseStem_VN9.0_N512_EndGame



 *  **xtra links**
   *  Ticket 237 APS3 G & GE -- -- https://accessdev.nci.org.au/trac/ticket/237
   *  APS3 Global Suite Development Main Page -- --  http://ngamai04.bom.gov.au:8011/APS1/wiki/aps3_suite_dev_g

 * **access_ge ge22 running log**
   * http://ngamai04.bom.gov.au:8011/APS1/wiki/ACCESS_GE2G2_RunningLog       



 * **Main ACCESS doc page** ( accessdev trac ) 
   * https://accessdev.nci.org.au/trac/wiki/access                                                         



 * **accessdev trac main page** 
   * https://accessdev.nci.org.au/trac/                                                                            



 * **access_ge (APS2) Portal** - ngamai trac
   * http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G                              



 *  Gary's APS2 Implementation Project Planning and Documentation (ngamai APS1 trac wiki)
  * http://ngamai.bom.gov.au:8011/APS1/wiki/APS2ImplementationProject APS2ImplementationProject    



 * Access svn tracs
  *  https://access-svn.nci.org.au/trac/                                                                          



* (Bom) Access Miscellaneous Applications Page
 *  http://ngamai04.bom.gov.au:8011/APS1/wiki/AccessMiscellaneousApplicationsPage
  
* Martin's pre build page: https://accessdev.nci.org.au/trac/wiki/access/RoseSuitePrebuilds

* **Google** http://www.google.com/






```
#!htmlcomment
======================================================######       ############   002 WIKI FORMAT NOTES    ############======================================================
```
```
#!div class="important" 
 ======###### TRAC WIKI FORMATTING NOTES=====
```
-----
# Wiki Formatting Notes

``` 
#!html
<br><p style="text-align: left; color: green">
****************************************************************************
```
```
#!html
<p style="text-align: left; color: green">
****************************************************************************<br>
****************************************************************************<br>
****************************************************************************<br>
Testing wikihtml paragraph
```
```
#!html
<p style="text-align: center; color: green">
More lines
<p style="text-align: left; color: blue">  etc etc
<br>
```
```
#!div style="border: 1pt dotted; margin: 1em"
**wikipage** is another predefined class that will 
be used when no class is specified.
```
 * wikiHtml  help page https://accessdev.nci.org.au/trac/wiki/WikiHtml







```
#!htmlcomment
======================================================######              ############    003 HAND-OVER DOC    ############======================================================
```
```
#!div class="important" 
========###### GE2G2 HANDOVER DOCUMENTATION=========
```

# ACCESS GE HandOver Documentation

 * [GE2G2 Handover Document ](http://ngamai04.bom.gov.au:8011/APS1/wiki/ACCESS_GE2G2_HandOver_Document)

**Full URL:** 

http://ngamai04.bom.gov.au:8011/APS1/wiki/ACCESS_GE2G2_HandOver_Document 
-----

### Warm start of access_gep
```
            
 ngamai>  export  WD=/g/flush/azs
       >  export  RRGE=/g/data1/rr4/access-ge
       >  cd      $WD/access_gep/rolling_exchange
       >  scp -pr axs599@raijin.nci.org.au:$RRGE/GP/2015060100 .
       >  cd      $WD/access_gep/rolling_exchange/2015060100
       >  mv      analysis/ic.T+0.ens.2015060100 .
 
```



### Starting UM x 24 in access_gep
```

  export WD=/g/sc/flush/azs
 
  $WD/access_gep/rolling_exchange/2015060100/ic.T+0.ens.2015060100

  $WD/access_gep/rolling_exchange/2015060100/perts/perts.ens01.pp1.2015060100
 
 
  export DRE=g/sc/flush/azs/access_gep/rolling_exchange
  cp -p  $DRE/_2015060100/analysis/ic.T+0.ens.2015060100 $DRE/2015060100/
  cp -pr $DRE/_2015060100/perts                          $DRE/2015060100/
   
 
```








```
#!htmlcomment
======================================================######              ############   004 GE LINKS   ############======================================================
```
```
#!div class="important" 
===============###### GE LINKS==================## ``` ACCESS GE links ==

  * [APS2 ACCESS_GE Portal](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G) == APS2_Agreps_G (ngamai)
    * [AGREPS Suite Documentation Page](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Suites_Documentation) (ngamai)
    * [ACCESS-GE Master Table](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Master_Table) == APS2_Agreps_G_Master_Table (ngamai) 

    * [Daily Running Log](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Daily_Running_Log)

 * SWG Meeting notes:  http://ngamai04:8011/APS1/wiki/SWGNotes_20160205






```
#!htmlcomment
======================================================######              ############   005 SVN / FCW  ############======================================================
```
```
#!div class="important" 
==========###### SVN REPOSITORIES AND MIRRORS========# ``` SVN Mirror repositories =



 > Doc page at nci:  https://accessdev.nci.org.au/trac/wiki/access/BoM_ngamai_mirror 


 > Mirror of doc page on ngamai: http://ngamai04.bom.gov.au:8011/APS1/wiki/RepositoryMirror



## SVNs TODOs
  * utils
  * nwp
  * gcom


[updated on Thu 16th July 2015]




----
## APS2 build scripts and svn repositories:
```
  
Repository:      https://access-svn.nci.org.au/svn/nwp/APS2/
Build scripts:   ngamai:access/nwpdir/share/APS/scripts/build_scripts

```






```
#!div class="important" 
=======###### MOSRS: UKMO SHARED REPOSITORIES======## ``` UKMO Shared Repository and repositories at access-svn==

 * UKMO share repositories trac systems https://code.metoffice.gov.uk/trac/home

 * FAQ/Getting Started https://code.metoffice.gov.uk/trac/home/wiki/FAQ
   *  How to cache your password https://code.metoffice.gov.uk/trac/home/wiki/AuthenticationCaching Authentication Caching

 * access svn page on accessdev https://accessdev.nci.org.au/trac/wiki/access/access-svn  (include list of svn repository admins)
   * trac projects (nci) - https://access-svn.nci.org.au/trac/ access-svn 
   * Repositories at access-svn (nci) https://access-svn.nci.org.au/svn/ 
 * On nci repositories with ngamai mirror - https://accessdev.nci.org.au/trac/wiki/access/BoM_ngamai_mirror  
``` 

Repository mirrors to be added to current list:

 1. UM_Admin
 2. UTILS
 3. GCOM

 4. JULESX (rsync from ngamai)

 5. AUX

 Add UKMO Shared Repository mirrors to documentation

```







```
#!htmlcomment
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO
OOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO

             ############  XXX PLAN 2017 XXX   ############
oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
oooooooooooooooooooooooooooooooooooooooooooooooooooooooooooo
```
```
#!div class="important" 


==###### XXX PLAN 2017 XXX===


```
# XXXXX PLAN 2017 XXXXX

 * Work Practices   https://wiki.bom.gov.au/foswiki/ResearchDevelopment/WorkPractices

 * nwp-wg meeting notes 3/11/2016: http://logan:8011/nwp-wg/wiki/WG20161103

 * BoM Platforms Wiki  https://wiki.bom.gov.au/foswiki/Platforms/WebHome

 * Flurry cluster info (old) http://sysweb.bom.gov.au/wiki/Flurry_cluster





```
#!htmlcomment
======================================================######              ############  006 ACCESS CRON JOBS/UTILS   ############======================================================
```
```
#!div class="important" 
==###### CRON JOBS==# ``` CRON JOBS =
   For further information on what the cron script does and how, please look at the script sources which have been internaly documented. 

 ## crontable for "access" user  @ngamai04
```
access@ngamai04>  crontab -l
# ---------------------------------------------------------------------------------
# Automatic Startup of Operational Servers...
# ---------------------------------------------------------------------------------
*/10 * * * * /access/ui/ghui3.0/bin/auto_check  umui  PRIMARY > /dev/null
*/10 * * * * /access/ui/ghui3.0/bin/auto_check  opsui PRIMARY > /dev/null
*/10 * * * * /access/ui/ghui3.0/bin/auto_check  varui PRIMARY > /dev/null
*/10 * * * * /access/ui/ghui3.0/bin/auto_check  scsui PRIMARY > /dev/null
#
# ---------------------------------------------------------------------------------
# Synchronise um and ops svn repository.
# ---------------------------------------------------------------------------------
*/15  * * * * /access/svnrep/beans/svnsync_um_rep.csh
*/15  * * * * /access/svnrep/beans/svnsync_ops_rep.csh
*/15  * * * * /access/svnrep/beans/svnsync_au-jules-surf-var.csh
#
# ---------------------------------------------------------------------------------
# svnsync ukmo um shared repository.
# ---------------------------------------------------------------------------------
*/55  * * * * /access/svnrep/beans/svnsync_umx_julesx_gcomx_rosesx 

# ---------------------------------------------------------------------------------
# Ensure svnd and tracd is alive.
# ---------------------------------------------------------------------------------
*/10  * * * * /access/svnrep/beans/access_svnd_monitor
*/10  * * * * /access/tracdb/beans/access_tracd_monitor

# ---------------------------------------------------------------------------------
```



 ## azs daily download cron job on ngamaidm04 
```
azs@ngamaidm04 1092>  crontab -l
# ------------------------------------------------------------------------------
# Minute   Hour   Day of Month       Month          Day of Week        Command    
# (0-59)  (0-23)     (1-31)    (1-12 or Jan-Dec)  (0-6 or Sun-Sat)                
# ------------------------------------------------------------------------------
#
# azs ngamaidm04 cron
#
# 1) ~azs/beans/ukd/ukdaily_dm.csh 
#    [5 7 * * * ] 7GMT == 6pm AEDT - - job runs at 6:05pm, once a day   
#
# Change in daylight savings needs manual adjustments. 
#
# ------------------------------------------------------------------------------
5 7 * * * ~azs/beans/ukd/ukdaily_dm.csh
```








```
#!div class="important" 
=============###### EXE WG , BUILD DOCS===============
```
```
#!htmlcomment
======================================================######              ############   007 BUILD DOCS   ############=====================================================# ``` APS Build Documentation Links =

  * APS2_Build_Documentation Page (nci) - https://accessdev.nci.org.au/trac/wiki/access/APS2_Build_Documentation  
   * OLD Access_NWP_Build_Documentation (nci) https://accessdev.nci.org.au/trac/wiki/access/Access_NWP_Build_Procedures 
   * AGREPS-GE1_Build_Documentation (nci) -  https://accessdev.nci.org.au/trac/wiki/access/AGREPS-GE1_Build_Documentation  

  * APS1 Build Documentation -  https://accessdev.nci.org.au/trac/wiki/access/APS1_Build_Documentation

  * Status of local implementation of UM versions (nci - mdix's ) https://accessdev.nci.org.au/trac/wiki/access/UMVersion_Status UMVersion_Status] mdix's Status of local implementation of UM versions 

  * Building and Managing ACCESS UM Executable  (nci - mjn's) - https://accessdev.nci.org.au/trac/wiki/access/AccessUmBuild ( AccessUmBuild ) 






## azs UKD Links

  * UKD page (nci) https://accessdev.nci.org.au/trac/wiki/access/UKD





```
#!div class="important" 
=============###### USEFUL URLs=================
```
```
#!htmlcomment
======================================================######              ############   008 MISC URLs   ############=====================================================# ``` Miscellaneous/Useful Links = 
 * bom page on nci trac
   * https://trac.nci.org.au/trac/bom 


 * [ACCESS TRAC WIKI MAIN PAGE (nci)](https://accessdev.nci.org.au/trac/wiki/access)


 * [NWP-WG Trac Wiki Main (ngamai)](http://ngamai04.bom.gov.au:8011/APS1)


 * [UM Source browser (old access-svn um repository)](https://access-svn.nci.org.au/trac/um/browser)

 * CYLC User Guide http://cylc.github.io/cylc/html/single/cug-html.html
 * ROSE User Guide http://metomi.github.io/rose/doc/rose.html
  * Rose User Guide: Suites     http://metomi.github.io/rose/doc/rose-rug-suites-I.html
 * The ROSE Nesting suite  ( Stuart Webster nesting suite - u-aa753 )
   * http://collab.metoffice.gov.uk/twiki/bin/view/Support/ROSENestingSuite

 * [https://accessdev.nci.org.au/trac/wiki/access ](https://accessdev.nci.org.au/trac/wiki/access) access trac main page
 * [https://accessdev.nci.org.au/trac/](https://accessdev.nci.org.au/trac/) accessdev trac main page
 * [https://accessdev.nci.org.au/trac/wiki/access/accessdev](https://accessdev.nci.org.au/trac/wiki/access/accessdev) accessdev info (obsolete ? )

 * [Getting Started with Rosanne](https://accessdev.nci.org.au/trac/wiki/access/rosanneUserGuide)
 * [ResetRosanne Page](https://accessdev.nci.org.au/trac/wiki/access//ResetRosanne)




# NCI links
 * http://nci.org.au/
 * [Raijin Quick Reference ](http://nci.org.au/user-support/getting-help/raijin-quick-reference-guide/)




```
#!div class="important" 
==============###### MISC NOTES================# ``` MISC NOTES =
```

   ls -lF /g/sc/fs2/home_bkp/azs/sms_ge2/suites/access_gep/smsfiles
   ls -lF /g/sc/fs1/home/azs/sms_ge2/suites/access_gep/smsfiles

```
```
NOTES from cray course Tue-Fri 9-12/2/2016

  module load perftools
  ftn -o samp264  samp264.f

  pat_build  samp264

  cp  samp264.tqm   samp264.tqm_pat
  vi samp264.tqm_pat
  qsub  samp264.tqm_pat


  pat_report  samp264+pat+28987-210s.xf
  
  pat_report  samp264+pat+28987-210s.xf > out.txt

  pat_build -O  samp264+pat+30494-214s.apa

  app2 samp264+apa+36882-210t.xf

  
```




```
#!div class="important" 
===============###### MISC JOTS================
```


## misc jot points





```

pxs working practice page:
    http://ngamai04.bom.gov.au:8011/APS1/wiki/APSCodeDevPractices





```



```
#!div class="important" 
===============###### EMAIL ADDRESSES================
```
```
#!htmlcomment
======================================================######              ############   009 EMAIL ADDRESS   ############====================================================## ``` Useful email address ==
FROM:  https://accessdev.nci.org.au/trac/wiki/access  

 -->  https://accessdev.nci.org.au/trac/wiki/access/ReportingProblems
```
At Bureau
  ACCESS issues - access@bom.gov.au 
  Modules - appsadmin@bom.gov.au 
  Flurry - flurryhelp@bom.gov.au 
  Ngamai - ngamaihelp@bom.gov.au 
  Twister - css-servicedesk@bom.gov.au        put "Twister:" in the subject
  SAM/Disk Storage - lsdss@bom.gov.au 
  MDT PCs - CSS-ServiceDesk@bom.gov.au 
  Networking - css-servicedesk@bom.gov.au     put "Networking:" in the subject

At NCI
  Bureau staff - bom_help@nf.nci.org.au 
  ACCESS issues - access_help@nf.nci.org.au
```




```
#!div class="important" 
 =========###### OLD URL/LINKS==========
```
```
#!htmlcomment
======================================================######              ############   010 OLD URLs  ############====================================================## ``` OLD LINKS ==
  * [https://sysweb.bom.gov.au/toolbox/login.php](https://sysweb.bom.gov.au/toolbox/login.php) ldap password chsh etc.

  * [http://sysweb.bom.gov.au/wiki/Flurry_cluster](http://sysweb.bom.gov.au/wiki/Flurry_cluster) Old sysweb

  * [https://wiki.bom.gov.au/foswiki/Main/WebHome](https://wiki.bom.gov.au/foswiki/Main/WebHome) Bom Wiki (Foswiki

  * [APS2_Agreps_G_Handover_Documentation](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Handover_Documentation) (ngamai)


  * [APS2_Handover_Documentation ](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Handover_Documentation)(ngamai)

  * [gsd's APS2ImplementationProject](http://ngamai.bom.gov.au:8011/APS1/wiki/APS2ImplementationProject)










-----
# -----end-words-----
```
#!htmlcomment
============================================================
             ############   END-OF-TEXT   ############
             ############   END-OF-TEXT   ############
             ############   END-OF-TEXT   ############
============================================================
```
