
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

To use Accessdev and the ACCESS model you first need to [create an account](https://my.nci.org.au/mancini/signup/) at NCI and [register for the ACCESS project](https://my.nci.org.au/mancini/project/access/join).

Once you've registered you'll want to log on to *accessdev* and set up [[Guides/SSH|SSH agent access]] so that you don't have to enter your password each time you log on. There are two ways to run the model - the [UMUI system](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/umuiUserGuide#) and the new [Rose interface](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/RunningRoseAcessdev#). The one to use depends on the model version you're using - running ACCESS 1.x uses the UMUI while Rose is used for new development.

You may also want to look at setting up [VNC access](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/vncUserGuide#) if you're not on a high-bandwidth connection, this can greatly improve the performance of the user interfaces (the UMUI in particular  suffers over a slow X11 connection).

## ACCESS User Training Mar. 2016

This course is aimed at current, new and prospective ACCESS users, to equip people for working with the new Rose-Cylc based ACCESS weather and climate systems.

 [Information and Registration](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessUserTrainingMar2016#)

 [Programme](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessUserTrainingMar2016Program#)

## ACCESS Wiki

 [ACCESS Model Documentation and Reference](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access#)

 [Supported ACCESS Model Experiments](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessModelExperimentLibrary#)

 [Updates for the ACCESS Community](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessUserBulletins#)

 [User Guides](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/UserGuides#)

## Getting Help

The ACCESS community has a support team made up of staff from the Bureau of Meterology, CSIRO, the Centre of Excellence for Climate Systems Science and NCI, who can be reached at the ACCESS helpdesk [mailto:access_help@nf.nci.org.au access_help@nf.nci.org.au]. 

There are a number of wikis that you can get information from about the model, including:
 - [ARCCSS CMS Wiki](http://climate-cms.unsw.wikispaces.net/UM)
 - [Unified Model Shared Repository Service](http://code.metoffice.gov.uk)
 - [Met Office Collaboration Wiki](http://collab.metoffice.gov.uk) (requires registration)
 - [NCAS Wiki](http://cms.ncas.ac.uk)

There is also a Met Office collaboration mailing list for external users of the Unified Model, email [mailto:UM_collaboration@metoffice.gov.uk UM_collaboration@metoffice.gov.uk] to sign up.

# Acknowledgements

*accessdev* was developed as part of the NeCTAR [CWSlab](http://cwslab.nci.org.au) project by BoM, CSIRO, ARCCSS CMS and NCI

[{
#!html
<center>
<a href="http://cawcr.gov.au"><img src="http://cawcr.csiro.au/wp-content/uploads/2015/08/CAWCR-logos-e1440147415279.png" alt="CAWCR Logo" height=50></a><br/>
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
