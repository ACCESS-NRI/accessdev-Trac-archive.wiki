## Plan of Attack for Updating agrepsGP to use OPS30.0.0

Two approaches are suggested. In the interest of reaching our goal quickly both approaches are tried.

### 1. Updating EGP_ProduceModelObs_Main.sms and OpsList_Main for OPS30.0.0

* David and Jin to work on this
* The original OPS27.2 task was: ????
* New OPSUI job that runs OPS30.0.0 is jinlee/oande - it processes IASI

#### Modifying suite scripts

Only ? scripts need modifying to allow OPS30.0.0 to run within the SMS suite. This is the procedure that we will follow:

##### Following table records changes required for "OpsList_Main" to run OPS30.0.0

| Parts of script needing modification | Actual modification |
| --- | --- |
| | |
| OPS_DOMAINFROMHEADER | changed from false to blank (i.e. no value) |
| OPS_MAKE_NEW_ODB | changed from true to false |
| Fortran namelist groups, &GeneralControlNL | remove all namelist variables except "CapSupersat=F" as default values given to these variables are correct |
| Fortran namelist groups, &QcNL | remove this namelist group entirely |
| Fortran namelist groups, &ExtractControlNL | &ExtractControlNL for IASI, SEVIRIClear, GOESClear are not needed |
| Fortran namelist groups, &FieldsControlNL | retain just 'ForecastPeriods=9,12,15' |
| Fortran namelist groups, &ProcessControlNL | &ProcessControlNL for IASI, SEVIRIClear, GOESClear are not needed |
| Fortran namelist groups, &VarobsControlNL | not needed as default set of VarFields should be O.K. |
| Fortran namelist groups, &CxControlNL | ???? should some be removed ???? |




##### Following table records changes required for "OpsList_IASI" to run OPS30.0.0

| Parts of script needing modification | Actual modification |
| --- | --- |
| | |
| OPS env vars, export OPS_GPSROCOEFFS_DIR | removed |
| OPS_DOMAINFROMHEADER | changed from false to blank (i.e. no value) |
| OPS_SSMIS | changed from true to false |
| OPS_SEVIRICLR | changed from true to false |
| OPS_GOESCLR | changed from true to false |
| OPS_MAKE_NEW_ODB | changed from true to false |
| Fortran namelist groups, &GeneralControlNL | remove namelist variables except "CapSupersat=F" as default values given to these variables are correct |
| Fortran namelist groups, &QcNL | remove this namelist group entirely |
| Fortran namelist groups, &ExtractControlNL | &ExtractControlNL for all obsgroups removed except for IASI |
| Fortran namelist groups, IASI.nl -> &ExtractControlNL | 1. namelist variable, MetdbSubtype changed from "IASI" to "IASIG" 
 2. Added BufferSize=2500 and MaxBatchesSubType=40 (are these needed for extraction from obstore????) |
| Fortran namelist groups, &FieldsControlNL | retain just 'ForecastPeriods=9,12,15' |
| Fortran namelist groups, &ProcessControlNL | &ProcessControlNL for for all obsgroups removed except for IASI |
| Fortran namelist groups, &VarobsControlNL | not needed as default set of VarFields should be O.K. |
| Fortran namelist groups, &CxControlNL | not needed |




##### Following table records changes required for "EGP_ProduceModelObs_Main.sms" to run OPS30.0.0

| Parts of script needing modification | Actual modification |
| --- | --- |
| OPS_BACKERRUM | removed as this is used only in BackErrCreate - looks like a confusion |
| OPS_UMBACK_LIST | This env var should point to CX background so it now directly assigned to $PP_012_DIR/ens$ENS_MEMBER.pp_012.$yyyymmddhh_m12h  |
| Stationlist | ???? Need to use same stationlist as deterministic ????  |
| Bias regression coefficients | ???? What coefficients need to be used - for each obsgroup OPS runs N times using at each time CX background from one ensemble member; so in theory the bias coefficient should be unique to each ensemble member ???? |  |




##### Following table records changes required for "EGP_ProduceModelObs_IASI.sms" to run OPS30.0.0

| Parts of script needing modification | Actual modification |
| --- | --- |
| OPS_BACKERRUM | removed as this is used only in BackErrCreate - looks like a confusion |
| OPS_UMBACK_LIST | This env var should point to CX background so it now directly assigned to $PP_012_DIR/ens$ENS_MEMBER.pp_012.$yyyymmddhh_m12h  |
| Stationlist | ???? Need to use same stationlist as deterministic ????  |
| Bias regression coefficients | ???? What coefficients need to be used - for each obsgroup OPS runs N times using at each time CX background from one ensemble member; so in theory the bias coefficient should be unique to each ensemble member ???? |  |




##### Notes

1. "OpsList_Main" processes all obsgroups except IASI. This is different to the way OPS tasks run in an assimilation cycle where one OPS task processes one obsgroup

2. Obsgroups currently processed by the suite are SURFACE, SONDE, AIRCRAFT, ATOVS, SATWIND, SCATWIND, AIRS, GPSRO, IASI. Additional obsgroups which need to be processed in GE2 are SSMIS, MTSATCSR, CrIS, ATMS
 




### 2. Wrap OPSUI processed job scripts within an SMS suite

* Asri to work on this
