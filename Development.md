[[PageOutline]]
# Access Development

This is the development system for the Australian Community Climate and Earth-System Simulator.

It provides a shared development environment for all members of the Australian Climate community, as well as interfaces for running the ACCESS climate model.

For assistance using the ACCESS systems please email access_help@nf.nci.org.au. Editing the wiki requires an [account from NCI](http://nci.org.au/access/getting-access-to-the-national-facility/register-as-new-user/).

## Accessdev sysadmins

Scott Wales ( ARC CoE CSS )
Robin Bowen ( BoM )
Peter Uhe ( CSIRO )
Ashley Sulaiman ( BoM )
Chris Allen ( NCI )

**[Experiment Database](https://accessdev.nci.org.au/rosie/au/search?s=*)**

## Progress towards public release:

[[TicketQuery(milestone=accessdev v1.0,format=progress)]]

<!--
These lists are generated automatically, to add to them create a new wikipage with prefix 'UserGuides/', e.g. trac/wiki/UserGuides/ExampleGuide

-->

# User Guides

For guides on how to use the Accessdev system as a researcher please go to the [ACCESS Wiki](http://trac.nci.org.au/trac/access) (Requires a NCI account)

**[/newticket Report an Issue]**

## Development on Accessdev

Guides for using the developer tools on Accessdev for collaborative model development

[[TitleIndex(Development/,hideprefix,format=hierarchy)]]

## Puppet Info

Information on the Puppet system, which is used to configure the Accessdev server

[[TitleIndex(Puppet/,hideprefix,format=hierarchy)]]

## NCI Bundles

Documentation specific to the NCI cloud team's bundle system

 * [[NCI Bundles/Getting Started|Getting Started]]
[[TitleIndex(NCI Bundles/,hideprefix,format=hierarchy,exclude=NCI Bundles/Getting Started)]]

## Admin Guides

Guides for administration tasks

[[TitleIndex(Admin Guides/,hideprefix,format=hierarchy)]]

## Miscellaneous Admin

New accessdev sysadmins are added by NCI sysadmins as member of the OpenStack tenant. 

Sudo rights are automatically given by adding a user to the ju7_1 group.

Then the "master" branch maintainer can add new sysadmin to root mail alias by updating the list under "bundle::nci::mail_forwarder::aliases_hash" in the "hieradata/project.yaml" file.

Also give new sysadmin TRAC_ADMIN privileges on permissions page of trac wiki.
