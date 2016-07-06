
## ACCESS Coupled Model


### ACCESS-CM2: UM8.5/GA6 + CABLE (development)

The UM code is at /short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/

This is the UM8.5/GA6 AMIP CABLE code with updates to the OASIS coupler:

```
# 1. Copy CABLE AMIP
cp -R /short/p66/pbd562/UM_ROUTDIR/pbd562/vaqyb/* /short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/*
# 2. Edit /short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/baserepos/UMATMOS/src/UM/control/coupling/
# Note that the code in /short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/umatmos/ppsrc/ is generated at compile time
# and is subsequently redundant.
```

The compilation configuration file umatmos/cfg/bld-ACCESS_CM2_CABLE.cfg has been updated with the CABLE namelist:

```
# 1. Copy UM (coupled) configuration without CABLE
cp /short/p66/hxy599/access-cm2/submodels/UM8.5/umatmos/cfg/bld-ACCESS_CPL.cfg
 /short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/umatmos/cfg/bld-ACCESS_CM2_CABLE.cfg
# 2. Edit bld-ACCESS_CM2_CABLE.cfg
```

The compile script is compile/compile_UM8.5_CABLE_185

```
# 1. Copy UM (coupled) compile script without CABLE
cp /short/p66/hxy599/access-cm2/submodels/UM8.5/compile/compile_UM-185
 /short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/compile/compile_UM8.5_CABLE_185
# 2. Edit compile_UM8.5_CABLE_185
```

The run script is /short/p66/hxy599/access-cm2/exp/b96pi1C/b96pi1C

#### FAQ

1. **My job fails with an error like: "[[742]:26000] Signal: Bus error (7)"** \\ This indicates a problem on node 742, eg. due to a Lustre error.  Try restarting the job.# Attachments

- [Getting_started_with_ACCESS_rev031017c.pdf](https://accessdev.nci.org.au/trac/attachment/access/ACCESS_coupled/Getting_started_with_ACCESS_rev031017c.pdf)
