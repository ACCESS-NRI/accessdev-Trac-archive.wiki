ACCESS Users (NCI) Bulletin !#3, July 2014. Welcome to the second ACCESS Users (NCI) Bulletin. 

 - accessdev is in production.

   For details read    https://trac.nci.org.au/trac/access/wiki/accessdev 
    "*Accessdev is the NCI server that provides configuration and run control for the Australian Community Climate and Earth-System Simulator (the ACCESS model)*"

 - Moving from accesscollab or from cherax to accessdev ?  

   Please read  https://trac.nci.org.au/trac/access/wiki/Moving%20from%20Accesscollab

   The existing UMUI environments on accesscollab and on cherax are being phased out. They will continue to be supported, but new model configurations and the new rose/cylc environment will only be available on accessdev.

 - Rose version 2014-XX will be installed XXXX. USERS WILL NEED TO REVIEW THEIR SUITES AND A RELOAD MAY BE REQUIRED.
               https://github.com/metomi/rose/blob/2014-05/CHANGES.md
               https://trac.nci.org.au/trac/access/wiki/RunningRoseAcessdev

 - Cylc version XXX will be installed XXXX. USERS WILL NEED TO REVIEW THEIR SUITES AND A RELOAD MAY BE REQUIRED.
               http://cylc.github.io/cylc/changes.html
               https://trac.nci.org.au/trac/access/wiki/cylcUserGuide

 - Documentation for the UM versions supported on Accessdev is now available at https://accessdev.nci.org.au/umdocs. This includes technical and scientific documentation of the various UM components

 - New info XXXX.

 - cdat-lite module updated (on raijin and ngamai). Fixed an error in reading some UM packed files. Added an option so that calendar basetime is set to the input data base time rather than to 1970-01-01. Set the environment variable 
```
export PP_BASETIME=model
```
to use this.

You are receiving this because you are a member of the ACCESS group on NCI computers.

Email    *access_help@nci.org.au*    for support and to report issues in using ACCESS infrastructure at NCI.

Previous bulletins are indexed at AccessUserBulletins.

The email list    *access_users@lists.hpsc.csiro.au*    is used to send system notices to members of this group. Please do not reply to this list.
