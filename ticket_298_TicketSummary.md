# Assimilating Himawari-8/AHI clear-sky radiances in APS3 global suite

## Aim

1. Single observation test - look at vertical and horizontal spread of an CSR radiance
2. Effect of AHI CSR radiances on 4DVAR convergence
3. "OSDP 6 - SatRad processing of geostationary clear-sky radiances" reports,
   a. "Improvement in analysed winds and humidities between 400 and 800 hPa has been observed."
   b. "how well it [analysis] is fitted by moisture-sensitive channels on other instruments: this has been found to be improved in more cases than not."

   These 2 findings will be tested in our configuration

## Experimental Set-up

### Overview

#### Suites used

Following 2 suites were used,

| **Type** | **Suite** | **Summary of changes** | **Comment** |
| --- | --- | --- | --- |
| | | | |
| Control | u-aj730 | | A copy of the standard APS3 global suite, u-ag312@24892 (equivalent to UKMO PS38 suite). 

 **Note.** At the particular revision when the suite was copied the trial period was 20160515T06 - 20160731T12. This suits my purpose as H8/AHI CSR data are available from marsdev starting from May 2016 (???? when????) |
| Trial | u-aj977 | | a copy of u-aj730 with modifications to make OPS tasks for AHI CSR work |

**Note 1.** u-ag312 differs from PS38 suite, u-ad365: see rose-suite.conf

**Note 2.** There was an error introduced to u-ag312, which propagated to all child suites including u-aj730 and u-aj977. The error was the use of PS37 initial VarBC file instead of PS38 one, which meant the coefficients for FY-3B and Himawari-8 were missing. The 2 suites were updated to use PS38 initial VarBC file

#### OPS build used

My development OPS branch is r3192_810_ahicsr_bom_bufr
  * Before making any changes I built this and did a quick test to see if it produces same Aircraft varobs. The Aircraft varobs files from this build is identical to the build, '/projects/access/nwpdir/share/APS3/OPS/ops-2016.03.0'.

  * See [here](https://code.metoffice.gov.uk/trac/ops/ticket/810) for OPS code changes to make Ops_CreateODB correctly do the Bufr-to-ODB conversion of Bufr files received from MSC
 
### Turning on gl_ops_process_ahiclear app and related apps


### Impact of a Single Observation

* Create a Bufr file which contains a single observation

## Results

### Impact of a Single Observation


## Useful information

* MetDB subtype used for AHI CSR is 'HIMCSR'
* In the suite the task name is 'ahiclear'
* In Fortran source, 'OpsMod_ObsInfo/OpsMod_ObsGroupInfo.f90' the obsgroup used is 'ObsGroupAHIClr'
 
## ToDo

1. Need to modify "gl_get_bufr_nci" app
   * Rename ahiclear Bufr file to HIMCSR_1.bufr

2. In "gl[um]_ops_process_background_ahiclear" tasks may need to modify MetDB elements file
   * the repetition may not match what's in ODB
