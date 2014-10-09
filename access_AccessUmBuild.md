
----
```
#!html
<h1 style="text-align: center; color: blue"> Building and Managing ACCESS UM Executables</h1>
```
----
[[PageOutline]]



This page aims to provide a top-level list of use cases and links to documentation about building and managing ACCESS UM executables.

[MichaelNaughton, March 2014]

## Standard UM executables

 * Location, documentation
 * A10/13
 * APS1
 
## UMUI build jobs

 * vn6.x - vn8.6
 * Location, documentation
 * A10/13
 * [APS1 ACCESS NWP Build Procedures](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/Access_NWP_Build_Procedures#) (AsriSulaiman et al)
 * APS2

## Building UM small executables

 * [Building UM small executables](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/UMSmallExecs#) (MartinDix)
  
## Rose build jobs
 
 * vn8.x / GA6 onwards 
 * developing for APS2
 * [aa054](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/UMRoseExecs#) standard Rose build job for vn8.5 + GA6 branch (IanCampbell)
 * [aa059 and aa063](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/UMStandAloneExecs#) Stand alone Build Suites (MichaelNaughton & IanCampbell)

## Building with code modifications

 * where to make code modifications, and how to run fcm make2 interactively to re-build
 * committing changes to um svn branches
 * creating patches for passing changes back to Met Office 

## Pre-builds vs full builds

 * ScottWales UMUI pre-builds
 * Pre-builds with Rose ?

## Compiler settings and versions

 * debug / safe / reproducible / high
   * what do they mean?
   * what do we need?

## Interactive debugging

 * [access/TotalviewCylc](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/TotalviewCylc#)

## Notes

 * rmifdf -- Until recently, UM versions used ifdef's for different physics options instead of run-time switching, leading to requirement for separate executables for each application.  Physics ifdefs have been mostly (completely) removed from vn8.5 (8.6) onwards, and coupled-model ifdefs will be removed at vn9.0, so from this point on a single executable for each model version can be used for all ACCESS applications.
 * GA branches -- For GA versions up to GA5, building from special GA branches was required, as GA code was not fully included in UM trunk; from vn8.6 GA6 onwards full GA versions will be available in UM trunk versions.
 * A shared SVN repository will be used for UM versions from later in 2014, which will replace the access-svn UM repository for developments from that version onwards (but not respectively for earlier versions).  A shared Rose experiment repository is also planned.

  
## Links

 * [ACCESS wiki home page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/WikiStart#)
 * [UMVersion_Status wiki page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/UMVersion_Status#) Status of local implementation of UM versions
 * [ACCESS Model Experiment Library wiki page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessModelExperimentLibrary#)
