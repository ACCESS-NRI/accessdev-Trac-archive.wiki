 == Setting up puppet VM's
Tutorial is at https://docs.google.com/document/d/1ndDa505VPr4dXLRoojUh9nRBp7gzDsPAkD2c4h8EsFE
 - 1.1: Initial Git config
 - 1.2: Set up ssh keys
 - 1.4: Check out puppet source on cloudlogin
  - Repository is git@repos.nci.org.au:p/access.dev/puppet
 - 1.6: Register ssh key with Openstack 
 - Nova (Openstack) command examples:
```
nova list
nova flavor-list
nova keypair-list
```
  You may need to run a script called .nci-os-creds.sh or similar to get Openstack credentials set up correctly
 - 1.8: Boot a new accessdev-test instance
```
# Delete old instance (shutting down VM cleanly first is recommended). 
nova delete accessdev-test.nci.org.au
# Boot up new instance
./tools/nova-boot \
  --name accessdev-test.nci.org.au \
  --ip 130.56.244.73 \
  --install-updates \
  -- \
  --flavor m1.small.2 \
  --security-groups ssh,http,umui,ping
```

 ## Use cases
### Update revision of umui
 - https://trac.nci.org.au/trac/access/wiki/UMUIInstallation
### Test and update to new version of rose/cylc
 - First optionally could try a manual install on accessdev-test
  - https://trac.nci.org.au/trac/access/wiki/UpgradingRoseCylc

 - Create a new branch and test changes on accessdev-test. 
```
#in cloudlogin
cd puppet #(or wherever your puppet source is checked out to)
git status #check your working directory is clean
git checkout master
git pull
git checkout -b <user>/rose-update  # create new branch called <user>/rose-update
### Modify revisions in hieradata/project.yaml 
### modify any configuration files affected by the update
git commit -a # commit git changes to a particular revision
git push      # push changes back to central repository
```
 - For details about changes to puppet required when upgrading rose, see: https://trac.nci.org.au/trac/access/wiki/RosePuppetConfiguration#roseupdate
