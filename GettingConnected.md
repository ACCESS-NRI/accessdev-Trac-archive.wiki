```
#!div style="max-width: 1000px; margin: 0 auto;"
[[PageOutline]]
# Getting Connected to Accessdev

## NCI Account

The ACCESS research model is exclusively run at [NCI](http://nci.org.au/), the National Computational Infrastructure. NCI provide supercomputing access to Australian researchers through a merit-based allocation scheme. You will need a NCI account to use the ACCESS model, to register visit their [account management](https://my.nci.org.au/mancini) page.

Through the account management system you can also request to join project groups, which is how compute and storage grants are managed. This is where you can connect to your group's compute project. For details on how to create a new project please see NCI's information pages.

For information on how to use NCI's facilities, including how to log in, the different storage systems and how to submit jobs to the supercomputer queue see NCI's [supercomputer user's guide](http://nci.org.au/user-support/getting-help/raijin-user-guide/).

NCI provide support to users via an email helpdesk to assist with general issues at `help@nf.nci.org.au`. The ACCESS community also has a specialist helpdesk at `access_help@nf.nci.org.au` for issues specific to the ACCESS model.

### ACCESS Group Membership

As the ACCESS model contains licensed software we require users to register before using the model. To register [request to join the ACCESS group](https://my.nci.org.au/mancini/project/access/join) on NCI's account system. We may contact you to verify your use of the model is covered by the licence.

Joining the ACCESS group provides access to the Accessdev server, used to configure and run models, and to the model input and ancillary data which is stored on Raijin. The ACCESS group also has a variety of [climate-science related software](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/Raijin Apps#) available, beyond Raijin's default modules.

### Met Office Account

To access the source code for the atmospheric component of ACCESS, the UK Met Office's Unified Model, as well as the database of model configurations, please ask `access_help@nf.nci.org.au` for an account on https://code.metoffice.gov.uk. This site is a shared development platform for all groups using the Unified Model, and provides access to ticketing systems where you can track [science](https://code.metoffice.gov.uk/trac/gmed/wiki) and [model code](https://code.metoffice.gov.uk/trac/um/wiki) changes.

You are welcome to create new code branches in the shared environment once you have an account, however please read and follow the [working practices](https://code.metoffice.gov.uk/trac/um/wiki/working_practices) of the model when you do so.

### CABLE Account

To access the source code for CABLE, the land surface model used in ACCESS, you will need to [register](https://trac.nci.org.au/trac/cable/wiki/CableRegistration) with the CABLE group at NCI. For routine use you won't need to do this, there are pre-compiled versions of the model available in the ACCESS area on Raijin. You can find more information about CABLE at https://trac.nci.org.au/trac/cable.

### MOM

You can find information about the MOM ocean model, the ocean component of ACCESS, at http://mom-ocean.org. There is no need to register to access the model's source code.

## Required Software

### X11

http://www.xquartz.org/

http://x.cygwin.com/

### SSH Agent

wiki:Guides/SSH

### GPG Agent

### VNC Access

http://vdi.nci.org.au/help

## Running a test suite
```# Attachments

- [rose-site.png](https://accessdev.nci.org.au/trac/attachment/GettingConnected/rose-site.png)
