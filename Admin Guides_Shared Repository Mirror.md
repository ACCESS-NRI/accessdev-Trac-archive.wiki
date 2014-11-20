** In development, see #156 **

# Shared Repository Mirror

To support usage of the UM shared repository system at NCI we provide a local repository mirror. This mirror is read-only, and provided primarily so that the FCM build system can run unattended without needing to store authentication.

## Using the Mirror

The mirror is available on Accessdev, using the FCM keywords:

 * **fcm:um.xm**: Unified Model
 * **fcm:jules.xm**: JULES
 * **fcm:gcom.xm**: GCOM

The mirror repositories are synchronised with the main server every 10 minutes

## Implementation Details

The mirror is a read-only copy of the repositories at https://code.metoffice.gov.uk/svn, it is synchronised with the main repository every 10 minutes. No password is required to read the code, but the repository can only be accessed from Accessdev.

The mirror runs on the NCI openstack cloud under the access.dev account, as the server svn.accessdev.nci.org.au at IP address 130.56.244.76

The mirror was configured using the Puppet repository at https://github.com/ScottWales/svnmirror

The mirror uses the account 'coecssro' to synchronise with the Met Office server

A self-signed SSL certificate was used for the service according to the instructions at http://wiki.centos.org/HowTos/Https, this is installed on Accessdev by the accessdevnode::devtools Puppet class.

To create a new admin account send a Github pull request changing the file https://github.com/ScottWales/svnmirror/blob/master/hieradata/admins.yaml to add your username and public ssh key
