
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
`export MYPLOTDIR=/short/dp9/aps_test_data/util_accessdev/nwp_plot/APS2/plot/`




### Plot Global Forecast Data
1. Plot mslpPrecip 
The command is very complicated and it is as 

```
nwp_plot -plot         mslpprecip    \
         -plottype     NULL          \
	 -dbase        opendap       \
	 -class        rd            \
	 -stream       oper          \
	 -expver       00pl          \
	 -number       0             \
	 -time         00            \
	 -date         20150601      \
	 -step         12/24//6      \
	 -param        0             \
         -field        NULL          \
	 -levtype      sfc           \
	 -levelist     NULL          \
	 -model        ACCESS_G      \
	 -domain       Full_Domain   \
	 -range        NULL          \
	 -perspective  NORMAL        \
	 -plotsetting  accessg       \
	 -plottitle    0             \
	 -template     Globe         \
	 -input        $DATADIR/G/od_access-g_3002_sfc_2016022800_mslpprecip.nc        \
	 -output       NULL
```

This command plots three mslpPrecip of Global forecast in PNG format. The sample plots 

are located at `$MYPLOTDIR/G`
```
mslp-precip~sfc~ACCESS_G~20150601T000000~20150601T120000~Full_Domain.png
mslp-precip~sfc~ACCESS_G~20150601T000000~20150601T180000~Full_Domain.png
mslp-precip~sfc~ACCESS_G~20150601T000000~20150602T000000~Full_Domain.png
```




2. Plot mslpPrecip Using a conf File
As seen previously, the command of plotting is quite complicated. There is an alternative way, we can define 

most/all those variables in a conf file and feed the conf file to the `nwp_plot`. It is possible to specify 

variables again as arguments for `nwp_plot` and those defined in conf file is overwritten. Here is a conf file 

for APS2 G (This file `conf.aps2g` is located at `$MYPLOTDIR/G/`),

```
database="opendap"
CLASS="rd"
STREAM="oper"   
EXPVER="00pl"           
NUMBER=0
DATE=20150601       
TIME=00
STEP="12/24//6"
PARAM=0
FIELD="NULL"

LEVTYPE="NULL"   #same as LEVTYPE="sfc"
LEVELIST="NULL"
 
MODEL=ACCESS_G 
INPUT="NULL"
OUTPUT="NULL"
PLOTSETTING="accessg"
PLOTTITLE=0

DOMAIN="Full_Domain"
PERSPECTIVE="NORMAL"   
RANGE="NULL"
TEMPLATE="Globe"
```

Then we can plot the mslpPrecip using the following command,
`nwp_plot -conf ./conf.aps2g -plot mslpprecip -input $DATADIR/G/od_access-g_3002_sfc_2016022800_mslpprecip.nc`

Please note that in the `conf.aps2g`, it is defined 

`INPUT="NULL"`

However, we specify a new value in the argument list for `INPUT` as `$DATADIR/G/od_access-g_3002_sfc_2016022800_mslpprecip.nc`.

This command produces exactly same three PBG plots as in the previous section.




3. Plot Only Australia Region mslpPrecip Using a conf File
In the `conf.aps2g`, please modify
```
DOMAIN="Full_Domain"
RANGE="NULL"
TEMPLATE="Globe"
```
to
```
DOMAIN=Australia
RANGE="-55,0,90,180"
TEMPLATE=REGION
```
and execute the command
`nwp_plot -conf ./conf.aps2g -plot mslpprecip -input $DATADIR/G/od_access-g_3002_sfc_2016022800_mslpprecip.nc`

Since  `DOMAIN` is specified to cover only Australia, `nwp_plot` only produces the plots of mslpPrecip of Australia

Region. Three plots are at `$MYPLOTDIR/G` for reference,
```
mslp-precip~sfc~ACCESS_G~20150601T000000~20150601T120000~Australia.png
mslp-precip~sfc~ACCESS_G~20150601T000000~20150601T180000~Australia.png
mslp-precip~sfc~ACCESS_G~20150601T000000~20150602T000000~Australia.png
```




4. Plot South Hemisphere mslpPrecip from Polar Perspective Using a conf File
In the `conf.aps2g`, please modify
```
DOMAIN="Full_Domain"
RANGE="NULL"
TEMPLATE="Globe"
```
to
```
DOMAIN="South_Hemisphere"
RANGE="-90,90,0,360"
TEMPLATE=POLAR
PERSPECTIVE="POLAR"     #Note that you need to specify the PLOAR perspective
```
and execute the command
`nwp_plot -conf ./conf.aps2g -plot mslpprecip -input $DATADIR/G/od_access-g_3002_sfc_2016022800_mslpprecip.nc`

Three plots for South Hemisphere from polar view are produced from this command. They are located 

at `$MYPLOTDIR/G` for reference,
```
mslp-precip~sfc~ACCESS_G~20150601T000000~20150601T120000~South_Hemisphere.png
mslp-precip~sfc~ACCESS_G~20150601T000000~20150601T180000~South_Hemisphere.png
mslp-precip~sfc~ACCESS_G~20150601T000000~20150602T000000~South_Hemisphere.png
```



