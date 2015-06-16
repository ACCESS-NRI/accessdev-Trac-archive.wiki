## Plan of Attack for Updating agrepsGP to use OPS30.0.0

Two approaches are suggested. In the interest of reaching our goal quickly both approaches are tried.

### 1. Updating EGP_ProduceModelObs_Main.sms and OpsList_Main for OPS30.0.0

* David and Jin to work on this
* The original OPS27.2 task was: ????
* New OPSUI job that runs OPS30.0.0 is jinlee/oande - it processes IASI
* This is the procedure that we will follow:
  For upgrading env vars in old OpsList with the new OpsList
     - no work need to be done
  For the following Fortran namelist groups
     - &GeneralControlNL - remove namelist variables (defaults?)
     - &QcNL - remove this namelist group
     - &ExtractControlNL for {obsgroup}.nl - remove all except &ExtractControlNL for IASI.nl
     - &FieldsControlNL - retain just 'ForecastPeriods=9,12,15'
     - &ProcessControlNL for {obsgroup}.nl - remove all except &ProcessControlNL for IASI.nl
     - 
  Q. "OpsList_Main" processes all obsgroups except IASI. So how do Fortran namelist groups work for each obsgroup?
 
### 2. Wrap OPSUI processed job scripts within an SMS suite

* Asri to work on this
