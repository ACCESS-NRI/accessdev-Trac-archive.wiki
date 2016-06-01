# Ancillary Files

Index page for various information on ancillary files

## Ancillary files on raijin

Rose stem suites expect ancillary files to be in `$UMDIR/ancil/atmos/` = `/projects/access/umdir/ancil/atmos`. Subdirectories for various resolutions are links to `/g/data/access/TIDS/UM/ancil/atmos` which is rsynced from Jasmin (see #172). Extra resolutions added as required.

Proposed ancillary file directory rationalization on raijin #234

## Ancillary generation code 

Code repository, trac, documentation etc https://code.metoffice.gov.uk/trac/ancil

The ANTS system will eventually replace CAP (nowhere near complete yet) \\
https://code.metoffice.gov.uk/trac/ancil/browser/ants \\
https://code.metoffice.gov.uk/doc/ancil/ants/index.html

Met Office Technical Infrastructure ancillary project
https://code.metoffice.gov.uk/trac/TI/wiki/TIAN

Building latest version of CAP on raijin (includes rose-stem tests that generate ancillaries for n768e, ukv and e4_11001000_euro
https://code.metoffice.gov.uk/trac/ancil/ticket/259

## Suites for ancillary files

## ACCESS grid namelists
Ticket for adding ACCESS ancillary namelists to repository https://code.metoffice.gov.uk/trac/ancil/ticket/313

### Older versions of CAP
Local repository
https://access-svn.nci.org.au/trac/cap/browser

Running CAP 8.3
https://accessdev.nci.org.au/trac/wiki/access/CAP_raijin

Building older CAP versions on raijin
https://accessdev.nci.org.au/trac/wiki/access/CentralAncillaryProgram

## Various issues

### Orography source data problems

HighResolutionAustralianOrography

Smoothing of ACCESS-R orography over PNG to avoid crashes
http://ngamai04.bom.gov.au:8011/APS1/wiki/R12Orog

### Mask issues

Missing Fiji and Australian orography #165, http://ngamai04.bom.gov.au:8011/APS1/wiki/MissingFiji

APS city masks not matching AWS locations #258

## Various python utilities

[Main index page for utilities](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/UMFiles#)

Editing land sea masks AncillaryFileModification

ACCESS TC extracts appropriate sub-region from full region ancillary file with subset_ancillary.py.  
Problems with this if the sub-region doesn't contain any global model land points 

http://ngamai04.bom.gov.au:8011/APS1/wiki/TCReconfig

