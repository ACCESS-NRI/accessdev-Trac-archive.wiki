** In development, see #156 **

# Shared Repository Mirror

To support usage of the UM shared repository system at NCI we provide a local repository mirror. This mirror is read-only, and provided primarily so that the FCM build system can run unattended without needing to store authentication.

## Using the Mirror

The mirror is available on both Accessdev and Raijin, using the FCM keyword **fcm:um.xm**

## Implementation Details

The mirror is a read-only copy of the repositories at https://code.metoffice.gov.uk/svn, it is synchronised with the main repository every 10 minutes. Authentication is based on being a member of NCI's **access** LDAP group for filesystem mirrors, and IP-restricted for https mirrors.
