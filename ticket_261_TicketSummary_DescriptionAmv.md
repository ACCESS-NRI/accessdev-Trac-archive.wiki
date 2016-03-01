## AMV Bufr files and OPS processing of AMV's

### AMV Bufr files

For each assimilation cycle there are 4 separate Bufr files which contain AMV's: e.g. for the assimilation basetime of 20150901 00Z,

   amv160.2015083121.bufr 

   amv254.2015083121.bufr 

   amv254msg.2015083121.bufr 

   amv34.2015083121.bufr 


The numbers refer to originating centres. Here's a description of what Bufr files contain:

| **Bufr file** | **originating centre** | **satellite platforms** | **notes** |
| --- | --- | --- | --- |
| | | | |
| amv160 | NESDIS | GOES-E, GOES-W, Aqua/MODIS, locally generated AMV's from MTSAT-2 | The originating centre for the loally generated AMV's from MTSAT-1R, MTSAT-2 and Himawari-8 is ???. 

 Note also that the expected error values are converted to QI values to allow OPS to process them as if they are JMA-supplied winds. 

 Q. Is Himawari-8 given the satellite ID of 173 in the Bufr file? |
| amv254 | EUMETSAT Operation Centre | METEOSAT First Generation: METEOSAT-7 | |
| amv254msg | EUMETSAT Operation Centre | METEOSAT Second Generation: METEOSAT-8, -9, -10 | |
| amv34 | JMA | MTSAT-2 (and Himawari-8????) | |

Note 1. AMV's from Himawari-8 were not assimilated for the trial period (Q. even JMA-generated AMS's?)

### How Ops_ExtractAndProcess processes AMV's

In the OPS code in the trunk, the locally derived  AMV's which have originating centre of ??? are assigned the same M.O.T. as JMA-supplied AMV's. This sleight of hand is done in Ops_Satwind_SetObsType.f90,

```
 CASE (OrigCtr_JMA, OrigCtr_BOM)
   Obs % ObsType(iob) = ObsTYPEJmawinds
```

In the BNOC observation coverage plot,

http://webnm.bom.gov.au/cgi-bin/nm/access/obs_coverage.pl

For global the blue is GOES. There are some blue dots near Australian region which is our locally derived AMV's. These are surrounded by red dots which are JMA-produced AMV's

### ToDo

1. The processing of locally generated AMV's should be done properly.
   a. Currently locally derived AMV's are assigned the same M.O.T. as JMA-supplied AMV's (see under **How Ops_ExtractAndProcess processes AMV's**) (This may not be the case - it's possible locally derived AMV's are given M.O.T. of GOESBUFRIR (01) (22501)???? See ngamai03:/g/sc/ophome/ashare/APS2/OPS/control/StationLists/ATMOS/gl/v406/Satwind_stlist.nl, under 'LOCAL WINDS').
   b. UKMO agreed that Bureau can use M.O.T. of 235?? to assign to locally generated AMV's. We should use this and modify OPS code so that Ops_ExtractAndProcess processes the locally generated AMV's differently to JMA-supplied AMV's.
   c. The code change then should be put in the MOSRS OPS trunk.
