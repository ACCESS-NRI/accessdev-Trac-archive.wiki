# Statistical Model Output Collection System  (nee: Bodo)

= Philosophy and Objectives=

  * Automatically collect as many statistics as possible with no preconceptions on what is or isn't useful. (The avoid surprises principle)
      * ALL output fields
      * ALL output times
      * ALL models
  * Save results in common format 
  * Structure so specific directory/file structure is at upper levels so that the underlying processes are as general as possible.
  * Develop tools to interrogate the data for various purposes
      * Quantify model health (e.g. do the statistics stray from expected ranges)
      * Evaluate the differences between models
          - for model upgrades
          - assess physics and resolution effects between g, r, c etc over extended periods
  
# Implementation 

## Collection stage 

   TBD

## Harvesting Programs

   TBD

### Known Bugs
  * Name translation errors
     * accumulated precip is identified as accum_prcp_rate_pa which propagates through the rate calculations
     * maximum screen temperature is identified as temp_scrn


### To Do List

  * Energy integral calculation for model monitoring purposes.
  * Add in percentile binning to augment/replace the binning process.
  * Submodel domain generation (e.g. r,c in g; c in r; tc in g?)
  * Sub-region (e.g. NH, SH, tropics etc) for global domains.
  * Efficiency improvements:
       * Speed up binning routines
       * parallelize in python
 
# File Locations

Collections:

   Root directories:
        NCI: raijin:/g/data1/dp9/ljr548/SMOCS
        flurry:/g/ns/cw/access/climate-data-1/SMOCS

Underlying structure:

        modelID/Year/Month/modelID_YYYYMMDDHH.json


## Preliminary results

## Model Comparisons

[ACCESS-G  APS1 vs 00pl](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/SMOCS/g-aps1-00pl#)
