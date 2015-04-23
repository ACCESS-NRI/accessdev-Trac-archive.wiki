



# Repositories with mirror on ngamai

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






#### Synchronicity of the ngamai mirror with the master at NCI is done by 3 cron jobs which run every 10 minutes on ngamai04 under the **'access**' userid
```
*/10  * * * * /access/svnrep/beans/svnsync_um_rep.csh
*/10  * * * * /access/svnrep/beans/svnsync_ops_rep.csh
*/10  * * * * /access/svnrep/beans/svnsync_au-jules-surf-var.csh
```
Documentation on how the mirror repositories were set up are documented within the scripts.



 ** NOTE that userid axs599 was used in the  URL for the AU (ROSE SUITES) repository on accessdev. 

 ** substitute with your own NCI userid if you want to access the repositoty using url in that form.



