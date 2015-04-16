# Build UM8.2 Executable for APS2 ACCESS-C

1. Specify the location of the building process,
```
export WORKDIR=YOUR_SPECIFIED_PATH
```

2. Check out the APS2 ACCESS-C UKV source code
```
svn checkout https://access-svn.nci.org.au/svn/um/branches/dev/azs/vn82_wrk/ps32_ukv $WORKDIR/APS2_C
```

3. Check out the building script provided by Ilia,
```
svn https://access-svn.nci.org.au/svn/um/branches/dev/lwenming/build_aps2c/build_scripts/ $WORKDIR/.
```
