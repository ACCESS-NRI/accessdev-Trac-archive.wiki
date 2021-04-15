## near real time ACCESS-G3/GE3 data on NCI

access by joining the relevant projects ja4/wr45 via

https://my.nci.org.au/mancini/project/ja4/join

https://my.nci.org.au/mancini/project/wr45/join

**1. ACCESS-G3**

*/g/data/ja4/dev_aps3/access-g/3001/yyyymmdd/hh00/* (pre-operational 1/11/2018 - 22/7/2019)

*/g/data/wr45/ops_aps3/access-g/1/yyyymmdd/hh00/* (operational 23/7/2019 - present)

hh = 00, 06, 12, 18Z

an/ (analysis, valid at time of model run 00/06/12/18Z)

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

fc/ (forecasts)

 ml/ all 70 levels, hourly to 240, selected fields can be made available upon request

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

 pl/ same pressure levels as analysis, hourly to 84, then 3 hourly to 240, to be made available upon request

```
air_temp
geop_ht
relhum
vertical_wnd
wnd_ucmp
wnd_vcmp
```

 sfc/ hourly to 240, same set of fields as analysis, except without topog and lnd_mask

fcmm/ ten-minute data from 0-4320 minutes

 ml/ bottom theta level (level number 1) mainly for OceanMap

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
ttl_col_wet_mass
ttl_col_qcf
ttl_col_qcl
uwnd10m
vwnd10m
wndgust10m
```


** 2. ACCESS-GE3 **

00/12Z with pf # 001-017, 06/18Z with pf 018-034

ml/ all 70 model levels, hourly to 246, selected fields to be made available upon request

```
air_temp
p_half
pressure
spec_hum
vertical_wnd
wnd_ucmp
wnd_vcmp
```

pl/ same set of fields, pressure levels and time steps as ACCESS-G

sfc/ same set of fields and time steps as ACCESS-G





