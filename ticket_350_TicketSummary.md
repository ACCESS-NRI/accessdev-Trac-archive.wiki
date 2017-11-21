I've done a one year CABLE run starting from a Jan 1 initial state from the au-aa655 CABLE AMIP run and compared to a similar one year JULES run also starting from an AMIP initial state.

My CABLE run is basically a copy of Jhan's u-ap748 with a couple of tweaks to the reconfiguration to enable it to work with the AMIP file.

Time series of various global means at https://accessdev.nci.org.au/~mrd599/cmm_cable/cmm.html (log in with your NCI account).

Maps of annual mean differences attached. NetCDF files with the monthly data are /short/p66/mrd599/am567a.pm0001.nc (JULES) and ao854a.pm0001.nc (CABLE).

In the annual mean the TOA net flux is 1.2 W/m^2^ with JULES and -2.3 with CABLE, consistent with the cooling.

![cable_diffs.png,100%](/ticket/350/TicketSummary/cable_diffs.png,100%)

Net heat flux in bare soil regions is about 5 W/m^2^ in CABLE, even though the depth averaged soil temperature doesn't change much over the year.

![net.png,100%](/ticket/350/TicketSummary/net.png,100%)


To further investigate the surface energy balance I set up JULES and CABLE versions of the single column model, suites u-ar806 and u-ar807 respectively.

Used a configuration with bare soil, zero initial soil moisture and relaxation to initial atmospheric state to allow long runs with an extreme diurnal cycle.

In routine stempv, added a calculation of the integrated soil heat content and the initial and corrected ground heat flux.
```
   ! Integrated heat content
   tmp = 0.
   DO k = 1, ms
      tmp(:) = tmp(:) + ssnow%tgg(:,k)*ssnow%gammzz(:,k)
   END DO
   write(6,*) "COLUMN HEAT", tmp
   write(6,*) "DT", ssnow%tgg(:,1) - tgg_save(:)
   write(6,*) "GA", canopy%ga, canopy%dgdtg, canopy%ga + canopy%dgdtg*(ssnow%tgg(:,1) - tgg_save(:))
```

This can be compared with the net surface heat flux calculated from the SCM diagnostics `surfsw + surf_lw - sens_ht - lat_ht`.

The old access 1.3 version of the SCM doesn't have quite the same options for atmospheric relaxation but it's possible to set up a case that has a similarly large diurnal cycle and soil warming. The original 7.3 case used a 30 minute time step and 3 hourly radiation. Changed to 20 minutes and hourly radiation to better match other cases 

Averaged over the last 40 days of the runs
| | JULES 10.6 | CABLE 10.6 | CABLE 7.3 | CABLE 7.3 hourly |
| --- | --- | --- | --- | --- |
| SCM net | 4.41 | 10.87 | 6.77 |  6.81 |
| Soil change | 4.36 | 5.18 | 6.51 | 6.55 |
| GA | | 5.87 |  5.69 |  6.11 |
| GA corrected | | 5.22 | 6.51 | 6.56 |

In access 1.3 there was a good agreement between the SCM net flux and the soil temperature change with the higher frequency radiation making almost no difference. In 10.6 CABLE seems to be losing about 5 W/m^2^. 

The UM has a net radiation on tiles diagnostic that was not saved by the SCM for some reason so I added it. In both JULES and CABLE this uses the updated surface temperature to calculate the upward LW, so should better match the soil temperature change. CABLE 7.3 results from here on are using hourly radiation.

| | JULES  | CABLE 10.6| CABLE 7.3 |
| --- | --- | --- | --- |
| Grid box net radiation | 95.14 | 73.19 | 33.60 |
| Tile net radiation | 95.12 | 67.45 | 33.26 |
| Tile net flux | 4.40 | 5.13 | 6.47 |
| Soil change | 4.36 | 5.18 | 6.55 |

Therefore it seems that using the radnet_tile diagnostic the energy balance is equally good in JULES and CABLE. However this isn't the flux that the atmosphere uses. Neither JULES nor CABLE alter the grid box mean LW which is what affects the atmosphere.

Comparing the fluxes is simpler if the radiation is called every time step. This has only a small effect on results and doesn't change the CABLE 10.6 imbalance.

| | JULES  | CABLE 10.6| CABLE 7.3 |
| --- | --- | --- | --- |
| Grid box net radiation | 95.44 | 73.24 | 33.78 |
| Tile net radiation | 95.13 | 67.47 | 33.43 |
| Grid box net flux | 4.69 | 10.91 | 6.84 |
| Tile net flux | 4.39 | 5.14 | 6.49 |
| Soil change | 4.39 | 5.23 | 6.58 |

Following plots are the mean diurnal cycle over the last 40 days of the runs# Attachments

- [afterburner_timeseries.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/afterburner_timeseries.png)
- [apm_m01s00i024_global.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/apm_m01s00i024_global.png)
- [cable_diffs.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/cable_diffs.png)
- [cable_netrad.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/cable_netrad.png)
- [cable_netrad_fix.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/cable_netrad_fix.png)
- [hfls_haverd2013_gammafix.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/hfls_haverd2013_gammafix.png)
- [net.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/net.png)
- [netrad_cycle.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/netrad_cycle.png)
- [netrad_diff.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/netrad_diff.png)
- [netrad_diff_corrected.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/netrad_diff_corrected.png)
- [scm_hfls_cycle.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_hfls_cycle.png)
- [scm_hfls_mean.2.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_hfls_mean.2.png)
- [scm_hfls_mean.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_hfls_mean.png)
- [scm_hfss_cycle.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_hfss_cycle.png)
- [scm_net_cycle.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_net_cycle.png)
- [scm_rls_cycle.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_rls_cycle.png)
- [scm_rss_cycle.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_rss_cycle.png)
- [scm_soilm_cable.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_soilm_cable.png)
- [scm_soilm_haverd.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_soilm_haverd.png)
- [scm_soilm_jules.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_soilm_jules.png)
- [scm_ts.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_ts.png)
- [scm_ts_cycle.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_ts_cycle.png)
- [scm_ts_mean.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_ts_mean.png)
- [scm_wetfac_cable.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_wetfac_cable.png)
- [scm_wetfac_jules.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/scm_wetfac_jules.png)
- [temp_cycle.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/temp_cycle.png)
- [wetfac_haverd2013_gammafix.png](https://accessdev.nci.org.au/trac/attachment/ticket/350/TicketSummary/wetfac_haverd2013_gammafix.png)
