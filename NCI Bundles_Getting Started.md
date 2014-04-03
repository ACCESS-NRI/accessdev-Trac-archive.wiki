[[PageOutline]]
```
#!div style="max-width: 800px"
# Starting Out

## Bundle Structure

The NCI Bundle system can be downloaded from `git@repos.nci.org.au:/nci/puppet`

 * **puppet/**
  * **hieradata/** - Hiera configuration files for setting Puppet default arguments
  * **manifests/** - Contains the Puppet entry point `site.pp`
  * **modules/** - Contains Puppet modules that can be used to configure the system
  * **corefw/** - NCI provided modules
  * **private/** - Contains sensitive information
  * **tools/** - VM Boot scripts

## Booting a VM

To boot a VM you will need your NCI OpenStack credentials loaded in your environment. If you're running on _cloudlogin_ this should be done automatically, if you're working from your own computer you will need to install [python-novaclient](https://pypi.python.org/pypi/python-novaclient) (e.g. `pip install --user python-novaclient`)

## Default Settings

```
