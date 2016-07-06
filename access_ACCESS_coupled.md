
## ACCESS Coupled Model


### ACCESS-CM2: UM8.5/GA6 + CABLE (development)

The UM code is at /short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/

This consists of:

1. The UM8.5/GA6 AMIP CABLE code

```
# UM:
fcm:um-tr
fcm:um_br/dev/vn8.5/GlobalAtmos6p0/src
fcm:um_dev/vn8.5/local_changes/src
fcm:um_dev/jxs599/ACCESS/ACCESS_CM2/UM8.5_t2/src
# JULES:
fcm:jules_br/dev/jxs599/ACCESS_CM2/myJuleSvnUrl
fcm:jules_br/dev/jxs599/ACCESS_CM2/myGlobalLand
fcm:jules_br/share/CABLE-JULES-ACCESS_CM2/JULES_t8
```

2. Updates to the OASIS coupler

```
# CABLE AMIP:
/short/p66/pbd562/UM_ROUTDIR/pbd562/vaqyb/
# CABLE coupled:
/short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/
# The updates are to:
/short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/baserepos/UMATMOS/src/UM/control/coupling/
# Note that the code in /short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/umatmos/ppsrc/ is automatically generated
# at compile time and is subsequently redundant.
```

The compilation configuration file umatmos/cfg/bld-ACCESS_CM2_CABLE.cfg has been updated with the CABLE namelist:

```
# UM (coupled) configuration without CABLE:
/short/p66/hxy599/access-cm2/submodels/UM8.5/umatmos/cfg/bld-ACCESS_CPL.cfg
# UM (coupled) configuration with CABLE:
/short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/umatmos/cfg/bld-ACCESS_CM2_CABLE.cfg
```

The compile script is compile/compile_UM8.5_CABLE_185

```
# UM (coupled) compile script without CABLE:
/short/p66/hxy599/access-cm2/submodels/UM8.5/compile/compile_UM-185
# UM (coupled) compile script with CABLE:
/short/p66/hxy599/ACCESS2/submodels/UM8.5_CABLE/compile/compile_UM8.5_CABLE_185
```

The run script is /short/p66/hxy599/access-cm2/exp/b96pi1C/b96pi1C

#### FAQ

1. **My job fails with an error like: "[[742]:26000] Signal: Bus error (7)"** \\ This indicates a problem on node 742, eg. due to a Lustre error.  Try restarting the job.# Attachments

- [Getting_started_with_ACCESS_rev031017c.pdf](https://accessdev.nci.org.au/trac/attachment/access/ACCESS_coupled/Getting_started_with_ACCESS_rev031017c.pdf)
