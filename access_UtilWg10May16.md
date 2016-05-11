```
#!html
<h1  style="text-align: center; color: green">APS Utilities Development, Maintenance and Documentation</h1>
```
----

[[PageOutline]]
[Back to ACCESS Wiki front page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access#)


[Bureau (ngamai) utilities portal ](http://ngamai04.bom.gov.au:8011/APS1/wiki/APSUtilsWG)

# Minutes for 10th May 2016 
People: Lawrie, Tomasz, Mike, Susan, Robin, Nathan, Wenming, Tan, Peter




1. First of all, Martin has provided an updated tool to manage the land/sea mask. See the ticket

https://accessdev.nci.org.au/trac/ticket/258 

Codes at https://code.metoffice.gov.uk/svn/utils/access/branches/dev/martindix/r133_mask_tools/mask_tools/




2. Susan has updated the work on suite_audit util,
 * The ticket of this work is https://code.metoffice.gov.uk/trac/utils/ticket/5
 * utc/local time is discussed to be employed in the util
 * suite_usage: wall time, memory, exit status etc.
 * suite_task_run_time: average time of a cycle
 * var_task: cost function start and finish value
 * max_vertical_wind:




3. Susan updated the progress on obspy,
 * suite id is u-ac398; u-ad221 with BoM STASH from Lawrie
 * suite u-ac402 is a copy of u-aa670 but with working obspy task
 * verify is assigned to Tan to have a look
 * issues about calling sub-suite in a main suite is discussed




4. Tan has updated some work,
 * archival scripts are ready; single day archival tested OK; more through tests to be done when space available
 * Tan to test obstat from ECMWF; Wenming to send Tan SMS wiki; see Tan's email for details
 ```
    Hi all,

    I have installed obstat obtained from ECMWF on raijin, to access, run

    module load obstat

    The original tar ball is /short/dp9/ttl548/obstat_package_201605.tar.gz
    The installation process is done under /short/dp9/ttl548/obstat where I made some changes to the build script for our own environment on raijin.
    There are some docs under $OBSTAT_HOME/doc directory ($OBSTAT_HOME defined after module load)
    I will try to find somewhere on svn to put the code there, once I have cleaned up the mess in my working directory.

    Tan

 ``` 
 



5. Lawrie's SMOCS updates
 * Lawrie and Wenming have tried to make a module of SMOCS; the module setup is working
 * Lawrie will clean up the codes and then make the module officially available

6. Lawrie's STASH updates
 * profile names in MO STASH are inconsistent between packages and models and different to ours
 * Changing to standard names based on UM global suite for easier comparison.
 * Older scripts being replaced by new ones using the rose stash utilities.

            defining a set of standard names based on UM global model suite for easier comparison.
          * started the STASH for ensemble suites
 * Lawrie mentioned ROSE_MACRO util in rose

