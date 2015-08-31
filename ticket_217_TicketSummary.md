## Recommended workflow for updating the trunk of ODB repos

### Introduction

Because ODB and ODB API are not stored in two separate repositories and instead are stored in one Subversion repository (the ODB repository) the directory tree of this repository is different to other repositories. ODB sources are stored under,

[https://access-svn.nci.org.au/trac/odb/browser/trunk/odb](https://access-svn.nci.org.au/trac/odb/browser/trunk/odb)

ODB API sources are stored under,

[https://access-svn.nci.org.au/trac/odb/browser/trunk/odb_api](https://access-svn.nci.org.au/trac/odb/browser/trunk/odb_api)

As is the usual practice the trunk of the ODB repository contains unmodified ECMWF and UKMO ODB and ODB API sources.

### ODB sources from ECMWF

Unmodified ODB sources from ECMWF are stored in the trunk with unique version numbers. For example, the ODB source of version 1.0.0 from ECMWF is stored under the following subdirectory,

https://access-svn.nci.org.au/trac/odb/browser/trunk/odb/Odb-1.0.0-Source

### ODB sources from UKMO

Unmodified ODB sources from UKMO are stored in the trunk with unique version numbers. For example, the ODB source of version 1.0.0 from UKMO is stored under the following subdirectory,

https://access-svn.nci.org.au/trac/odb/browser/trunk/odb/Odb-1.0.0-Source-meto
