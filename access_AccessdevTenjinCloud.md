# User information regarding the migration of accessdev to the NCI Tenjin cloud infrastructure

Accessdev is currently running in an out of date cloud environment and needs to move to the better supported NCI Tenjin cloud infrastructure (http://nci.org.au/systems-services/national-facility/cloud-computing/tenjin/). We hope to do this migration in October 2016.

Our intention is that the core functionality provided by accessdev: 
 * rose (and rosie, rose bush etc)
 * cylc
 * fcm
 * UMUI
 * /g/data file system mounts
will work identically on the new system.

In addition all home directories will be copied to the new environment.

We're not planning to support using NCI modules on accessdev after the update, since you can now access modules and the /g/data filesystem on NCI's virtual desktops - http://nci.org.au/systems-services/national-facility/vdi.

However specialist local modules like moose-client-wrapper will be ported.
