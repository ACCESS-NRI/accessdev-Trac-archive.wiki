# Comparison results for G_p1 and 00pl

(preliminary results for comment)

## See attachment for spread sheet

## text output

compareAccums.py g_p1_2014110100_2014123018.pickle 00pl_2014110100_2014121118.pickle

There are 104 common variables
There are 14 variables that are not common:  6 in g_p1 and 8 in 00pl
g_p1 :  lssnow_rate_pj_2d ,tot_precip_rate_pj_2d ,fric_vel_2d ,cvrain_rate_pj_2d ,cvsnow_rate_pj_2d ,lsrain_rate_pj_2d
00pl :  u_3d_prs ,temp_3d_prs ,v_3d_prs ,ht_3d_prs ,rh_3d_prs ,rh_1_3d_prs ,dz_dt_3d_prs ,pv_3d_prs


accum_evap_2d has DIFFERENT constant values for domain: All g_p1 : -709114670.942 00pl : -709605059.079

canopy_wtr_cont_2d has DIFFERENT constant values for domain: All g_p1 : -709114670.942 00pl : -709605059.079

topog_2d has DIFFERENT constant values for domain: All g_p1 : 378.42398 00pl : 378.24207

evap_rate_pa_2d has DIFFERENT constant values for domain: All g_p1 : -709114670.942 00pl : -709605059.079

soil_mois_cont_2d has DIFFERENT constant values for domain: All g_p1 : -709114670.942 00pl : -709605059.079

evap_rate_pb_2d has DIFFERENT constant values for domain: All g_p1 : -709114670.942 00pl : -709605059.079

lnd_mask_2d has DIFFERENT constant values for domain: All g_p1 : -0.33958549896 00pl : -0.339128789418

seaice_2d has DIFFERENT constant values for domain: All g_p1 : -364627153.058 00pl : -364136764.921

evap_1_rate_pb_2d has constant value: 0.0 for domain: Land

topog_2d has DIFFERENT constant values for domain: Land g_p1 : 1113.49909124 00pl : 1114.44069066

evap_1_rate_pa_2d has constant value: 0.0 for domain: Land

accum_evap_sea_2d has constant value: 0.0 for domain: Land

lnd_mask_2d has constant value: -1.0 for domain: Land

seaice_2d has constant value: -1073741824.0 for domain: Land

accum_evap_2d has constant value: -1073741824.0 for domain: Sea

canopy_wtr_cont_2d has constant value: -1073741824.0 for domain: Sea

topog_2d has DIFFERENT constant values for domain: Sea g_p1 : 0.447862662443 00pl : 0.460374283974

evap_rate_pa_2d has constant value: -1073741824.0 for domain: Sea

soil_mois_cont_2d has constant value: -1073741824.0 for domain: Sea

evap_rate_pb_2d has constant value: -1073741824.0 for domain: Sea

lnd_mask_2d has constant value: 0.0 for domain: Sea

snow_amt_lnd_2d has constant value: 0.0 for domain: Sea

# Attachments

- [g_p1_00pl.xls](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/access/SMOCS/g-aps1-00pl/g_p1_00pl.xls)
- [smocs_g_p1_00pl_2d.xlsx](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/access/SMOCS/g-aps1-00pl/smocs_g_p1_00pl_2d.xlsx)
