In progress-

Standard AMIP runs should be identical across Solar and Vayu when processed using UMUI @ revision 109. Note that changes past this point in the vn7.3 subdirectory may affect results, check the version using ` svn log -l 1 ~access/umui2.0/vn7.3 `. The runs on Vayu have the UM branch versions locked to ones matching the Solar runs so won't change with edits to the repositiory.

# Runs
## ACCESS1.0 (HadGEM2-MOSES) AMIP
### Solar
 * waaac - build
 * waaad - run
### Vayu
 * saac? - build + run

## ACCESS1.3 (HadGEM3-CABLE) AMIP
### Solar
 * waaaf - build
 * waaag - run
### Vayu
 * saad? - build + run (will be a copy of uaetn)

# Hand Edits

Access specific hand edits stored in ~access/umui_jobs/hand_edits/access1.?
```
access_coupled.ed       Defines environment variables ACCESS and OASIS3
hadgem2_r1.1.ed         Sets HadGEM options not available in umui
coupled_setup_hg2m.ed   Changes to make AMIP runs match HG2-MOSES
monthly_dump.ed         Changes dump frequency to get dumps at end of month
natforce.ed             Natural forcing
ancilhead.ed            Sets NANCIL_LOOKUPSA to 100,000
openmpi.ed              Reloads openmpi and netcdf
```

# Branches
[fcm:um_br/pkg/Rel/ACCESS1.3/src](https://access-svn.nci.org.au/trac/um/browser/branches/pkg/Rel/ACCESS1.3/src)

# Overrides
Access specific overrides stored in ~access/umui_jobs/overrides/coupled
### Vayu
```
nci_coupled.ovr        General flags
nci_coupled_file.ovr   Flags for control/coupling/* and control/top_level/{atm_step,u_model}
nci_fpe0.ovr           Flags for control/top_level/{flumeMain,scm_shell}
```
