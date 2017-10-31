# Installing a new UM version

## Prebuilds
Create prebuilds for new version [access/RoseSuitePrebuilds](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/RoseSuitePrebuilds#)

## Inputs for standard jobs
Move last version directory in `/g/data/access/TIDS/UM/standard_jobs/inputs/` to the new version and create a link. E.g. 
```
mv vn10.8 vn10.9
ln -s vn10.9 vn10.8
```
The JASMIN rsync doesn't handle the moved link well, so this saves unnecessarily downloading a full extra copy when JASMIN eventually updates (it's quite out of date at the moment).

## Create new KGOs

The `update_kgo.py` script requires failed rose-ana tasks to get the names of the files to setup. These can only be generated using the KGO paths from the last revision before the new version. Therefore, check out latest version of UM and replace `rose-stem/site/meto/variables.rc` by the last revision before the paths were updated. Note that the NCI installation uses this meto file.

Make sure the rose configuration is set to create the rose-ana DB. On raijin, `$HOME/.metomi/rose.conf` should have
```
[rose-ana]
kgo-database=.true.
```

Note that this is only necessary for updating KGOs, not for normal ticket testing.

Run full set of tests with `rose stem --group=nci`. All the rose-ana kgo tasks should fail. This should create `cylc-run/um_trunk/log/rose-ana-comparisons.db`.

== Create version directory in `~access/umdir`
Run `rose stem --group=nci_install` and then copy the `share/vnX.Y` directory to `~access/umdir`.
