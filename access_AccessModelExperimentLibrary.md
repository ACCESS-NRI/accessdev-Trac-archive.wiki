
----
```
#!html
<h1 style="text-align: center; color: blue"> NECTAR Climate and Weather Science Laboratory</h1>
<h1 style="text-align: center; color: blue"> Work Package 1</h1>
<h1 style="text-align: center; color: blue"> ACCESS Simulation and Modelling</h1>
<h1 style="text-align: center; color: darkgreen"> ACCESS Model Experiment Library</h1>
```
----



[[PageOutline]]

[MichaelNaughton and MartinDix]

This is the web page for the ACCESS Model Experiment Library of standard supported ACCESS experiments for various model configurations. These can be used as is or used as a starting point for setting up more specialised cases.  Experiments are set up to run on *raijin* at NCI, using rose/cylc from the ACCESS control server machine *accessdev* or the UMUI user interface on *accesscollab* or *accessdev*, depending on the experiment.  

Information on the *accessdev* control server is available at the link: [access/accessdev](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/accessdev#).  General UM and ACCESS introductory information is also available from the ARCCSS CMS wiki [http://climate-cms.unsw.wikispaces.net/Unified+Model](http://climate-cms.unsw.wikispaces.net/Unified+Model).  Further information on Work Package 1 of the NECTAR CWSL, including links to NECTAR websites, is available at [AccessNectarCwsl](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessNectarCwsl#).

Please contact us (m.naughton@bom.gov.au, martin.dix@csiro.au, scott.wales@unimelb.edu.au) if you have feedback or suggestions regarding the ACCESS experiment library or this website, or the general access_help@nf.nci.org.au to report problems.

As at the end of May 2014, this library is being made available to the broad ACCESS research community for testing and use.  The Usability Testing Pack instructions and feedback documentation will be emailed to all ACCESS users and other contacts in the Australian climate and weather community, and a copy attached here for reference. 

# Library of standard ACCESS experiments and test cases

## Climate experiment configurations

 * [ACCESS 1.0 and 1.3 AMIP configurations](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/ACCESS_AMIP_testcases#) (MartinDix)
 * [ACCESS 1.0 coupled model](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/ACCESS1.0_raijin#) (MartinDix)
 * [ACCESS 1.0 coupled model under Rose](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/ACCESS1.0_rose#) (IanCampbell & MartinDix)
 * [ACCESS 1.4 coupled model](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/ACCESS1.4#) (Hailin Yan, Dave Bi and Martin Dix)

 * [UM N48 standard test cases](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/N48_testcases#) (MartinDix)
 * [GA4.0 standard test cases](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/GA4.0_testcases#) (MartinDix)
 * [GA6.0 standard test cases](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/GA6.0_testcases#) (MartinDix)

## NWP configurations (forecast-only)

#### ACCESS-C : High-resolution limited area "city-scale" models
 
 * [APS1 ACCESS City (aps1_access_c)](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/op_aps1_access_c#) - Operational 4km High-resolution NWP Forecast City Model (WenmingLu)
 
 * [APS1 ACCESS City (access_c_vn7.8_1.5km)](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/re_access_c_vn7.8_1.5km#) - Research 1.5km High-resolution NWP Forecast City Model (WenmingLu)
 * [APS1 ACCESS Variable Domain (access_x_vn7.8_1.5km)](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/re_access_x_vn7.8_1.5km#) - Research 1.5km High-resolution NWP Forecast Domain-on-demand Model (WenmingLu)
 * [APS1 ACCESS Variable Domain (access_x_vn7.6_4km)](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/re_access_x_vn7.6_4km#) - Research 4km High-resolution NWP Forecast Domain-on-demand Model (WenmingLu)


 * [AMOS 2014 ACCESS-C presentation and poster](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/APS1_ACCESS_C_amos_slides#) (WenmingLu & MichaelNaughton)

 * Stuart Webster's vn 8.5 EndGame configurations
   * [ARCCSS CMS documentation on NCI implementation of nested model suite](http://climate-cms.unsw.wikispaces.net/UM+Nested+Models) (ScottWales)
   * Other related versions in use:
     * vn8.5 SREP (YiXiao)
     * vn 8.5 ACCESS-C setup (WenmingLu)
     * vn 8.5 Bushfire Modelling (RobFawcett)    

#### ACCESS-G : Global

 * [APS2 ACCESS Global Domain (access_g_vn8.2_25km)](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/re_access_g_vn8.2_25km#) - Research 25km-resolution NWP Global Model Forecast (IanCampbell & YiXiao) 

## NWP configurations (data assimilation & forecast)

#### SREP : Limited area models with assimilation of radar data
 
 * [BoM SREP NWP Suite Documentation](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/srep_nci#) (YiXiao)

#### ACCESS-G : Global

 * [APS2-development ACCESS-G N512 25km resolution BoM research global NWP medium-range assimilation-forecast suite](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/n512_nci#) (YiXiao)
 * [Operational ACCESS-G/R/C data archived under RDSI project rr4 at NCI](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/opdata_on_nci#) (TanLe)

## Special-purpose configurations

 * [ACCESS Single Column Model](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/SCM_testcases#) (MartinDix)

## Limited Area Climate Model

 * [ACCESS Limited Area Climate Model Prototype](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/ACCESS_LAM_prototype#) (PeterDobrohotoff)

## United Kingdom Chemistry and Aerosols Model (UKCA)
 * [access/UKCA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/UKCA#)

## Nudging
 * [access/Nudging](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/Nudging#)

## Gregorian Calendar
 * [Gregorian Calendar](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/GregorianCalendar#)

## CABLE

 * CABLE has its own set of standard stand-alone experiments. See https://trac.nci.org.au/trac/cable/wiki/CableUserGuide.


## Potential new standard experiments 

Please contact us if you're particularly interested in any of these, if you have an experiment that you think would be a good candidate for the standard library or if there's something else you'd particularly like to see.

 * Transpose AMIP  (http://www.metoffice.gov.uk/hadobs/tamip/)
 * AGREPS NWP ensemble
 * UKCA

## Reproducibility and validation

 * [Notes on reproducibility and validation of experiments](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/Reproducibility#) (MartinDix)
 * [QC for ACCESS CMIP5 Experiments](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/CMIP5_QC#)

# Training materials

 * [Program and materials for 26 Mar 2014 ACCESS User Training](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessUserTraining26Mar2014#)

## Out-of-date Experiments

 * [APS1 ACCESS-C 4 km resolution "City" model NWP high-resolution forecast suite using rose](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/APS1_ACCESS_C_new#)
 * [APS1 ACCESS-C 4 km resolution "City" model NWP high-resolution forecast suite](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/APS1_ACCESS_C#)

# Links

 * [ACCESS wiki home page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/WikiStart#)
 * [ACCESS CWSL -- main page for CWSL WP1 ACCESS project](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/AccessNectarCwsl#)
