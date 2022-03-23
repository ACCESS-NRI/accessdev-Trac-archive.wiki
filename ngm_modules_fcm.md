== FCM

UM Build tool

http://metomi.github.io/fcm/doc/user_guide/

https://github.com/metomi/fcm

![https://accessdev.nci.org.au/jenkins/buildStatus/icon?job=BOM%2Fngm%2Finstall-fcm%2Fmaster, link=https://accessdev.nci.org.au/jenkins/job/BOM/job/ngm/job/install-fcm](https://accessdev.nci.org.au/jenkins/buildStatus/icon?job=BOM%2Fngm%2Finstall-fcm%2Fmaster, link=https://accessdev.nci.org.au/jenkins/job/BOM/job/ngm/job/install-fcm)

=== Usage notes

Keywords have been set up to use the /g/data/ki32 mirror

Use this mirror in a Rose suite by adding
```
module use /g/data/access/ngm/modules
```
after 'module use ~access/modules'

=== Admin notes

Keywords can be updated in the install repository https://git.nci.org.au/bom/ngm/install-fcm/, trigger a jenkins build to install the update
