```
#!html
<div style="max-width: 800px; margin: 0 auto;">
<img src="https://accessdev.nci.org.au/trac/chrome/site/accesslogo.gif" alt="ACCESS Logo">
```
[[PageOutline]]
# *accessdev:* The ACCESS model control server 
***accessdev*** is the NCI server that provides configuration and run control for the Australian Community Climate and Earth-System Simulator (the ACCESS model)

It allows researchers to:
 - Develop new configurations of ACCESS for climate & weather modelling
 - Share model code & configuration
 - Submit and view running jobs on Raijin, NCI's HPC system

## First Steps

Since you can see this page you've already got an account at NCI. To log onto the *accessdev* server (accessdev.nci.org.au) you'll also need to register as an ACCESS user, which you can do by emailing [mailto:access_help@nf.nci.org.au access_help@nf.nci.org.au]. Registering allows you to log on to *accessdev*, as well as access the pre-2015 model code repository at [https://access-svn.nci.org.au/trac](https://access-svn.nci.org.au/trac); note that trac ticket services are now available on [accessdev_trac](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/Home#) or the [MOSRS shared repository](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/#).  

Once you've registered, you'll want to log on to *accessdev* and set up [SSH agent access](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/sshUserGuide#) so that you don't have to enter your password each time you log on. There are two ways to run the model - the [UMUI system](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/umuiUserGuide#) and the new [Rose on Accessdev" Rose interface](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/"Rose/Running#). The one to use depends on the model version you're using - running ACCESS 1.x uses the UMUI while Rose is used for new development.

You may also want to look at setting up [VNC access](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/vncUserGuide#) if you're not on a high-bandwidth connection, this can greatly improve the performance of the user interfaces (the UMUI in particular  suffers over a slow X11 connection).

[from Accesscollab' Existing users of the UMUI on the accesscollab server](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/'Moving#) can easily move to *accessdev*, then *accessdev* allows them to see and run jobs on both servers.

## More Information

The following links go into more detail about the various components of *accessdev*:

 - Rose & Cylc
  - [Rose on Accessdev" Getting Started with Rose](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/"Rose/Running#)
  - [Cylc](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/cylcUserGuide#)
  - [and Cylc FAQ" Rose/Cylc FAQ](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/"Rose/Rose#)
  - [roses svn repository trac browser (au)](https://accessdev.nci.org.au/trac/browser/roses)
  - [Additional Rose and Cylc documentation](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/rose#)
 - UMUI
  - [Getting Started with UMUI](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/umuiUserGuide#)
 - SMS
  - [ACCESS SMS documentation (BoM)](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/sms#)

## ACCESS Experiment Library

 [Wiki page of supported ACCESS Model Experiments](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessModelExperimentLibrary#)

## Getting Help

The ACCESS community has a support team made up of staff from the Bureau of Meterology, CSIRO, the Centre of Excellence for Climate Systems Science and NCI, who can be reached at the ACCESS helpdesk [mailto:access_help@nf.nci.org.au access_help@nf.nci.org.au]. See ReportingProblems for hints on how to make a problem report more likely to be addressed quickly.

There are a number of other wikis with information about the model, including:
 - [ARCCSS CMS Wiki](http://climate-cms.unsw.wikispaces.net/UM)
 - [Met Office Collaboration Wiki](http://collab.metoffice.gov.uk) (requires registration)
 - [NCAS Wiki](http://cms.ncas.ac.uk)

There is also a Met Office collaboration mailing list for external users of the Unified Model, email [mailto:UM_collaboration@metoffice.gov.uk UM_collaboration@metoffice.gov.uk] to sign up.

## ACCESS User (NCI) Bulletins

Latest: !#2 [June 2014](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessbulletinJun2014#)
  Previous bulletins are indexed at AccessUserBulletins.

## Acknowledgements

*accessdev* was developed as part of the [NeCTAR CWSlab project](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessNectarCwsl#) by BoM, CSIRO, ARCCSS CMS and NCI 

```
#!html
<center>
<a href="http://cawcr.gov.au"><img src="http://cawcr.csiro.au/wp-content/uploads/2015/08/CAWCR-logos-e1440147415279.png" alt="CAWCR Logo" height=50></a><br/>
<a href="http://www.climatescience.org.au"><img src="http://www.climatescience.org.au/sites/all/themes/coeclean/images/coe/logo_coecss.jpg" alt="ARCCSS Logo" height=50></a>
<a href="http://nci.org.au"><img src="http://nci.org.au/wp-content/themes/nci/img/img-logo-large.png" alt="NCI Logo" height=50></a>
</center>
</div>
```

----

# Info for *accessdev* administrators

 * [*accessdev* trac wiki](https://accessdev.nci.org.au/trac/wiki)
 * [06] [Configuration and operation of accessdev](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessDevOperation#)
 * [ScottWales 22/02/2013] [Adding new users (raijin, access-svn)](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/NewUser#)
 * [RobinBowen 28/08/2013] [Adding new administrators (access_help, access_users, trac, access-svn)](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/NewAdmin#)
 * [ACCESS Raijin documentation page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessRaijinDocumentation#)
 * [Rosebud Development](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/RosebudDev#)
