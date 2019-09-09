
# BOM Operational ACCESS NWP data on NCI

## 1. APS3

 ** ACCESS-G **

* /g/data/ja4/dev_aps3/access-g/3001/yyyymmdd/hh00 (20181101 - 20190722 : pre-operational trial period)

 3-hourly forecast data in GRIB2 format from marsdev.  Hourly forecast is also available in raw UM format from 01/12/2018 to 22/07/2019

* /g/data/wr45/ops_aps3/access/g/1/yyyymmdd/hh00 (20190723 - present : operational data)

 Hourly forecast data in NetCDF format

an/

 ml/ 70 model levels

```
air_temp
area_cld_frac
cld_ice
cld_water
conv_cld
conv_cld_water
ice_cld_frac
lqd_cld_frac
n_cld_droplet_dens
p_half
pressure
spec_hum
vertical_wnd
wnd_ucmp
wnd_vcmp
```

 pl/ 10/20/30/50/70/100/150/175/200/225/250/275/300/350/400/450/500/600/700/750/800/850/900/925/950/975/1000 hPa

```
air_temp
geop_ht
relhum
vertical_wnd
wnd_ucmp
wnd_vcmp
```

 sfc/

```
abl_ht
accum_conv_rain
accum_conv_snow
accum_evap
accum_evap_sea
accum_ls_rain
accum_ls_snow
accum_prcp
av_lat_hflx
av_lwsfcdown
av_mslp
av_netlwsfc
av_netswsfc
av_olr
av_oswrad_flx
av_qsair_scrn
av_sens_hflx
av_sfc_mois_flx
av_sfc_sw_dif
av_sfc_sw_dir
av_swirrtop
av_swsfcdown
av_temp_scrn
av_ttl_cld
av_uwnd10m
av_uwnd_strs
av_vwnd10m
av_vwnd_strs
canopy_wtr_cont
cld_base_gt0p1
cld_base_gt0p5
cld_base_gt2p5
cld_base_gt3p5
cld_base_gt4p5
cld_base_gt5p5
cld_base_gt6p5
cld_base_gt7p9
conv_cldbse_pres
conv_cldtop_pres
de_uwnd10m
de_vwnd10m
dewpt_scrn
fog_fraction
hi_cld
lat_hflx
lnd_mask
low_cld
mid_cld
mslp
prob_vis_1km_ppt
prob_vis_5km_ppt
qsair_scrn
seaice
sens_hflx
sfc_mois_flx
sfc_pres
sfc_temp
snow_amt_lnd
soil_mois
soil_mois2
soil_mois3
soil_mois4
soil_mois_cont
soil_temp
soil_temp2
soil_temp3
soil_temp4
temp_scrn
tmax_scrn
tmin_scrn
topog
ttl_cld
uwnd10m
uwnd_strs
veg_ruff
vis_conv_pptn
vis_ls_pptn
vis_precip
vis_prob
visibility
vwnd10m
vwnd_strs
wndgust10m
```

fc/

 pl/ same fields and pressure levels as analysis, hourly to 84, then 3 hourly to 240

 sfc/ hourly to 240, same set of fields as analysis, except without topog and lnd_mask

fcmm/ ten-minute data from 0-4320 minutes

 ml/ ottom theta level (level number 1) mainly for OceanMap?

```
pressure
spec_hum
```

 sfc/

```
abl_ht
accum_conv_rain
accum_conv_snow
accum_ls_rain
accum_ls_snow
accum_prcp
dewpt_scrn
hi_cld
low_cld
mid_cld
mslp
qsair_scrn
sfc_pres
sfc_temp
temp_scrn
ttl_cld
ttl_col_dry_mass
ttl_col_qcf
ttl_col_qcl
ttl_col_wet_mass
uwnd10m
vwnd10m
wndgust10m
```

 ** ACCESS-GE **

 00/12Z with pf # 001-017, 06/18Z with pf 018-034

* /g/data/ja4/dev_aps3/access-ge/3001/yyyymmdd/hh00 (pre-operational period 01112018 - 22072019)

* /g/data/wr45/ops_aps3/access-ge/1/yyyymmdd/hh00 (operational data 23072019 - present)

pl/ 3-hourly data with same set of fields and pressure levels as ACCESS-G

sfc/ 3-hourly data except accum_prcp (hourly) with same set of fields as ACCESS-G

## 2. APS2

 all operational APS2 data (ACCESS-G/R/AD/BN/DN/PH/SY/VT) is in NetCDF format

 ** ACCESS-G **

