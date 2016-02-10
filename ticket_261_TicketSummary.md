## Experimental setup

The suite is based on APS2 ACCESS-G Rose suite, au-aa??

* Resolution: N512L70 


* 4DVAR resoltuion: N????/N???? 


* Observation types used,

  | **obsgroup** | **platform** |
| --- | --- |
  | | |
  | screen | METAR (?), SYNOP |
  | as | AMDAR's, AIREP's, TEMP, WIND, wind profilers |
  | atovs | NOAA18, NOAA19, MetOp-A, MetOp-B |
  | airs | Aqua |
  | iasi | MetOp-A |
  | cris | Suomi-NPP |
  | atms | Suomi-NPP |
  | mtsatcsr | MTSAT-2 |
  | amv | ???? |
  | surface | SYNOP, METAR, ???? |
  | gpsro | GRACE-A, COSMIC-1, -2, -3, -4, -5, -6, C/NOFS, GRAS-A, GRAS-B |
  | scat | ASCAT |

  

  Note 1. 

* Experimant period: 1st August 2015 untill 31st, October, 2015

* Forecast lengths: 12-hour steps up to 5 days

* Analysis frequency: 00Z and 12Z

* Fields to output: T, q, u, v, Z, MSLP

* Levels: 1000, 950, 900, 850, 800, 700, 600, 500, 400, 300, 250, 200, 150, 100, 70, 50, 30, 20, 10, 7, 5, 3, 2, 1 hPa

* Aditional statistics:
  1. ???? need to turn on SatRad NetCDF writefiles for o-b statistics
  2. ???? need to turn on o-a statistics from VAR

### Preparation of configuration

* rose-suite.conf - to changg CONF_START and CONF_STOP

* set_ops_screen_stationlist.ksh

* set_ops_stationlist.ksh

* set_ops_bias_files.ksh

* set_ops_control_files.ksh

* envfile - 

* suite.rc

### ODB

???? Need to check whether ODB_VERSION I used for au-aa094 is still working ????
