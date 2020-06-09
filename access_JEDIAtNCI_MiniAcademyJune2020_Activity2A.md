## Interactive activity 2A

This covers "Tuesday A: Adding new observations to be assimilated"

### Steps 1

Follow the instructions in Monterey tutorial taking into account the differences in the file locations and names. For example, to produce a plot of brightness temperature observations from channel 15 of AMSU-A onboard NOAA-19 (instead of AMSU-A/MetOp-A as is the case in the Monterey tutorial) you will use,

```
hofx.py -f Data/hofx/amsua_n19_hyb-3dvar-gfs_2018041500_m_NPROC.nc4 -v brightness_temperature_15@ObsValue
```

Make similar changes and produce plots of model background in observation space, cost function, innovation and analysis increments.

Move the plots to the `Day2_Run1` directory as suggested in the Monterey tutorial.

Next, do the suggested exercise in the Monterey tutorial, which looks at observation cost (Jo). Bear in mind that the log file that is written out from our hybrid 3DVar run is `hyb-3dvar_gfs.run`
 
### Steps 2

Create a new directory to do today's exercise,

```
cd ${TOP_DIR}/academy/jedi/build/fv3-jedi/test
mkdir mytest_2a
cd mytest_2a
```

Then repeat Step 1 of "Interactive activity 1B" of the mini academy. You should end up with the needed executable, yaml, data files, etc. to run 3DVar (note the yaml config file is `hyb-3dvar_gfs.yaml`).

You can follow the Monterey tutorial step now.

### Steps 3

Follow the Monterey tutorial instruction paying attention to the difference in the run script and file names, etc.
