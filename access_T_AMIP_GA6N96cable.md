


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

These scripts/datasets and directories are listed below and discussed in later sections
```
c0um_copy_field.py           control_ga6n96cDUMPtonc  run_tamipGA6cable_recon  test.astart_orig     umuisubmit_rcf_std
cable_start.ksh              convEXTRAP_ga6.tcl       run_tamipGA6cable_run    testa0_land_only.nc  umuisubmit_run_std
change_calendar365.py        convert_ga6n96cDUMPtonc  standard_recon           ts_new00.nc
cmulti_control_ga6           endgame_nx192ny144.grid  standard_run             um_fileheaders.py
cmulti_um_copy_field_ga6.py  gchange_dump_date.py     surfFRACvaked.nc         umfile.py
```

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

The ksh script *control_ga6n96cDUMPtonc* uses the convsh script *convert_ga6n96cDUMPtonc* to convert the required land surface fields found in ACCESS 1.3(CABLE) AMIP monthly dump files to netcdf. You will need to edit  *control_ga6n96cDUMPtonc* to point to your work dir (sdir) and where you want the netcdf files created (odir), which in my case is /short/dp9/glr548/CABLEtest/cableDUMPtoNC. The AMIP run has its output in /short/eg3/hqz548/vafva/M (ddir) and monthly dump files for 23 years. You can of course use a different AMIP run to get similar dump files. A list of the 37 CABLE land surface fields required is in *convert_ga6n96cDUMPtonc* and is:
```
#  /projects/access/umdir/vn8.5/ctldata/STASHmaster/STASHmaster_A
#    |Model |Sectn | Item |Name                                |fnum  |name
#   1|    1 |    0 |    9 |SOIL MOISTURE CONTENT IN A LAYER    |   3  | sm
#   1|    1 |    0 |   20 |DEEP SOIL TEMP AFTER TIMESTEP       |  11  | soiltemp
#   1|    1 |    0 |   23 |SNOW AMOUNT OVER LAND AFT TSTP KG/M2|  13  | snowdepth
#   1|    1 |    0 |  215 |FROZEN SOIL MOISTURE FRAC AFTER TS  |  76  | field1386
#   1|    1 |    0 |  301 |SOIL LAYER 1 TEMPERATURE ON TILES   | 115  | temp
#   1|    1 |    0 |  302 |SOIL LAYER 2 TEMPERATURE ON TILES   | 116  | temp_1
#   1|    1 |    0 |  303 |SOIL LAYER 3 TEMPERATURE ON TILES   | 117  | temp_2
#   1|    1 |    0 |  304 |SOIL LAYER 4 TEMPERATURE ON TILES   | 118  | temp_3
#   1|    1 |    0 |  305 |SOIL LAYER 5 TEMPERATURE ON TILES   | 119  | temp_4
#   1|    1 |    0 |  306 |SOIL LAYER 6 TEMPERATURE ON TILES   | 120  | temp_5
#   1|    1 |    0 |  307 |SOIL MOISTURE LAYER 1 (ON TILES)    | 121  | temp_6
#   1|    1 |    0 |  308 |SOIL MOISTURE LAYER 2 (ON TILES)    | 122  | temp_7
#   1|    1 |    0 |  309 |SOIL MOISTURE LAYER 3 (ON TILES)    | 123  | temp_8
#   1|    1 |    0 |  310 |SOIL MOISTURE LAYER 4 (ON TILES)    | 124  | temp_9
#   1|    1 |    0 |  311 |SOIL MOISTURE LAYER 5 (ON TILES)    | 125  | temp_10
#   1|    1 |    0 |  312 |SOIL MOISTURE LAYER 6 (ON TILES)    | 126  | temp_11
#   1|    1 |    0 |  313 |FROZEN SOIL MOIST FRAC LYR 1 (TILES)| 127  | temp_12
#   1|    1 |    0 |  314 |FROZEN SOIL MOIST FRAC LYR 2 (TILES)| 128  | temp_13
#   1|    1 |    0 |  315 |FROZEN SOIL MOIST FRAC LYR 3 (TILES)| 129  | temp_14
#   1|    1 |    0 |  316 |FROZEN SOIL MOIST FRAC LYR 4 (TILES)| 130  | temp_15
#   1|    1 |    0 |  317 |FROZEN SOIL MOIST FRAC LYR 5 (TILES)| 131  | temp_16
#   1|    1 |    0 |  318 |FROZEN SOIL MOIST FRAC LYR 6 (TILES)| 132  | temp_17
#   1|    1 |    0 |  323 |SNOW TEMPERATURE LAYER 1 (ON TILES) | 133  | temp_18
#   1|    1 |    0 |  324 |SNOW TEMPERATURE LAYER 2 (ON TILES) | 134  | temp_19
#   1|    1 |    0 |  325 |SNOW TEMPERATURE LAYER 3 (ON TILES) | 135  | temp_20
#   1|    1 |    0 |  326 |SNOW DENSITY LAYER 1 (ON TILES)     | 136n | temp_21
#   1|    1 |    0 |  327 |SNOW DENSITY LAYER 2 (ON TILES)     | 137n | temp_22
#   1|    1 |    0 |  328 |SNOW DENSITY LAYER 3 (ON TILES)     | 138n | temp_23
#   1|    1 |    0 |  329 |SNOW MEAN DENSITY (ON TILES)        | 139  | temp_24
#   1|    1 |    0 |  330 |SNOW AGE (ON TILES)                 | 140  | temp_25
#   1|    1 |    0 |  331 |FLAG FOR 3 LEVEL SNOW SCHEME (TILED)| 141n | temp_26
#   1|    1 |    0 |  332 |SNOW DEPTH LAYER 1 (ON TILES)       | 142  | temp_27
#   1|    1 |    0 |  333 |SNOW DEPTH LAYER 2 (ON TILES)       | 143  | temp_28
#   1|    1 |    0 |  334 |SNOW DEPTH LAYER 3 (ON TILES)       | 144  | temp_29
#   1|    1 |    0 |  335 |SNOW MASS LAYER 1 (ON TILES)        | 145n | temp_30
#   1|    1 |    0 |  336 |SNOW MASS LAYER 2 (ON TILES)        | 146  | temp_31
#   1|    1 |    0 |  337 |SNOW MASS LAYER 3 (ON TILES)        | 147n | temp_32
#Note:the fnum column holds the fields location if you xconv a A13 dump file, while
#     the name column holds the ame the conversion gives to this field
```
The script produces, in the odir, monthly netcdf files vafvaa.da*.nc, monthly means of these in A*.nc, and then a climatology of the monthly means **ts_A.nc**.
==== 2: Create a GA6 lsm climatology from the ACCESS 1.3(CABLE) N96L38 AMIP lsm climatology ts_A.nc formed in Step 1====
```
cd /short/dp9/glr548/CABLEtest
ln -s /short/dp9/glr548/CABLEtest/cableDUMPtoNC/ts_A.nc tsinp.nc
cdo showname tsinp.nc
  ==sm soiltemp snowdepth field1386 temp temp_1 temp_2 temp_3 temp_4 temp_5
    temp_6 temp_7 temp_8 temp_9 temp_10 temp_11 temp_12 temp_13 temp_14 temp_15
    temp_16 temp_17 temp_18 temp_19 temp_20 temp_21 temp_22 temp_23 temp_24
    temp_25 temp_26 temp_27 temp_28 temp_29 temp_30 temp_31 temp_32
#process non-tiled fields:
#  ncks get a single field;
#  extrap over missing=creates flddum1x.nc; map to ga6 grid
#  interpolate non-tiled lsm fields to the land only mask
#  \rm flddum* laydum*
    for fld in sm soiltemp snowdepth field1386; do
      ncks -v ${fld} tsinp.nc flddum1.nc
      ./convEXTRAP_ga6.tcl flddum1.nc
      cdo remapnn,endgame_nx192ny144.grid flddum1x.nc flddum1xA.nc
      cdo -remapnn,endgame_nx192ny144.grid \
        -div                flddum1xA.nc \
        testa0_land_only.nc NTnewfld_${fld}.nc
      \rm flddum*
    done
   #extra special for snow (has all missing values set to 0.)
    cdo setmisstoc,0. NTnewfld_snowdepth.nc newfld_snowdepth.nc
    \rm NTnewfld_snowdepth.nc
   #and rename others just for fun
    mv NTnewfld_sm.nc        newfld_sm.nc
    mv NTnewfld_soiltemp.nc  newfld_soiltemp.nc
    mv NTnewfld_field1386.nc newfld_field1386.nc
  #process tiled flds but NOT 331=temp_26=FLAG FOR 3 LEVEL SNOW SCHEME (TILED)
   #for each fld:
   #  ncks get a single field;                 cdo set 0. to missing;
   #  extrap over missing=creates flddum1x.nc; map to ga6 grid
   #  interpolate to the surfFRAC tiled areas; \rm flddum* laydum*
    for fld in temp temp_1 temp_2 temp_3 temp_4 temp_5 temp_6 temp_7 \
     temp_8 temp_9 temp_10 temp_11 temp_12 temp_13 temp_14 temp_15 temp_16 \
     temp_17 temp_18 temp_19 temp_20 temp_21 temp_22 temp_23 temp_24 temp_25 \
             temp_27 temp_28 temp_29 temp_30 temp_31 temp_32; do
      ncks -v ${fld} tsinp.nc flddum0.nc
      cdo setctomiss,0.    flddum0.nc flddum1.nc
      ./convEXTRAP_ga6.tcl flddum1.nc
      cdo remapnn,endgame_nx192ny144.grid flddum1x.nc flddum1xA.nc
      cp surfFRACvaked.nc              laydum1.nc
      ncrename -v field1391,${fld}     laydum1.nc
      cdo copy laydum1.nc laydum1.nc laydum1.nc laydum1.nc laydum1.nc \
               laydum1.nc laydum1.nc laydum1.nc laydum1.nc laydum1.nc \
               laydum1.nc laydum1.nc \
               laydum.nc
      cdo ifthenelse laydum.nc flddum1xA.nc laydum.nc    newfld_${fld}.nc
      \rm flddum* laydum*
    done
   #then do for tiled field 331=temp_26
   #do above but:
   #  we do not setctomiss,0.
   #  convert temp_26 to integer values
   #  set missing values to -32768
    for fld in temp_26; do
      ncks -v ${fld} tsinp.nc flddum1.nc
      ./convEXTRAP_ga6.tcl flddum1.nc
      cdo remapnn,endgame_nx192ny144.grid flddum1x.nc flddum1xA.nc
      cp surfFRACvaked.nc              laydum1.nc
      ncrename -v field1391,${fld}     laydum1.nc
      cdo copy laydum1.nc laydum1.nc laydum1.nc laydum1.nc laydum1.nc \
               laydum1.nc laydum1.nc laydum1.nc laydum1.nc laydum1.nc \
               laydum1.nc laydum1.nc \
               laydum.nc
      cdo ifthenelse laydum.nc flddum1xA.nc laydum.nc    newfld_${fld}.nc
      \rm flddum* laydum*
    done
    #now convert temp_26 to integer values
     cp newfld_temp_26.nc orig_newfld_temp_26.nc
     mv newfld_temp_26.nc sel_331a.nc
     cdo setrtoc,-0.5,0.5,0. sel_331a.nc  sel_331a0.nc
     cdo setrtoc,0.5,1.5,1.  sel_331a0.nc sel_331a1.nc  
     cdo setrtoc,1.5,2.5,2.  sel_331a1.nc sel_331a2.nc  
     cdo setrtoc,2.5,3.5,3.  sel_331a2.nc sel_331a3.nc
    #and set missing values to -32768
     ncatted -a missing_value,,o,f,-32768. sel_331a3.nc
     ncatted -a    _FillValue,,o,f,-32768. sel_331a3.nc #=change miss data vals
  #set all other fields missing values to -1.0737e+9
   for file in $(ls newfld_*);do
     echo ${file}
     ncatted -a missing_value,,o,f,-1.0737e+9 ${file}
     ncatted -a    _FillValue,,o,f,-1.0737e+9 ${file}
   done
  #merge all fields to one netcdf file
   cdo merge newfld* sel_331a3.nc ts_new00.nc
  #check seasonnality and values for new ga6n96cable lsm climatology
   ncview  ts_new00.nc&

```
#### 3: Run an auto reconfiguration script to create ACCESS GA6 N96L85(CABLE) T-AMIP ic dumps using this climatology
#### 4: Run an auto runjob script to create ACCESS GA6 N96L85(CABLE) T-AMIP 5day hindcasts using these dump files





----
[Back to ACCESS Model Experiment Library](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessModelExperimentLibrary#)

[Back to Main ACCESS page ](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/Home#) 

----
[19] Review and updates by greg Roff


For further support on this suite, please contact g.roff@bom.gov.au
# Attachments

- [tamip_ga6n96cable_bld.png](https://accessdev.nci.org.au/trac/attachment/access/T-AMIP_GA6N96cable/tamip_ga6n96cable_bld.png)
- [tamip_ga6n96cable_t1p5m.png](https://accessdev.nci.org.au/trac/attachment/access/T-AMIP_GA6N96cable/tamip_ga6n96cable_t1p5m.png)
