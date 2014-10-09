
```
#!div style="max-width: 800px; margin: 0 auto;"
[[PageOutline]]
# *accessdev:* The ACCESS model control server 
***accessdev*** is the NCI server that provides configuration and run control for the Australian Community Climate and Earth-System Simulator (the ACCESS model)

It allows researchers to:
 - Develop new configurations of ACCESS for climate & weather modelling
 - Share model code & configuration
 - Submit and view running jobs on Raijin, NCI's HPC system

## First Steps

Since you can see this page you've already got an account at NCI. To log onto the *accessdev* server (accessdev.nci.org.au) you'll also need to register as an ACCESS user, which you can do by emailing [mailto:access_help@nf.nci.org.au access_help@nf.nci.org.au]. Registering allows you to log on to *accessdev* as well as access the model code repositories at [https://access-svn.nci.org.au/trac/](https://access-svn.nci.org.au/trac/).

Once you've registered you'll want to log on to *accessdev* and set up [[Guides/SSH|SSH agent access]] so that you don't have to enter your password each time you log on. There are two ways to run the model - the [nciwiki:umuiUserGuide UMUI system] and the new [nciwiki:RunningRoseAcessdev Rose interface]. The one to use depends on the model version you're using - running ACCESS 1.x uses the UMUI while Rose is used for new development.

You may also want to look at setting up [nciwiki:vncUserGuide VNC access] if you're not on a high-bandwidth connection, this can greatly improve the performance of the user interfaces (the UMUI in particular  suffers over a slow X11 connection).

[nciwiki:'Moving from Accesscollab' Existing users of the UMUI on the accesscollab server] can easily move to *accessdev*, then *accessdev* allows them to see and run jobs on both servers.

## More Information

The following links go into more detail about the various components of *accessdev*:

### Rose & Cylc
[[TitleIndex(Rose/,hideprefix,format=hierarchy)]]

  - [nciwiki:RunningRoseAcessdev Getting Started with Rose]
  - [nciwiki:cylcUserGuide Cylc]
  - [nciwiki:RoseCylcFAQ Rose/Cylc FAQ]
  - [roses svn repository trac browser (au)](https://accessdev.nci.org.au/trac/browser/roses)
  - [nciwiki:rose Additional Rose and Cylc documentation]
### UMUI
  - [nciwiki:umuiUserGuide Getting Started with UMUI]
### UM
  - [UM Documentation pages](https://accessdev.nci.org.au/umdocs)
### SMS
  - [nciwiki:sms ACCESS SMS documentation (BoM)]

## ACCESS Experiment Library

 [nciwiki:AccessModelExperimentLibrary Wiki page of supported ACCESS Model Experiments]

## Getting Help

The ACCESS community has a support team made up of staff from the Bureau of Meterology, CSIRO, the Centre of Excellence for Climate Systems Science and NCI, who can be reached at the ACCESS helpdesk [mailto:access_help@nf.nci.org.au access_help@nf.nci.org.au]. 

There are a number of wikis that you can get information from about the model, including:
 - [ARCCSS CMS Wiki](http://climate-cms.unsw.wikispaces.net/UM)
 - [Met Office Collaboration Wiki](http://collab.metoffice.gov.uk) (requires registration)
 - [NCAS Wiki](http://cms.ncas.ac.uk)

There is also a Met Office collaboration mailing list for external users of the Unified Model, email [mailto:UM_collaboration@metoffice.gov.uk UM_collaboration@metoffice.gov.uk] to sign up.

## ACCESS User (NCI) Bulletins

https://trac.nci.org.au/trac/access/wiki/AccessUserBulletins

# Acknowledgements

*accessdev* was developed as part of the NeCTAR [CWSlab](http://www.nectar.org.au/climate-and-weather-science-laboratory) project by BoM, CSIRO, ARCCSS CMS and NCI

[{
#!html
<center>
<a href="http://cawcr.gov.au"><img src="http://www.cawcr.gov.au/image/banner2.jpg" alt="CAWCR Logo" height=50></a><br/>
<a href="http://www.climatescience.org.au"><img src="http://www.climatescience.org.au/sites/all/themes/coeclean/images/coe/logo_coecss.jpg" alt="ARCCSS Logo" height=50></a>
<a href="http://nci.org.au"><img src="http://nci.org.au/wp-content/themes/nci/img/img-logo-large.png" alt="NCI Logo" height=50></a>
</center>
</div>
```

# Developer Home

Information for sysadmins and developers are available on the [[Development]] homepage

# Recent Wiki Changes
[[RecentChanges(,5)]]
]}