* /g/data/lb4/ops_aps2/access-g/1/yyyymmdd/hh00/ (20160316 - present, cessation to be advised)

an/

 ml/ 70 model levels

```
air_temp
area_cld_frac
cld_ice
cld_water
conv_cld
conv_cld_water
height_rho
height_theta
ice_cld_frac
lqd_cld_frac
p_half
pressure
spec_hum
vertical_wnd
wnd_ucmp
wnd_vcmp
```

 pl/ 1000, 975, 950, 925, 900, 850, 800, 750, 700, 600, 500, 450, 400, 350, 300, 275, 250, 225, 200, 175, 150, 100, 70, 50, 30, 20, 10 hPa

```
air_temp
geop_ht
relhum
vertical_wnd
wnd_ucmp
wnd_vcmp
```

 sfc/

```
abl_ht
accum_conv_prcp
accum_conv_snow
accum_evap
accum_evap_sea
accum_ls_prcp
accum_ls_snow
accum_prcp
av_lat_hflx
av_lwsfcdown
av_mslp
av_netlwsfc
av_netswsfc
av_olr
av_oswrad_flx
av_qsair_scrn
av_sens_hflx
av_sfc_sw_dif
av_sfc_sw_dir
av_swirrtop
av_swsfcdown
av_temp_scrn
av_uwnd10m
av_uwnd_strs
av_vwnd10m
av_vwnd_strs
canopy_wtr_cont
cld_base_gt0p1
cld_base_gt1p5
cld_base_gt2p5
cld_base_gt3p5
cld_base_gt4p5
cld_base_gt5p5
cld_base_gt6p5
cld_base_gt7p9
dewpt_scrn
fog_fraction
hi_cld
lat_hflx
lnd_mask
low_cld
mid_cld
mslp
prob_vis_1km_ppt
prob_vis_5km_ppt
qsair_scrn
seaice
sens_hflx
sfc_mois_flx
sfc_pres
sfc_temp
snow_amt_lnd
soil_mois
soil_mois2
soil_mois3
soil_mois4
soil_mois_cont
soil_temp
soil_temp2
soil_temp3
soil_temp4
temp_scrn
tmax_scrn
tmin_scrn
topog
ttl_cld
uwnd10m
uwnd_strs
veg_ruff
vis_conv_pptn
vis_ls_pptn
vis_precip
vis_prob
visibility
vwnd10m
vwnd_strs
wndgust10m
```

fc/ 3-hourly forecast to 240hr

 pl/ same set of fields and levels as per an/

 sfc/ same set of fields as per an/

restart/ set of fields to cold-start the model (in native non-netcdf format)

```
an_smc.yyyymmddhh00
analysis-increments_yyyymmddhh00
bgerr.2019090100
bk.ppsmc.yyyymmddhh00
iau-start-dump.yyyymmddhh00
```

 ** ACCESS-R **

* /g/data/lb4/ops_aps2/access-r/1/yyyymmdd/hh00 (20160607 - present, not to continue in APS3 with cessation to be advised)

 NWP data as per ACCESS-G but with hourly forecast to 75hr

restart/ pi data is available for 00 and 12z only.  Use mainly to restart access-city models

```
an_smc.auslam.yyyymmddhh00
analysis-increments_yyyymmddhh00
iau-start-dump.0.yyyymmddhh00
iau-start-dump.yyyymmddhh00
pi_20190901hh/
```

 ** ACCESS-city (xx = AD/BN/DN/PH/SY/VT) **

* /g/data/lb4/ops_aps2/access-xx/3001/yyyymmdd/hh00 (pre-operational data 20170723 - 20180319)

* /g/data/lb4/ops_aps2/access-xx/1/yyyymmdd/hh00 (operational data 20180320 - present)

 same set of fields and levels as per ACCESS-G but with hourly forecast to 36hr, plus

fcmm/ ten-minute data to 2160 minutes

```
accum_prcp
accum_rainfall
accum_snowfall
dewpt_scrn
mslp
qsair_scrn
sfc_pres
sfc_temp
temp_scrn
uwnd10m
vwnd10m
```

## 3. APS0/APS1

 As per [legacy operational data on NCI](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/opdata_on_nci#)

 Please contact Kelsey.druken@ anu.edu.au and Tan.Le@ bom.gov.au for your data requirements for APS0 (2009-2013) and/or APS1 (2013-2016)

