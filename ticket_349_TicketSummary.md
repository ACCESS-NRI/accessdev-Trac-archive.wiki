# Build and Install SSMIS UPP Averaging Module from NWP SAF

## Source

Fiona downloaded source tarball from,

[https://www.nwpsaf.eu/site/software/ssmis-pp](https://www.nwpsaf.eu/site/software/ssmis-pp)

A copy of the tarball is,

raijin4:/home/548/jtl548/da/sat_da/processing_package/ssmis_pp/ssmis_upp.tgz

The source was imported to the following SVN repos location,

[https://access-svn.nci.org.au/svn/nwp/da/sat_da/processing_package/SSMIS_PP](https://access-svn.nci.org.au/svn/nwp/da/sat_da/processing_package/SSMIS_PP)

## Initial build

### Development branch

Initially I will build the package under my personal directory. Once it is successfully tested I will install it under a more general location.

I branched from the trunk and my development branch is,

[https://access-svn.nci.org.au/svn/nwp/branches/dev/jtl548/da/sat_da/processing_package/ssmis_pp/SSMIS_PP](https://access-svn.nci.org.au/svn/nwp/branches/dev/jtl548/da/sat_da/processing_package/ssmis_pp/SSMIS_PP)

I then checked out a working copy,

raijin4:/home/548/jtl548/da/sat_da/processing_package/ssmis_pp/SSMIS_PP

### Building Met Office Bufr library

Following module environment is used,

```
Currently Loaded Modulefiles:
  1) intel-cc/15.0.1.133   2) intel-fc/15.0.1.133   3) subversion/1.9.0
```

Note 1. I ignored warning message about `-w90`, `-w95` and `-cm`

`libbufr.a` is built

### Building SSMIS UPP Averaging module



