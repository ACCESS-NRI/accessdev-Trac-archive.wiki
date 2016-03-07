## GPSRO Bufr files and OPS processing of GPSRO

## ToDo

1. There's confusion as to the version of GPSRO MetDB elements file used. Following lists what's currently used,
   a. The APS2 Rose collaborative suite uses MetDB elements file version, bom/common/aps2.![00] which is based on UKMO v101
      i. Files modified are for Sonde_DROPSOND.elements, Sonde_PILOT.elements, Sonde_TEMP.elements and Sonde_WINPRO.elements
      ii. The elements above were changed because our Bufr files contain 300 levels 
   b. The pre-operational BNOC SCS suite (saneg) uses locally modified elements files, /g/sc/ophome/ashare/APS2/OPS/control/Elements/gl/v101
      i. same changes as bom/common/aps2.![00]
      ii. in addition, Surface_BOGUS.elements is changed (Q. Why????)
   c. UKMO updated to v106 to correct GPSRO elements for TPD (tangent point drift)
      1. this was done wit PS35 (OPS31.0.1)

   d. **ToDo**. It will be good to test what ODB we get
