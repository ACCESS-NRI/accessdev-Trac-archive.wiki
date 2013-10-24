# Creating Web & Network Services

For services that require their own port:

 * Create a secgroup
```
nova secgroup-create nrpe
nova secgroup-add-rule nrpe tcp 5666 5666 0.0.0.0/0
```

 * Open the firewall in the service's Puppet module (http/s and ssh are open by default)
```
firewall {"200 NRPE from ${sourceip}":
    port   => 5666,
    proto  => tcp,
    source => $sourceip,
    action => accept,
}
```
