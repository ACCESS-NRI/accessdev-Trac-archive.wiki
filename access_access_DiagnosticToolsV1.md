**NESP2.5 milestone for June 2017: Diagnostic Toolkit version 1**
This document describes the computer programs published as the NESP milestone# 2: Diagnostic Toolkit version 1. The programs were written/used for investigating the key systematic errors in a high resolution (60 km grid) version of the current ACCESS atmospheric model (with the GA7 climate configuration). The result of this investigation was documented in the NESP2.5 milestone# 1, which has been published as a NESP ESCC Hub technical report (link?).
	The computer programs are written mainly using the NCAR Command Language (NCL) and FORTRAN. The NCL programs use its standard library functions, the documentation of which may be found at: http://www.ncl.ucar.edu/Document/Functions/list_alpha.shtml. A brief documentation of the diagnostics and the programs used to calculate the diagnostics is given below. See the tech report mentioned above for a detailed scientific discussion of the diagnostics and of the model systematic errors. The computer programs and some netCDF files containing the intermediate results of the computation are made available through a code repository (link?).

**Diagnostics for surface climate errors.** The main diagnostics used for the surface climate are seasonal mean surface temperatures (tas), sea-level pressures (psl), and the shortwave (rss) and longwave (rsl) radiations. The computer programs used to calculate these diagnostics are:

By using your nci account you can download the scripts and the link is:
[https://trac.nci.org.au/svn/access_tools/NESP_diagnostics/trunk](https://trac.nci.org.au/svn/access_tools/NESP_diagnostics/trunk)

```
compTimMean_CGCM-Obs_SurfFdls.ncl 
compTimMean_CGCM-Obs_SurfRadFdls.ncl 
plot_SeasMeans_ObsMod_SurfFlds.ncl
plot_SeasMeans_ObsMod_SurfRadFlds.ncl
```


The first two programs calculate the time mean surface fields from three dimensional (longitude, latitude, time) climate variables from all months, as well as from months corresponding to four standard seasons (December-January-February (DJF), March-April-May (MAM), June-July-August (JJA), and September-October-November (SON)). The results of these calculations are output as two netCDF files (ObsMods_SurfFdls_TimMean.nc, ObsMods_SurfRadFdls_TimMean.nc). These netCDF files are then used as inputs to two plotting programs (the third and fourth files above) to produce geographical plots of the seasonal mean fields and the associated errors.

**Diagnostics for upper-level circulations.** The diagnostics used for examining errors in the upper-level circulations are: the eddy stream function (psi) and velocity potential (chi) at the 200-hPa level, and the storm tracks (vsq) at 500 hPa. The programs that calculate and plot these diagnostics are:

```
plot_SeasMeans_ObsMod_Flds.ncl
comp_StormTracksSyn_ObsMods.ncl
```


The first program plots the geographical plots of the seasonal mean fields and the associated errors. The inputs to this program are again the three dimensional (longitude, latitude, lev@500, time) circulation fields (psi, chi, and vsq). The psi and chi variables were calculated using the NCL function “uv2sfvpF” from the zonal and meridional winds. The second program calculates the storm track diagnostics (squares of the 2-8 day filtered eddy meridional wind anomalies at 500 hPa).

**Diagnostics for the Hadley and Walker circulations.** The Hadley and Walker circulations were represented as the meridional and (equatorial) zonal overturning stream functions, respectively. The following programs calculate and plot these diagnostics:


```
 compZonMeanHC_ObsMod_mon_LoRes.ncl
 compEqMeanWC_ObsMod_mon.ncl
 plot_ZonMeanHC_ModsObs.ncl 
 plot_EqMeanWC_ModsObs.ncl
```


The inputs to first two programs are the four-dimensional (longitude,latitude,level,time) meridional wind and the irrotational component of the zonal wind, respectively. The programs write out the computed meridional and equatorial zonal overturning stream functions, respectively, in two netCDF files. The latter are then used as inputs to the two plotting programs (the third and fourth above) to illustrate the seasonal mean Hadley and Walker circulations and the errors associated with them.

**Diagnostics for tropical rainfall errors.**



  

