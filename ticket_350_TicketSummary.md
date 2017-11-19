I've done a one year CABLE run starting from a Jan 1 initial state from the au-aa655 CABLE AMIP run and compared to a similar one year JULES run also starting from an AMIP initial state.

My CABLE run is basically a copy of Jhan's u-ap748 with a couple of tweaks to the reconfiguration to enable it to work with the AMIP file.

Time series of various global means at https://accessdev.nci.org.au/~mrd599/cmm_cable/cmm.html (log in with your NCI account).

Maps of annual mean differences attached. NetCDF files with the monthly data are /short/p66/mrd599/am567a.pm0001.nc (JULES) and ao854a.pm0001.nc (CABLE).

In the annual mean the TOA net flux is 1.2 W/m$^2$ with JULES and -2.3 with CABLE, consistent with the cooling.

![cable_diffs.png,100%](/ticket/350/TicketSummary/cable_diffs.png,100%)


To further investigate the surface energy balance I set up JULES and CABLE versions of the single column model, suites u-ar806 and u-ar807 respectively.

Used a configuration with bare soil, zero initial soil moisture and relaxation to initial atmospheric state to allow long runs with an extreme diurnal cycle.# Attachments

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
