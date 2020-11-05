```
#!div style="max-width: 1000px; margin: 0 auto;"
[[PageOutline]]
# NWP Suites input data on NCI

## Data inventory

NWP input data  (currently under nas_data)
|# Data|# From|# Size per day|# size per year|# C3|# CE3|# NAS|# G3|# ADEPT|# obsmon  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| bgerr | G3 | 5.7MB | 2GB | x |  | x |  |  |   |
| glu_smc.gz | G3 | 159MB | 58GB | x |  | x | c |  |   |
| glu_varbc.gz | G3 | 1.5MB | 0.55GB | x |  | x | c |  |   |
| obs (includes RAMMSA SST) | C3 getobs | 23GB | 8400GB | x |  | x |  |  |   |
| obs15 | NAS getobs | 17GB | 6200GB |  |  | x |  |  |   |
| gl t+3 dump | G3 | 160GB | ~~58400GB~~ | c |  | c | c | x |   |
| odb2s | C3 | 3.5G | 1300GB |  |  |  |  |  | x  |
| Frames (C3, NAS, ADEPT) | G3 | 11G | 4000GB | x |  | x |  | x |   |
| Total |  |  | ~~79TB~~12TB |  |  |  |  |  |   |
*x means used daily or each cycle. c means used for cold starting

Alternate plan for G3 dumps:
- 6 months of 4/day = 29TB
- 30 months of 1/day = 36TB
Total = 65 TB

3 years is then 100TB

=== Alternate (non-GetObs) obs archive
- /g/data/dp9/da/access-c/obs/radar ~130GB per month
* /g/data/dp9/da/access-c/obs/rainfall ~ 250MB per month
- /g/data/dp9/da/access-c/surf/ascat ~ 250MB per month

The radar data archived here is now static, since the C3 getobs (above) now includes radar data. It should be excluded from ongoing estimates and left where it is. The ascat data might need to be added to the estimates if we start to do soil moisture analysis for high-res systems (likely). Say 9G for 3 years.

=== Static data
- Ancillaries (/g/data/access/ANCIL/APS3 or APS4) 12TB
- Local control files 
 - (/g/data/access/OPS/[control|Data]) 2.5GB
 - (/g/data/access/VAR/[data_64/CovStats|ext/VAR]) 6GB

This should be excluded from estimates as it is small and/or static. I.e. not part of a "3 year archive", but must be kept permanently.

-------

* /g/data/access/VAR/ (2.3T)
* /g/data/access/OPS/ (330G)
* /g/data/access/ANCIL (12T)
* /projects/access/umdir/ancil/data/ (48M)
* /projects/access/umdir/vn10.8/ctldata (289M)
* /g/data/dp9/reana/anc_data/ukmo/ (permission denied)
* /scratch/dp9/ttl548/nas_data/2020/02/ (9.4T)
* /g/data/dp9/da/access-c/obs/radar/202002/ (131G)
* /g/data/dp9/da/access-c/obs/rainfall/202002/ (300M)

Total: ~24.54T

### City Suite (u-bn286)

Including all in above table, 15.7TB per year for inputs, excluding cold start dumps.


### City Ensemble Suite
#### External Inputs (per domain per cycle)
* C3 Analysis (start dump from C3): ~6.8 Gb 
* GE3 Frames: ~2.5 Gb
* GE3 Subareas: ~475 Mb
* Total: ~9.7 Gb

* For a one month trial, for one domain this is ~ 1.2 Tb.
* For CE3 science trials, we ran 2 months per domain: ~17 Tb (7 domains, 2 months per domain).


#### Suite Outputs (from trials - that is, on /scratch/)
* When converted to netCDF, a one month trial for one domain is ~28 Tb.

#### Common Data
* CE3 suite uses the same UM as C3 and along with using similar control data.
 * CE3 has it's own ancillary files but are captured in the City Suite section above.


#### Strategy for reducing holdings
* To reduce the amount of data required for CE3, the following could be adopted:
 * Keep the started dumps from C3 for 6 months before ageing them off.
  * This would require the ability to cold (or warm) start C3 to generate CE3 start dumps - The proposal of keeping G3 start dumps once a day after 6 months means that C3 can be started on any day to produce start dumps for CE3.
  * This would increase the computational cost of trials!
 * The subarea and frames would need to be retained for the full period.

##### Estimates for this proposal
 * Start dumps for all domains for 6 months: 7 (domain) x 4 (cycles) x 183 (days) x 6.8 Gb (start dump) = ~35 Tb
 * Frames (whole period): 7 (domains) x 4 (cycles) x 3 (years) x 365 (days) x 2.5 Gb = 77 Tb
 * Subareas (whole period): 7 (domains) x 4 (cycles) x 3 (years) x 365 (days) x 475 Gb = 15 Tb

 * Total: 127 Tb



### ADEPT
* For 3 ADEPT domains MCM / SCS / ADS 

* External Inputs (per domain per cycle)
* G3 start dump:	  40GB 	used by all 3 domains
* G3 Frames:	  ~6GB 	total for 3 domains
* Ancils:		  ~1TB 	total for 3 domains

### Global Trials

The following is an estimate of input data needed for global suites (assuming 3 years' worth of data are stored on disk), 
* Bufr observational data: ~2T
* OSTIA SST and sea ice files: ~1T

### NAS

200G/24 hours

Total: ~90T

### Error modes for Global hybrid non-coupled trialling

31G/cycle, 124G/day

Total: ~136T

### Others

CE, BARRA and BARPA are outside the scope of this current work in data consolidation. But the data requirements for those are listed [here](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/nwp_suite_input_data/InventoryOthers#). 

## Directory structure
[{
/g/data/<project>/cycle_year/cycle_month/region/
  ancils/
  frames/
  obs/
  sst/
```

