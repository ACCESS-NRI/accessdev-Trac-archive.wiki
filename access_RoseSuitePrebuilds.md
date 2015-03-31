# Using prebuilds with rose suites


## Creating prebuilds 

See also section 10 of UMDP X4, https://code.metoffice.gov.uk/doc/um/vn10.1/papers/umdp_X04.pdf

Met Office rose stem suites set

{%- set PREBUILD_HPC_ROOT_DIR='/home/h01/frum/cylc-run/vn10.1_prebuilds/share' %}

The PS36 Met Office suite app/fcm_make_um/rose-app.conf specifies a particular configuration
```
prebuild=/home/h01/frum/cylc-run/vn10.1_prebuilds/share/fcm_make_metohpc_um_high_omp
```

Task to create prebuilds for a number of configurations added to branch martindix/vn10.1_nci_rose_stem.

X4 recommends setting the prebuild to use the source code directly from the repository 

Run this as

```
 CYLC_VERSION=6.3.0 ROSE_VERSION=2015.02.0 rose stem  -S SITE=\'nci\' -S PREBUILDS=false -S UMDIR=\'/projects/access/umdir\'  --group=fcm_make --source=fcm:um.xm_tr@vn10.1 --name=vn10.1_prebuilds --config=/home/599/mrd599/vn10.1_nci_rose_stem/rose-stem
```

The resulting fcm-make.cfg file has
```
extract.location{diff}[um] = fcm:um.xm_tr@vn10.1
```
rather than the specific directory a normal rose-stem build would have
```
extract.location{diff}[um] = /home/599/mrd599/vn10.1_nci_rose_stem
```

Now on accessdev, copy directory `~/cylc-run/vn10.1_prebuilds/share/fcm_make_CONFIG` to `~access/prebuilds_non_svn/vn10.1_prebuilds`, where CONFIG is the particular build configuration. Note that directory `prebuilds_non_svn` is just temporary until #167 is resolved.

On raijin, copy directory `~/cylc-run/vn10.1_prebuilds/share/fcm_make_CONFIG` to 
`~access/prebuilds/vn10.1_prebuilds`

Moving prebuilds is tricky, see https://github.com/metomi/fcm/issues/185

## Using prebuilds

Use 
```
PREBUILD_NCI_ROOT_DIR=/projects/access/cylc-run/vn10.1_prebuilds
```
