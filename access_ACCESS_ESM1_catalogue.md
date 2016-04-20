# ACCESS-ESM1 catalogue

The output for all runs is located on raijin in /g/data1/p66/txz599/ACCESS/archive/{run_name}. Atmosphere and land output are in UM binary format (pp-files) and ocean output in netcdf format.

## Concentration driven runs (prescribed atmospheric CO,,2,,)

**1. PI-C2C-09A** 
* Pre-industrial control run from year 1 to 325
* Prescribed LAI
* Executables used
  * Atmosphere:  /short/p66/txz599/ACCESSHOME/bin/um_hg3.exe-mct-CABLE2_cc-20140318
  * Ocean: /short/p66/txz599/ACCESSHOME/bin/mom4_MPI1-bgc.mct.20140117.RJ
  * Sea Ice: /short/p66/txz599/ACCESSHOME/bin/cice4.1_access-mct-6p-20140117
* Land parameters
  * CABLE name list: /home/599/txz599/CABLE-AUX/UMC/cable_cnp_only_switches.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.nc

**2. PI-C2C-09B**
* Pre-industrial control run from year 1 to 325
* Prognostic LAI
* Executables used
  * Atmosphere:  /short/p66/txz599/ACCESSHOME/bin/um_hg3.exe-mct-CABLE2_cc-20140318
  * Ocean: /short/p66/txz599/ACCESSHOME/bin/mom4_MPI1-bgc.mct.20140117.RJ
  * Sea Ice: /short/p66/txz599/ACCESSHOME/bin/cice4.1_access-mct-6p-20140117
* Land parameters
  * CABLE name list: /home/599/txz599/CABLE-AUX/UMC/cable_switches.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.nc

**3. PI-C2C-10A**
* Pre-industrial control run from year 326 to 1000
* Prescribed LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: ~access/data/ACCESS_CMIP5/exec/mom4_MPI1-bgc.mct.20140117.RJ
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches.nml
* Ocean parameters
  * BGC parameters: /projects/access/data/ACCESS_CMIP5/bgc_y0001/bgc_param_oct13b.nc


**4. PI-C2C-10B**
* Pre-industrial control run from year 326 to 1000
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: ~access/data/ACCESS_CMIP5/exec/mom4_MPI1-bgc.mct.20140117.RJ
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /projects/access/data/ACCESS_CMIP5/bgc_y0001/bgc_param_oct13b.nc


## Emission driven runs (prescribed CO,,2,, emissions)

**1. PI-EDC-10T**


