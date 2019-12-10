## near real time ACCESS-G3/GE3 data on NCI

**1. ACCESS-G3**

*/g/data/ja4/dev_aps3/access-g/1/yyyymmdd/hh00/* (pre-operational 1/11/2018 - 22/7/2019)

*/g/data/wr45/ops_aps3/access-g/3001/yyyymmdd/hh00/* (operational 23/7/2019 - present)

an/

 ml/ 70 model levels


```
air_temp.grb
area_cld_frac.grb
cld_ice.grb
cld_water.grb
conv_cld.grb
conv_cld_water.grb
ice_cld_frac.grb
lqd_cld_frac.grb
n_cld_droplet_dens.grb
p_half.grb
pressure.grb
spec_hum.grb
vertical_wnd.grb
wnd_ucmp.grb
wnd_vcmp.grb
```


 pl/ 10/20/30/50/70/100/150/175/200/225/250/275/300/350/400/450/500/600/700/750/800/850/900/925/950/975/1000 hPa

```
air_temp.grb
geop_ht.grb
relhum.grb
vertical_wnd.grb
wnd_ucmp.grb
wnd_vcmp.grb
```

 sfc/

```
abl_ht.grb
accum_conv_rain.grb
accum_conv_snow.grb
accum_evap.grb
accum_evap_sea.grb
accum_ls_rain.grb
accum_ls_snow.grb
accum_prcp.grb
av_lat_hflx.grb
av_lwsfcdown.grb
av_mslp.grb
av_netlwsfc.grb
av_netswsfc.grb
av_olr.grb
av_oswrad_flx.grb
av_qsair_scrn.grb
av_sens_hflx.grb
av_sfc_mois_flx.grb
av_sfc_sw_dif.grb
av_sfc_sw_dir.grb
av_swirrtop.grb
av_swsfcdown.grb
av_temp_scrn.grb
av_ttl_cld.grb
av_uwnd10m.grb
av_uwnd_strs.grb
av_vwnd10m.grb
av_vwnd_strs.grb
canopy_wtr_cont.grb
cld_base_gt0p1.grb
cld_base_gt0p5.grb
cld_base_gt2p5.grb
cld_base_gt3p5.grb
cld_base_gt4p5.grb
cld_base_gt5p5.grb
cld_base_gt6p5.grb
cld_base_gt7p9.grb
conv_cldbse_pres.grb
conv_cldtop_pres.grb
de_uwnd10m.grb
de_vwnd10m.grb
dewpt_scrn.grb
fog_fraction.grb
hi_cld.grb
lat_hflx.grb
lnd_mask.grb
low_cld.grb
mid_cld.grb
mslp.grb
prob_vis_1km_ppt.grb
prob_vis_5km_ppt.grb
qsair_scrn.grb
seaice.grb
sens_hflx.grb
sfc_mois_flx.grb
sfc_pres.grb
sfc_temp.grb
snow_amt_lnd.grb
soil_mois.grb
soil_mois2.grb
soil_mois3.grb
soil_mois4.grb
soil_mois_cont.grb
soil_temp.grb
soil_temp2.grb
soil_temp3.grb
soil_temp4.grb
temp_scrn.grb
tmax_scrn.grb
tmin_scrn.grb
topog.grb
ttl_cld.grb
uwnd10m.grb
uwnd_strs.grb
veg_ruff.grb
vis_conv_pptn.grb
vis_ls_pptn.grb
vis_precip.grb
vis_prob.grb
visibility.grb
vwnd10m.grb
vwnd_strs.grb
wndgust10m.grb
```

fc/

 ml/ all 70 levels, hourly to 240, subject to storage capacity

```
air_temp.grb
area_cld_frac.grb
cld_ice.grb
cld_water.grb
conv_cld.grb
conv_cld_water.grb
ice_cld_frac.grb
lqd_cld_frac.grb
n_cld_droplet_dens.grb
p_half.grb
pressure.grb
spec_hum.grb
vertical_wnd.grb
wnd_ucmp.grb
wnd_vcmp.grb
```

 pl/ same pressure levels as analysis, hourly to 84, then 3 hourly to 240

```
air_temp.grb
geop_ht.grb
relhum.grb
vertical_wnd.grb
wnd_ucmp.grb
wnd_vcmp.grb
```

 sfc/ hourly to 240, same set of fields as analysis, except without topog and lnd_mask

fcmm/ ten-minute data from 0-4320 minutes

 ml/ bottom theta level (level number 1) mainly for OceanMap

```
pressure.grb
spec_hum.grb
```

 sfc/

```
03231.grb (unknown field, check with Ivor)
abl_ht.grb
accum_conv_rain.grb
accum_conv_snow.grb
accum_ls_rain.grb
accum_ls_snow.grb
accum_prcp.grb
dewpt_scrn.grb
hi_cld.grb
low_cld.grb
mid_cld.grb
mslp.grb
qsair_scrn.grb
sfc_pres.grb
sfc_temp.grb
temp_scrn.grb
ttl_cld.grb
ttl_col_dry_mass.grb
ttl_col_qcf.grb
ttl_col_qcl.grb
uwnd10m.grb
vwnd10m.grb
wndgust10m.grb
```


** 2. ACCESS-GE3 **

00/12Z with pf # 001-017, 06/18Z with pf 018-034

ml/ all 70 model levels, hourly to 246, subject to storage capacity

```
air_temp.grb
p_half.grb
pressure.grb
spec_hum.grb
vertical_wnd.grb
wnd_ucmp.grb
wnd_vcmp.grb
```

pl/ same set of fields, pressure levels and time steps as ACCESS-G

sfc/ same set of fields and time steps as ACCESS-G





