[[PageOutline]]
# Status of local implementation of UM versions
** *Newest at the top* **



## vn9.1
[MartinDix 11/7/14]
Met Office internal release. UM, JULES and GCOM repositories patched. 

GCOM 4.7 built from https://access-svn.nci.org.au/trac/GCOM/browser/branches/dev/Share/gcom4.7_access_config
Module added to ~access/modules/gcom

Branch https://access-svn.nci.org.au/svn/um/browser/branches/dev/vn9.1/local_changes/ modified for NCI installation. To create ~access/umdir/vn9.1, check out branch on accessdev, and run

```
rose stem --group=nci_install -S CENTRAL_INSTALL=true
```

### rose stem tests
N48 build and run works in the vn9.1/local_changes/ branch
```
rose stem --group=nci_n48_noomp
```

rose-ana tests also work (data in /g/data/access/KGO/standard_jobs/rose/nci_n48/vn9.1/ copied from an NCI run).

### Stand alone suite
I upgraded the vn9.0 example suite (au-aa120) to vn9.1 using the supplied upgrade macros. Note that this has to be done with the command line. Upgrading from within rose edit fails horribly with confusing error messages (Paul Creswell says this is a known problem).

In each of the app directories, run
```
rose app-upgrade vn9.1
```
This uses the upgrade scripts from /g/data/access.dev/rose-meta. The um upgrade also requires a copy of the vn9.0/ctldata directory from raijin.


## vn9.0

### vn9.0 example job
[MartinDix 11/6/14]


vn9.0 external release comes with a sample N48 EG suite. au-aa120 (revision 397) is a version modified to build and run at NCI. Build extracts on accessdev and compiles on raijin.

### Testing vn9.0 advance N512 EndGame run through rose-stem

[AsriSulaiman, 14/04/2014] 


Test run of UM vn9.0 N512 EndGame completed successfully using sample initial condition and increment files from UKMO. 
More details [here](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/RoseStem_VN9.0_N512_EndGame#).

### vn9.0 advance

[MartinDix, 24/03/2014] 


Advance provision of the internal version, provided by Douglas 2014-03-21 (i.e. same as Met Office internal release)

Patches installed on branches:

https://access-svn.nci.org.au/trac/um/browser/branches/test/Share/UM9.0_advance 

https://access-svn.nci.org.au/trac/jules/browser/branches/dev/mrd599/UM9.0_advance/

Includes directory fcm-make/nci_x86_ifort with our build configuration. UM includes about 20 extra revisions compared to the advance testing pre-release.

### vn9.0 pre-release testing

[MartinDix, 24/03/2014] 


Pre-release version vn9.0 RC1 (release candidate) supplied by Paul Cresswell 2014-02-21

https://access-svn.nci.org.au/trac/um/browser/branches/test/mrd599/vn9.0_pretest 

https://access-svn.nci.org.au/trac/jules/browser/branches/dev/mrd599/UM9.0_advance

Added install and model tasks and build configurations for NCI to the UM branch.





## vn8.6 GA6
[Peter Uhe 23/7/2014]

 - Set up umui for vn8.6 on accessdev. 
 - Standard GA6 N96 job at vn8.6 is vaaod




## vn8.4 PS33 for APS2
 * [azs, Wed 4/6/2014] [ACCESS BoM UM VN8.4 Work Notes](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessBom_UM_VN8.4_PS33_WorkNotes#) 

 




## Building and Managing UM Executables

[MichaelNaughton and IanCampbell, March 2014]


[access/AccessUmBuild](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessUmBuild#) Page documenting use cases for UM Building and testing; created in preparation for March ACCESS-CWSL Training Workshop
