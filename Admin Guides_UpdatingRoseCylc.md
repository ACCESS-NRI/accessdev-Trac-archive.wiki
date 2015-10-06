# Updating rose and cylc

## On raijin

### cylc 
```
% newgrp access.admin
% cd ~access/apps/cylc
```
Update the git repository:
```
% cd git
% git pull
```
Check what tags are available
```
% git tag
```
Clone the local repository for the new version (e.g. if the latest tag is '6.7.0'):
```
% cd ..
% git clone git 6.7.0
```
Set the new version to the correct tag
```
% cd 6.7.0
% git checkout 6.7.0
```

Create file conf/job-init-env.sh as follows with the rose version set appropriately (see #189)
```
. /etc/profile
. ~/.profile
module use ~access/modules
module load cylc/wrapper
# Load matching rose module for this version of cylc
module load rose/2015.08.0
module load fcm
```
