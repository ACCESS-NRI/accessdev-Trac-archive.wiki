```
#!div style="max-width: 1000px; margin: 0 auto;"
[[PageOutline]]
# NWP Suites input data on NCI

## Data inventory

### City Suite (u-bn286)

* /g/data/access/VAR/ (2.3T)
* /g/data/access/OPS/ (330G)
* /g/data/access/ANCIL (12T)
* /projects/access/umdir/ancil/data/ (48M)
* /projects/access/umdir/vn10.8/ctldata (289M)
* /g/data/dp9/reana/anc_data/ukmo/ (permission denied)
* /scratch/dp9/ttl548/nas_data/2020/02/ (4.7T)
* /g/data/dp9/da/access-c/obs/radar/202002/ (131G)
* /g/data/dp9/da/access-c/obs/rainfall/202002/ (300M)

Total: ~19.84T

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

#### ADEPT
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

## Directory structure
[{
/g/data/<project>/cycle_year/cycle_month/region/
  ancils/
  frames/
  obs/
  sst/
```# Attachments

- [C3 data flows.pptx](https://accessdev.nci.org.au/trac/attachment/access/nwp_suite_input_data/C3 data flows.pptx)
