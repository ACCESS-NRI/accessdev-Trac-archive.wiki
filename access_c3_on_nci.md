## near real time ACCESS-C3/CE3 data on NCI

access by joining project wr45 via

https://my.nci.org.au/mancini/project/wr45/join

**1. ACCESS-C3**

*/g/data/wr45/dev_aps3/access-xx/3001/yyyymmdd/hh00/* (pre-operational 10/08/2020 - 24/09/2020)

*/g/data/wr45/ops_aps3/access-xx/1/yyyymmdd/hh00/* (operational 25/09/2019 - present)

xx = ad (Adelaide), bn (Brisbane), dn (Darwin), ph (Perth), sy (Sydney), vt (Vis-Tas) domain
     nq (north Queensland) to be made available soon-ish

hh = hourly at 00, 01, ..., 23Z

an/ (analysis, valid hourly at time of model run)

 ml/ 80 model levels


```
air_temp
area_cld_frac
cld_ice
cld_water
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
accum_evap
accum_prcp
accum_rain
accum_snow
canopy_wtr_cont
cld_base_gt0p1
cld_base_gt0p5
cld_base_gt2p5
cld_base_gt3p5
cld_base_gt4p5
cld_base_gt5p5
cld_base_gt6p5
cld_base_gt7p9
de_uwnd10m (de-staggered wind at pressure point grid)
de_vwnd10m
dewpt_scrn
dewpt-scrn_proxy
fog_fraction
h_eff_ruff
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
tiles_pot_et
topog
ttl_cld
uwnd10m
uwnd_strs
veg_ruff
vis_conv_pptn
vis_excl_prcp
visibility
vis_ls_pptn
vis_prob
vwnd10m
vwnd_strs
wndgust10m
```

fc/ (forecasts, available four times a day at 00, 06, 12, 18Z runs)

 ml/ all 80 levels, hourly to 36hr for 00, 06 12Z runs, and 48hr for the 18Z run

```
air_temp
area_cld_frac
cld_ice
cld_water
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

 pl/ same pressure levels as analysis

```
air_temp
geop_ht
relhum
vertical_wnd
wnd_ucmp
wnd_vcmp
```

 sfc/ same set of fields as analysis, except without topog and lnd_mask, plus

```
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
maxcol_hail_diam
maxcol_refl
max_maxcol_vert_wnd
max_updraft_helicity
max_wndgust10m
min_updraft_helicity
radar_refl_1km
```

fcmm/ ten-minute data from 0-2160 minutes

 ml/ bottom theta level (level number 1) mainly for OceanMap

```
pressure
spec_hum
```

 sfc/

```
abl_ht
accum_prcp
accum_rain
accum_snow
dewpt_scrn
hi_cld
low_cld
maxcol_hail_diam
maxcol_refl
mid_cld
mslp
n_lightning_fl
qsair_scrn
radar_refl_1km
sfc_pres
sfc_temp
temp_scrn
ttl_cld
ttl_col_dry_mass
ttl_col_wet_mass
ttl_col_qcf
ttl_col_qcl
uwnd10m
vis_excl_prcp
vis_prob
vwnd10m
wndgust10m
```


** 2. ACCESS-CE3 **

*/g/data/wr45/ops_aps3/access-xxx/1/yyyymmdd/hh00/* (operational 01/12/2020 - present)

xxx = bne (Brisbane), sye (Sydney), vte (Vis-Tas) domain
other domains as per C3 to be added soon-ish

hh = six hourly at 00, 06, 12, 18Z

00/12Z with pf # 001-011, 06/18Z with pf 018-028

ml/ all 80 model levels, hourly to 42, U/V only, other fields to be made available upon request

```
air_temp
p_half
pressure
spec_hum
vertical_wnd
wnd_ucmp
wnd_vcmp
```

pl/ same set of fields, pressure levels and time steps as ACCESS-C3, only available upon request

sfc/ same set of fields and time steps as ACCESS-C3

fcmm/sfc 10-min data to 42hr

```
accum_prcp
dewpt_scrn
maxcol_hail_diam
maxcol_refl
n_lightning_fl
qsair_scrn
radar_refl_1km
temp_scrn
uwnd10m
vwnd10m
wndgust10m
```




