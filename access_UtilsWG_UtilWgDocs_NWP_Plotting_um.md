
# NWP Plotting User Manual

**Wenming LU**

 **`lwenming@bom.gov.au`**

 **Created 23 May 2016 based on NWP_PLOT vn0.0.9**

 **Update Record**





## Introduction
NWP_PLOT is a python/matplotlib app that plots UM data in netCDF format. NWP_PLOT produces ten standard plots,

mslp_Precip, mslp_Thik, screen_Dewpoint, Screen_Temperature, Screen_Relative_Humidity, 10m_Wind, 

and 200/500/700/850hPa Temperature, Relative_Humidity and HtWind, and 200/500/700/850/900hPa wind.

NWP_PLOT also plots the any field in a netCDF file and also is able to plot the difference of a field  

between two netCDF files at the same region.





This application was initiated by Gary Dietachmayer, Lawrie Rikus, Peter Steinle. Ilia Bermous was the 

developer to deliver the first working application and then Wenming Lu took over the development. Ivor Blockley

and Michael Naughton have also contributed to the application. Wenming Lu is the current owner of this application.






## NWP_PLOT Module

This application NWP_PLOT is provided as a module at `raijin:/projects/access/modules`. To load the module,

`module load nwp_plot/0.0.9`





## NWP_PLOT Using Existing Data
The APS2 sample data is TEMPORATILY located at `raijin:/short/dp9/aps_test_data/util_accessdev/nwp_plot/APS2/fcst/`.

In this folder, there are sample data for Global, Reginal and City forecast data.

Before trying any plots, 

`export DATADIR=/short/dp9/aps_test_data/util_accessdev/nwp_plot/APS2/fcst/`


### Plot Global Forecast Data




