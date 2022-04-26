[[PageOutline]]

Useful links:
 - [GO Documentation](https://code.metoffice.gov.uk/trac/GO/wiki/GODocumentation)
 - [GO8 Releases](https://code.metoffice.gov.uk/trac/GO/wiki/GODocumentation/GO8.0/GO8Releases)

== GOSI9p8.0

Local Port In development

== General Notes

=== FCM Build configurations

Nemo build configurations are available in MOCI as of version 4450. To use these settings in a GO job add to app/fcm_make_ocean/rose-app.conf

```
config_root_path=fcm:MOCI.xm_tr

# Minimum version, use a later version if already set
config_revision=@4450

platform_config_dir=nci-x86-ifort
```
