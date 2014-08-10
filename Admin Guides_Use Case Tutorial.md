 == Setting up puppet VM's
Tutorial is at https://docs.google.com/document/d/1ndDa505VPr4dXLRoojUh9nRBp7gzDsPAkD2c4h8EsFE
 - 1.1: Initial Git config
 - 1.2: Set up ssh keys
 - 1.4: Check out puppet source on cloudlogin
  - Repository is git@repos.nci.org.au:p/access.dev/puppet
 - 1.6: Reginster ssh key with Openstack 
 - Nova (Openstack) command examples:
```
nova list
nova flavor-list
nova keypair-list
```
 - 1.8: Boot a new accessdev-test instance
```
./tools/nova-boot \
  --name accessdev-test.nci.org.au \
  --ip 130.56.244.73 \
  --install-updates \
  -- \
  --flavor m1.small.2 \
  --security-groups ssh,http,umui,ping
```

 ## Use cases
 - Update revision of umui
  - https://trac.nci.org.au/trac/access/wiki/UMUIInstallation
 - Test and update to new version of rose/cylc
  - https://trac.nci.org.au/trac/access/wiki/UpgradingRoseCylc
  - https://trac.nci.org.au/trac/access/wiki/RosePuppetConfiguration
