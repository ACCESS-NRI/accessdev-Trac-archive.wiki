```
#!div style="max-width: 1000px; margin: 0 auto;"
[[PageOutline]]
# Getting Connected to Accessdev

## NCI Account

The ACCESS research model is exclusively run at [NCI](http://nci.org.au/), the National Computational Infrastructure. NCI provide supercomputing access to Australian researchers through a merit-based allocation scheme. You will need a NCI account to use the ACCESS model, to register visit their [account management](https://my.nci.org.au/mancini) page.

Through the account management system you can also request to join project groups, which is how compute and storage grants are managed. This is where you can connect to your group's compute project. For details on how to create a new project please see NCI's information pages.

For information on how to use NCI's facilities, including how to log in, the different storage systems and how to submit jobs to the supercomputer queue see NCI's [supercomputer user's guide](https://opus.nci.org.au/display/Help/Gadi+User+Guide).

NCI provide support to users via an email helpdesk to assist with general issues at `help@nci.org.au`. The ACCESS community also has a specialist helpdesk at `cws_help@nci.org.au` for issues specific to the ACCESS model.

 * **[Register at NCI](https://my.nci.org.au/mancini)**

### ACCESS Group Membership

As the ACCESS model contains licensed software we require users to register before using the model. To register [request to join the ACCESS group](https://my.nci.org.au/mancini/project/access/join) on NCI's account system. We may contact you to verify your use of the model is covered by the licence.

Joining the ACCESS group provides access to the Accessdev server, used to configure and run models, and to the model input and ancillary data which is stored on Gadi.

 * **[Request to join the ACCESS group](https://my.nci.org.au/mancini/project/access/join)**

### Met Office Account

To access the source code for the atmospheric component of ACCESS, the UK Met Office's Unified Model, as well as the database of model configurations, please ask `cws_help@nci.org.au` for an account on https://code.metoffice.gov.uk. This site is a shared development platform for all groups using the Unified Model, and provides access to ticketing systems where you can track [science](https://code.metoffice.gov.uk/trac/gmed/wiki) and [model code](https://code.metoffice.gov.uk/trac/um/wiki) changes.

You are welcome to create new code branches in the shared environment once you have an account, however please read and follow the [working practices](https://code.metoffice.gov.uk/trac/um/wiki/working_practices) of the model when you do so.

 * **Request a Met Office Account from `cws_help@nci.org.au`**

### CABLE Account

To access the source code for CABLE, the land surface model used in ACCESS, you will need to [register](https://trac.nci.org.au/trac/cable/wiki/CableRegistration) with the CABLE group at NCI. For routine use you won't need to do this, there are pre-compiled versions of the model available in the ACCESS area on Gadi. You can find more information about CABLE at https://trac.nci.org.au/trac/cable.

### MOM

You can find information about the MOM ocean model, the ocean component of ACCESS, at http://mom-ocean.org. There is no need to register to access the model's source code.

## Required Software

### X11

While Rose has a command-line interface available the best way to use it is via its graphical interface. To use this your computer will need X11 support. Linux computers come with this by default, for Windows and Mac computers you may need extra software.

You can check if X11 is working by running:
[{
ssh -X abc123@gadi.nci.org.au xclock
```
replacing `abc123` with your NCI username. If X11 is working you will get a window with a little clock in it, if it isn't you'll get `Error: Can't open display`.

While we don't provide support for your workstation the following software enables X11 on Mac and Windows:

 * **Mac: http://www.xquartz.org/** (This is included by default on some older versions of OSX)
 * **Windows: http://x.cygwin.com/**

### VNC Access

If you are on a high latency connection, for instance when connecting from overseas, X11 may become extremely slow. In this case you can try using the NCI virtual desktop environment which is more efficient on slow connections (http://vdi.nci.org.au/help). Once connected to a virtual desktop you can then connect to accessdev. 

### SSH & SSH Agent

In order to create secure connections between Accessdev and Gadi you'll need to have a SSH agent running on your workstation. See our [SSH guide](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/Guides/SSH#) for details on how to set this up.

  * **[SSH guide](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/Guides/SSH#)**

With the SSH configuration set up you can log on to Accessdev with

```
ssh access
```

or add the settings manually to the command line

```
ssh -oForwardAgent=true -oForwardX11=true abc123@accessdev.nci.org.au
```
replacing `abc123` with your NCI username.

To setup Cylc communication between Gadi and Accessdev run
```
accessdev-gadi-setup
```
This allows jobs running on Gadi to tell the Cylc server when they have completed or run into an error.

### GPG Agent

To securely store your Met Office password for the UM code and configuration browsers you need to set up a GPG agent on Accessdev. To set up your account to see the Rose database and UM source code run
```
mosrs-setup
```

Once you have run the setup program you can relog into Accessdev and run
```
mosrs-auth
```
to save your Met Office password for 12 hours. 

Check that this has worked by running
```
svn info https://code.metoffice.gov.uk/svn/um
```
It may ask for a password the first time you run 'svn info', as it hasn't seen the server before, but after that a password should no longer be required.

## Checking your Configuration

To check your configuration is working correctly, and that Rose will be able to submit model runs to the Gadi supercomputer, you can run the command:
```
check-access-setup
```

This will perform a variety of checks, with suggestions on how to best fix any issues:
```
[pass] X11 display connected
[pass] SSH Agent is running on your workstation
[pass] Cylc can connect to Accessdev in batch mode
[pass] Cylc can connect to Gadi in batch mode
[pass] Cylc can see Accessdev from Gadi
[pass] Rose can access local suites
[pass] FCM can access local code repository
[----] Rose cannot access shared suites (not required)
    * Follow instructions at https://code.metoffice.gov.uk/trac/home/wiki/AuthenticationCaching#ACCESSNCI
    * Use 'rosie go --prefix=au' to see only the local suite directory
[----] FCM cannot access shared code repository (not required)
[pass] FCM can access shared code mirror
Your default project for cylc jobs is w35
    * You can change this in your '~/.rashrc' file on Accessdev
```

If you get errors with the SSH connections, make sure you can manually SSH from Gadi to Accessdev and back - you may need to approve the server's host key manually.

<!--
## Running a test suite

You are now ready to run your first test suite. A good first model to run is a low-resolution climate model such as [u-aa894: GA6 N96](https://code.metoffice.gov.uk/trac/GA/wiki/GAJobs/u-aa894). To run this model (you will need a Met Office account):

```
# On Accessdev:
rosie checkout u-aa894
cd ~/roses/u-aa894
rose edit
```

This will bring up the Rose interface. You may see a few metadata errors, these can safely be ignored.

Set the site to 'NCI Raijin' in 'Suite Conf' => 'UM Hosts':

![rose-site.png,center,width=80%](https://github.com/ACCESS-NRI/accessdev-Trac-archive/blob/main/attachments/wiki/GettingConnected/rose-site.png,center,width=80%)

You should then save the site change, which will allow you to press the 'play' button in the tool bar (or Tools->Run Suite in the menu) to start the model run.

Model output will be placed on Raijin, output for each time period appears under `~/cylc-run/u-aa894/work`, and log files appear under `~/cylc-run/u-aa894/logs`

-->

=== More Info

For information on how to use Rose with the UM see the **[UM Training Website](https://code.metoffice.gov.uk/doc/um/)**
# Attachments

- [rose-site.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GettingConnected/rose-site.png)
