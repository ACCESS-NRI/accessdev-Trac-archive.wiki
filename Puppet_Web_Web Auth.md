# Web Authentication

To enable authentication using NCI's LDAP directory for an Apache server add a config section like:
```
<Location />
    Deny from all
    Satisfy any

    AuthType            Basic
    AuthBasicProvider   ldap
    AuthLDAPURL         "ldaps://sfldap0.anu.edu.au/ou=People,dc=apac,dc=edu,dc=au"
    AuthName            "Please enter your NCI credentials"
    require             valid-user
</Location>
```

You will also need to turn off LDAP certificate verification, add in `/etc/httpd/conf/httpd.conf`
```
LDAPVerifyServerCert Off
```

Sample setup with all of the modules required using the [puppetlabs/apache](https://forge.puppetlabs.com/puppetlabs/apache) class is

```
class roles::webserver {
  include apache

  # ...

  # Required for LDAP authentication
  include apache::mod::auth_basic
  include apache::mod::authnz_ldap
  apache::mod{'authz_user':}
  apache::mod{'authz_default':}

  file {'/etc/httpd/conf.d/ldapverify.conf':
    content => "LDAPVerifyServerCert Off\n"
  }
}
```
