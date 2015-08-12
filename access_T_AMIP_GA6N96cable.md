


[[PageOutline]]

## ACCESS GA6 N96L85(CABLE) Transpose-AMIP II procedure

The CABLE version of GA6 N96L85 T-AMIP employs the same setup procedures and many input data files (ancillaries, ERA-Interim,...) as the JULES version so please see [GA6 N96L85(JULES) Transpose-AMIP II procedure](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/T-AMIP_GA6#) for details.

Here we will show the extra steps required to setup the CABLE version of ACCESS GA6 N96L85 T-AMIP given that we already have the files needed for the JULES version. If you just want to run the T-AMIP experiment, then you just need to do the last step (3).

#### 0: Get the necessary scripts and datasets on raijin
```
ssh -X glr548@raijin.nci.org.au
mkdir /short/dp9/glr548/CABLEtest
cd /short/dp9/glr548/CABLEtest
scp -r /projects/access/AMEL/TransposeAMIPII/ga6cable/ic/scripts/* .
```

Here we login, move to a work directory, get required scripts and datasets to completely setup ACCESS GA6 N96L85(CABLE) T-AMIP (note we use dp9/glr548/CABLEtest as the example project/user/dir)

These scripts

*next
 *next1
  *next2 
```
cd /short/dp9/glr548/CABLEtest
```

#### 1: Create a climatology of cable lsm fields from ACCESS 1.3 N96L38 AMIP dump files
```
cd /short/dp9/glr548/CABLEtest
emacs control_ga6n96cDUMPtonc&
  #change directories to your directories, in my case these are
   sdir='/short/dp9/glr548/CABLEtest'
   ddir='/short/eg3/hqz548/vafva/M'
   odir='/short/dp9/glr548/CABLEtest/cableDUMPtoNC'
./control_ga6n96cDUMPtonc
```

Uses scripts: *control_ga6n96cDUMPtonc*, *convert_ga6n96cDUMPtonc* and AMIP dump files */short/eg3/hqz548/vafva/M/vafvaa.da*10*

The ksh script *control_ga6n96cDUMPtonc* uses the convsh script *convert_ga6n96cDUMPtonc* to convert the required land surface fields found in ACCESS 1.3(CABLE) AMIP monthly dump files to netcdf. You will need to edit  *control_ga6n96cDUMPtonc* to point to your work dir (sdir) and where you want the netcdf files created (odir), which in my case is /short/dp9/glr548/CABLEtest/cableDUMPtoNC. The AMIP run has its output in /short/eg3/hqz548/vafva/M (ddir). 


#### 2: Run an auto reconfiguration script to create ACCESS GA6 N96L85(CABLE) T-AMIP ic dumps using this climatology
#### 3: Run an auto runjob script to create ACCESS GA6 N96L85(CABLE) T-AMIP 5day hindcasts using these dump files





----
[Back to ACCESS Model Experiment Library](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessModelExperimentLibrary#)

[Back to Main ACCESS page ](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/Home#) 

----
[19] Review and updates by greg Roff


For further support on this suite, please contact g.roff@bom.gov.au
# Attachments

- [tamip_ga6n96cable_bld.png](https://accessdev.nci.org.au/trac/attachment/access/T-AMIP_GA6N96cable/tamip_ga6n96cable_bld.png)
- [tamip_ga6n96cable_t1p5m.png](https://accessdev.nci.org.au/trac/attachment/access/T-AMIP_GA6N96cable/tamip_ga6n96cable_t1p5m.png)
