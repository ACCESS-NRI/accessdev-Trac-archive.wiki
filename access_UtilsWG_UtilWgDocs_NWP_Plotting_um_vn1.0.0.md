
= NWP Plotting User Manual

**Wenming LU**

 **`lwenming@bom.gov.au`**

 **Created 05 April 2017 based on NWP_PLOT vn1.0.0**

[[PageOutline(2-8,Contents,inline,unnumbered)]]

== Introduction

NWP_PLOT 1.0.0 is a python/matplotlib/iris app in which nwp_plot.py plots UM data in pp, grib2 and netCDF format. NWP_PLOT produces ten standard plots: mslp_Precip, mslp_Thik, screen_Dewpoint, Screen_Temperature, Screen_Relative_Humidity, 10m_Wind, 200/500/700/850hPa Temperature, Relative_Humidity and HtWind, and 200/500/700/850/900hPa wind.  

NWP_PLOT any_plot.py plots any field in a pp, grib2 or netCDF file and also is able to plot the difference of a field between two files for the same region (The two forecasts share the same spatial resolution).

== NWP_PLOT Module

This application NWP_PLOT 1.0.0 is provided as a module at `raijin:/projects/access/modules`. To load the module,

```
module use /projects/access/modules
module load nwp_plot/1.0.0
```

== NWP_PLOT arguments in details
After load the module, run
```
wml548@raijin4 ~]$nwpplot.py --help
usage: nwpplot.py [-h] --plot PLOT --model MODEL [--range RANGE]
                  [--perspective PERSPECTIVE] [--template TEMPLATE]
                  [--plotsetting PLOTSETTING] [--inputsfc INPUTS]
                  [--inputpres INPUTP] [--inputrain INPUTR] [--output OUTPUT]
                  [--date YYYYMMDD] [--time HH] [--step STEP]
                  [--levtype LEVTYPE] [--levelist LEVELIST]
                  [--raingap RAINGAP] [-v VERBOSE]

Plot NWP Charts

optional arguments:
  -h, --help            show this help message and exit
  --plot PLOT           plot type
  --model MODEL         NWP Model Name
  --range RANGE         Plotting Range
  --perspective PERSPECTIVE
                        Plot Perspective
  --template TEMPLATE   Common Plot Settings
  --plotsetting PLOTSETTING
                        User Plot Settings
  --inputsfc INPUTS     NWP Surface Data File
  --inputpres INPUTP    NWP Pressure Level Data File
  --inputrain INPUTR    NWP Rainfall Data file
  --output OUTPUT       Plotted Chart Name
  --date YYYYMMDD       FCST Base Date
  --time HH             FCST Run Time
  --step STEP           Dataset Step
  --levtype LEVTYPE     Dataset Level Type
  --levelist LEVELIST   Pressure Level
  --raingap RAINGAP     Precipitaion Interval
  -v VERBOSE, --verbose VERBOSE
                        Print Out Data & Chart Details
```

The following table explains all switches in details,
| **SWITCH**          |** DESCRIPTION**              | **DETAILED EXPLANATION** |
| --- | --- | --- |
| -h, --help            | show help message and exit     |  |
| --plot                | plot type                      |  |
| --model               | NWP Model Name                 |  |
| --range               | Plotting Range                 |  |
| --perspective         | Plot Perspective               |  |
| --template            | Common Plot Settings           |  |
| --plotsetting         | User Plot Settings             |  |
| --inputsfc            | NWP Surface Data File          |  |
| --inputpres           | NWP Pressure Level Data File   |  |
| --inputrain           | NWP Rainfall Data file         |  |
| --output              | Plotted Chart Name             |  |
| --date                | FCST Base Date                 |  |
| --time                | FCST Run Time                  |  |
| --step                | Dataset Step                   |  |
| --levtype             | Dataset Level Type             |  |
| --levelist            | Pressure Level                 |  |
| --raingap             | Precipitation Interval         |  |
| -v VERBOSE, --verbose | Print Out Data & Chart Details |  |

