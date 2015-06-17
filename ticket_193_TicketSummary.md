## Plan of Attack for Updating agrepsGP to use OPS30.0.0

Two approaches are suggested. In the interest of reaching our goal quickly both approaches are tried.

### 1. Updating EGP_ProduceModelObs_Main.sms and OpsList_Main for OPS30.0.0

* David and Jin to work on this
* The original OPS27.2 task was: ????
* New OPSUI job that runs OPS30.0.0 is jinlee/oande - it processes IASI

#### Modifying suite scripts

Only 2 scripts need modifying to allow OPS30.0.0 to run within the SMS suite. This is the procedure that we will follow:

Following table records changes required for "OpsList_Main" to run OPS30.0.0

| Modifications | |
| --- | --- |
| | |
| OPS env vars | No need to change |
| Fortran namelist groups, &GeneralControlNL | remove namelist variables as default values given to these variables are correct |
| Fortran namelist groups, &QcNL | remove this namelist group entirely |
| Fortran namelist groups, &ExtractControlNL | &ExtractControlNL for IASI, SEVIRIClear, GOESClear are not needed |
| Fortran namelist groups, &FieldsControlNL | retain just 'ForecastPeriods=9,12,15' |
| Fortran namelist groups, &ProcessControlNL | &ProcessControlNL for IASI, SEVIRIClear, GOESClear are not needed |
| Fortran namelist groups, &VarobsControlNL | not needed |

  For the following Fortran namelist groups
     - &GeneralControlNL - remove namelist variables (defaults?)
     - &QcNL - remove this namelist group entirely
     - &ExtractControlNL for {obsgroup}.nl - &ExtractControlNL for IASI, SEVIRIClear, GOESClear are not needed
     - &FieldsControlNL - retain just 'ForecastPeriods=9,12,15'
     - &ProcessControlNL for {obsgroup}.nl - &ProcessControlNL for IASI, SEVIRIClear, GOESClear are not needed
     - &VarobsControlNL - not needed

  Q. "OpsList_Main" processes all obsgroups except IASI. So how do Fortran namelist groups work for each obsgroup?
 
### 2. Wrap OPSUI processed job scripts within an SMS suite

* Asri to work on this
