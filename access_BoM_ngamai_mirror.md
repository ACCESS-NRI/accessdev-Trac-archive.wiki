```
#!html
<h1 style="text-align: center; color: blue">ACCESS-SVN AND MOSRS MIRROR REPOSITORIES</h1>
<h1 style="text-align: center; color: green">   ----------- ON NGAMAI AND RAIJIN -----------</h1>
<font face="verdana" color="green">
```
[[PageOutline]]













# access-svn repositories with mirrors on ngamai

The following repositories are mirrored at BoM (url of NCI original and BoM mirror given below). 
Most also have associated trac project on ngamai. 

 * UM
   *  NCI url: https://access-svn.nci.org.au/svn/um             

   *  BoM Mirror      !svn://ngamai04/access/svnrep/um          

   *  url of associated trac project at BoM  http://ngamai04.bom.gov.au:8011/um   



 * OPS
   *  NCI url: https://access-svn.nci.org.au/svn/ops             

   *  BoM Mirror      !svn://ngamai04/access/svnrep/ops          
 
   *  url of associated trac project at BoM  http://ngamai04.bom.gov.au:8011/ops   



 * VAR
   *  NCI url: https://access-svn.nci.org.au/svn/var             

   *  BoM Mirror      !svn://ngamai04/access/svnrep/var          

   *  url of associated trac project at BoM  http://ngamai04.bom.gov.au:8011/var   



 * SURF
   *  NCI url: https://access-svn.nci.org.au/svn/surf            

   *  BoM Mirror      !svn://ngamai04/access/svnrep/surf         

   *  url of associated trac project at BoM  http://ngamai04.bom.gov.au:8011/surf   



 * JULES
   *  NCI url: https://access-svn.nci.org.au/svn/jules            

   *  BoM Mirror      !svn://ngamai04/access/svnrep/jules         

   *  url of associated trac project at BoM:  N/A  



 * ROSE SUITES
   *  NCI url: !svn+ssh://axs599@accessdev.nci.org.au/home/access-svn/roses_au_svn          

   *  BoM Mirror      !svn://ngamai04/access/svnrep/au            

   *  url of associated trac project at BoM: N/A  



* FURTHER MIRRORS ADDED TO LIST. See section below:



Synchronicity of the ngamai mirrors with the master at NCI are done by 3 cron jobs which run every 10 minutes on ngamai04 under the **'access**' userid.
```
*/10  * * * * /access/svnrep/beans/svnsync_um_rep.csh
*/10  * * * * /access/svnrep/beans/svnsync_ops_rep.csh
*/10  * * * * /access/svnrep/beans/svnsync_au-jules-surf-var.csh
```
Documentation on how the mirror repositories were set up are documented within the scripts.



 * NOTE that userid axs599 was used in the  URL for the AU (ROSE SUITES) repository on accessdev. 

  substitute it with your own NCI userid if you want to access the repository using url in that form.




## [20th Aug 2015] Additional ngamai mirrors of repositories at access-svn at NCI
* The following access-svn repositories are now also mirrored on ngamai similar repositories listed in the section above.


  * nwp
  * utils
  * UM_Admin
  * GCOM
  * cap
  * odb        


* Existing cron job /access/svnrep/beans/svnsync_au-jules-surf-var.csh updated to sync the 6 additional mirror repositories.




# ngamai mirrors of UKMO Shared Repositories
 * [ Fri 15/5/2015]

 * The following UKMO shared repositories are available using "svn:" protocol from ngamai04
   * ** um      :    !svn://ngamai04/access/svnrep/umx         ** 
   * ** jules   :    !svn://ngamai04/access/svnrep/julesx      ** 
   * **  gcom    :    !svn://ngamai04/access/svnrep/gcomx       ** 
   * **  roses-u :    !svn://ngamai04/access/svnrep/roses-ux   ** 
   * New MOSRS repositories to be added - see section below

Availability is from within BoM network only.

 * Synchronisation is set for every 10 minutes with master repositories:
  * ** !https://code.metoffice.gov.uk/svn/um      ** 
  * ** !https://code.metoffice.gov.uk/svn/jules   **
  * ** !https://code.metoffice.gov.uk/svn/gcom    **
  * ** !https://code.metoffice.gov.uk/svn/roses-u **







## raijin mirrors of  UKMO Shared repositories

 * Since mirror of UKMO share repository at NCI is made available on accessdev only, rsync is made of ngamai mirror to raijin:~access/bom where it is available to users in "access" group.



 * The following repositories are available through svn "!file://" protocol on raijin
  * umx           **  !file:///projects/access/bom/umx          **
  * julesx         **  !file:///projects/access/bom/julesx       **
  * gcomx       ** !file:///projects/access/bom/gcomx       **
  * roses-ux   ** !file:///projects/access/bom/roses-ux    **






## Additional MOSRS repository to add to mirrored list

 * verx (ver) already added
 * ops, var etc yet to be added





# Useful Links

 * Copy of this page on ngamai -> ​http://ngamai04.bom.gov.au:8011/APS1/wiki/RepositoryMirror  (Accessible from BoM network only)

 * Met Office Science Repository Service MOSRS (Shared Repository) -> https://code.metoffice.gov.uk  ( MOSRS userid & pw required)

 * Scott's page on MOSRS repository mirror available from accessdev : https://accessdev.nci.org.au/trac/wiki/Admin%20Guides/Shared%20Repository%20Mirror

 * access-svn trac projects -> https://access-svn.nci.org.au/trac/ ( Useful for repository & source browsing,  NCI userid & pw required )

 * access-svn repository list  - > https://access-svn.nci.org.au/svn/ (Not as useful as trac source browser above)

 * access-svn documentation page -> https://accessdev.nci.org.au/trac/wiki/access/access-svn

 * APS2 Build Documentation -> https://accessdev.nci.org.au/trac/wiki/access/APS2_Build_Documentation

 * APS1 Build Documentation -> https://accessdev.nci.org.au/trac/wiki/access/APS1_Build_Documentation

 * accessdev trac main page: https://accessdev.nci.org.au/trac

 * accessdev ACCESS project ( trac wiki) main documentation page:  https://accessdev.nci.org.au/trac/wiki/access 