## Reanalysis

BARRA 12 km national reanalysis and 1.5km subdomains over Adelaide, Perth, Sydney and Tasmania:
* BARRA-R t+0h Analysis per (6-hour) cycle: 12 G
* BARRA-R t-3h start dump per cycle: 12 G
* BARRA-R SM analysis per cycle: 39 Mb
* BARRA-R daily SST ancillary from OSTIA for one year:  8 Gb
* BARRA-R static ancillary: 125 Gb
* Obs for 2015: 545Gb (aus_local - satellite, conventional, profiler), 284 Gb (ecmwf - conventional, satellite radiances), 9 G (ROMSAF GPSRO)
* BARRA-R ERA-Interim frames for one-year: 11G
* BARRA-R LBC dumps over 9h per cycle: 7Gb
* BARRA-AD, BARRA-SY, BARRA-PH, BARRA-TA static ancillary: 284 Gb

A year of data: 8.3 Tb (Only 1 analysis per day)

## Projections

BARPA 12km projections over central+eastern Australia, and 2.2km over midlatitude Australia and 4.4km over tropical Australia:
* BARPA-R restart dumps per 10-day cycle: 14 Gb
* BARPA-R LBC dumps: 7.2 Gb
* BARPA-R ERA-Interim frames for one year: 275 Gb
* BARPA-R SST ancillary from ERA-Interim for one-year period: 4.3 Gb
* BARPA-R ozone ancillary for one-year period: 3.3 Gb
* BARPA-R aerosols ancillary for one-year period: 29 Gb
* BARPA-R static ancillary: 22 Gb
* BARPA-CT, BARPA-CM SST ancillary from ERA-Interim for one-year period: 5.6Gb, 1.6 Gb
* BARPA-CT, BARPA-CM ozone ancillary for one-year period: 19Gb, 5 Gb
* BARPA-CT, BARPA-CM aerosols ancillary for one-year period: 164 Gb, 45G
* BARPA-CT and BARPA-CM static ancillary: 125Gb, 35Gb

A year of data: 1.3 Tb (assume aerosols and ozone climatology, and thus excluding aerosols and ozone timevarying ancillaries)

# Attachments

- [C3 data flows.pptx](https://accessdev.nci.org.au/trac/attachment/access/nwp_suite_input_data/C3 data flows.pptx)
