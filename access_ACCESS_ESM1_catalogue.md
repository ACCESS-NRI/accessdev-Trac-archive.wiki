# ACCESS-ESM1 catalogue

The output for all runs is located on raijin in /g/data1/p66/txz599/ACCESS/archive/{run_name}. Atmosphere and land output are in UM binary format (pp-files) and ocean output in netcdf format.\\
**Note:** as of 01/2019 the ESM1 output has been moved to a different location. Most of the output is now stored here:

/OSM/CBR/OA_ACCESS_ESM1/work

This folder is accessible from a CSIRO machine (i.e. ruby or pearcey). You might need to contact Tilo Ziehn (tilo.ziehn@csiro.au) to obtain permission to access to this folder.

As small number of runs have been archived and stored on tape on raijin in:

txz599/ACCESS

Runs that have been archived and moved to tape are marked with "*".

## Concentration driven runs (prescribed atmospheric CO,,2,, concentrations)

### Control runs

**1. PI-C2C-09A**^* 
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

**2. PI-C2C-09B**^*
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

**5. PI-C2C-10T**
* Pre-industrial control run from year 501 to 1000
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

### Historical runs

**6. HI-C2C-10E**
* Historical run from year 1850 to 2005
* Prescribed LA
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc

**7. HI-C2C-10F**
* Historical run from year 1850 to 2005 (ensemble member 1)
* Prognostic LA
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**8. HI-C2C-10U**
* Historical run from year 1850 to 2005 (ensemble member 2)
* Prognostic LA
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc 

**9. HI-C2C-10V**
* Historical run from year 1850 to 2005 (ensemble member 3)
* Prognostic LA
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc 

**10. HI-noAA-10T**
* Historical run (no anthropogenic aerosols) from year 1850 to 2005 (ensemble member 1)
* Prognostic LA
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**11. HI-noAA-10U**
* Historical run (no anthropogenic aerosols) from year 1850 to 2005 (ensemble member 2)
* Prognostic LA
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc

**12. HI-noAA-10V**
* Historical run (no anthropogenic aerosols) from year 1850 to 2005 (ensemble member 3)
* Prognostic LA
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc


### Future scenarios

**13. RCP-26-10E**
* Future scenario RCP2.6 run from year 2006 to 2100
* Prescribed LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: /short/p66/hxy599/ACCESS/bin/cice4.1_access-mct-12p-20160111
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc

**14. RCP-26-10F**
* Future scenario RCP2.6 run from year 2006 to 2100 (ensemble member 1)
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: /short/p66/hxy599/ACCESS/bin/cice4.1_access-mct-12p-20160111
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc 

**15. RCP-26-10U**
* Future scenario RCP2.6 run from year 2006 to 2100 (ensemble member 2)
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: /short/p66/hxy599/ACCESS/bin/cice4.1_access-mct-12p-20160111
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**16. RCP-26-10V**
* Future scenario RCP2.6 run from year 2006 to 2100 (ensemble member 3)
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: /short/p66/hxy599/ACCESS/bin/cice4.1_access-mct-12p-20160111
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**17. RCP-45-10E**
* Future scenario RCP4.5 run from year 2006 to 2100
* Prescribed LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc

**18. RCP-45-10F**
* Future scenario RCP4.5 run from year 2006 to 2100 (ensemble member 1)
* Prognostic LAI 
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**19. RCP-45-10U**
* Future scenario RCP4.5 run from year 2006 to 2100 (ensemble member 2)
* Prognostic LAI 
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**20. RCP-45-10V**
* Future scenario RCP4.5 run from year 2006 to 2100 (ensemble member 3)
* Prognostic LAI 
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**21. RCP-85-10E**
* Future scenario RCP8.5 run from year 2006 to 2100
* Prescribed LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc

**22. RCP-85-10F**
* Future scenario RCP8.5 run from year 2006 to 2100 (ensemble member 1)
* Prognostic LAI 
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**23. RCP-85-10U**
* Future scenario RCP8.5 run from year 2006 to 2100 (ensemble member 2)
* Prognostic LAI 
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**24. RCP-85-10V**
* Future scenario RCP8.5 run from year 2006 to 2100 (ensemble member 3)
* Prognostic LAI 
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

### Climate sensitivity runs

**25. PI-1PCT-10A**
* 1% increase in CO,,2,, every year from year 801 to 950 
* Prescribed LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc

**26. PI-1PCT-10B**
* 1% increase in CO,,2,, every year from year 801 to 950 
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

**27. PI-1PCT-10C**
* 1% increase in CO,,2,, (radiation only, set to 285 ppm for land and ocean) every year from year 801 to 950 
* Prognostic LAI
* Executables used
  * Atmosphere: /short/p66/txz599/ACCESSHOME/bin/um_hg3.exe-mct-CABLE2_cc-20150807
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc

**28. PI-1PCT-10D**
* 1% increase in CO,,2,, (land and ocean only, radiation set to 285 ppm) every year from year 801 to 950 
* Prognostic LAI
* Executables used
  * Atmosphere: /short/p66/txz599/ACCESSHOME/bin/um_hg3.exe-mct-CABLE2_cc-20150811
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.280.nc

**29. PI-4co2-10B**^*
* 4 times CO,,2,, run from year 801 to 950 
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/oct13b/bgc_param.285.nc


## Emission driven runs (prescribed CO,,2,, emissions)

### Control runs

**30. PI-EDC-10T**^*
* Pre-industrial control run from year 801 to 1000
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

### Historical runs

**31. HI-EDC-10A**
* Historical run from year 1850 to 2005
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

### Future scenarios

**32. RCP85-EDC-10A**
* Future scenario RCP8.5 run from year 2006 to 2100
* Prognostic LAI
* Executables used
  * Atmosphere: ~access/data/ACCESS_CMIP5/exec/um_hg3.exe-mct-CABLE2_cc-20140317 
  * Ocean: /short/p66/hxy599/ACCESS/bin/mom4_MPI1-bgc.mct_carbon.20140828
  * Sea Ice: ~access/data/ACCESS_CMIP5/exec/cice4.1_access-mct-12p-20140303
* Land parameters
  * CABLE name list: /projects/access/data/ACCESS_CMIP5/um_control/access1.3/cable_cnp_only_switches2.nml
* Ocean parameters
  * BGC parameters: /short/p66/txz599/ACCESSHOME/ocean_restart/aug14/bgc_param.aug14.fe_0p45.285co2.nc

