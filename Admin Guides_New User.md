# Adding a new user

```
#!sh
# On cloudlogin.nci.org.au or other system with access to git repos

# Clone the repository - use git@repos or your_username@repos
git clone git@repos.nci.org.au:p/access.dev/puppet
cd puppet

# Make sure the repository is up to date
git pull origin master

# Edit the list of allowed users
vim manifests/nodes.pp

# Commit the change
git commit -a -m "Added user abc123"

# Push to the main repository
git push origin master

# Login to accessdev & update puppet
ssh accessdev.nci.org.au
sudo /usr/local/sbin/puppet-update
```
