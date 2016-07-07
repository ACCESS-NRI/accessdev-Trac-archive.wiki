## Importing VARstats into the access-svn utils repository

Peter Steinle received a tarball copy of VARstats and a copy of VARstats User Guide from Keir Bovis on 24 May 2016 (see attachment below).

The VARstats source was imported into the following location of access-svn utils repository,

https://access-svn.nci.org.au/svn/utils/trunk/varstats

## Installing VARstats on Raijin

Location of installation,

raijin6:/projects/access/da/utilities/var/varstats/varstats

Note that the reason for repeated 'varstats' in the directory name is because we may need to upgrade and install newer version of VARstats, in which case we may need a backup copy. This could be handled by having a backup directory,

   raijin6:/projects/access/da/utilities/var/varstats/varstats.upto20161010


Then the updated installation may go into,

   raijin6:/projects/access/da/utilities/var/varstats/varstats

## Documentation

As VARstats is not available yet on the MOSRS repository its documentation is not browserable either. As a temporary solution I have put a copy of Anna Booton's User Guide on my accessdev 'public_html' location. So it's URL is,

https://accessdev.nci.org.au/~jtl548/varstats/VARstats.pdf

## VARSTATS Testing
Xudong Sun currently tests VARSTATS at /g/data/dp9/xds548/source/VARSTATS.

Relevant plots at above directory.

sample display and its explanation at Wiki:
 http://ngamai04:8011/APS1/wiki/SWGNotes_20160603
Some examples of our APS3 run: i.e:, ad269 (hybrid var) and ad040 for (Sat) Obs impacts on VAR and OPS [ ​https://accessdev.nci.org.au/~xds548/varstatplots_ad040_wrt_ad269.html ] [ ​https://accessdev.nci.org.au/~xds548/opsstatplots_ad040_wrt_ad269.html ] 



# Attachments

- [VARSTATS.tgz](https://accessdev.nci.org.au/trac/attachment/ticket/280/TicketSummary/VARSTATS.tgz)
- [VARstats.pdf](https://accessdev.nci.org.au/trac/attachment/ticket/280/TicketSummary/VARstats.pdf)
