# Using prebuilds with rose suites


## Creating prebuilds 

See also section 11 of UMDP X4, https://code.metoffice.gov.uk/doc/um/vn10.3/papers/umdp_X04.pdf

X4 recommends setting the prebuild to use the source code directly from the repository rather than from a working copy.

Recommended command is something like

```
 rose stem -S PREBUILDS=false --group=fcm_make --source=fcm:um.xm_tr@vn10.5 --name=vn10.5_prebuilds --config=/home/599/mrd599/um_vn10.5/rose-stem
```

At the moment we don't have an fcm-make group in our rose-stem configuration so run the complete group=nci and just hold all the model reconfig and run tasks. E.g.
```
rose stem -S PREBUILDS=false --group=nci --source=fcm:um.xm_tr@vn10.5 --name=vn10.5_prebuilds --config=/home/599/mrd599/vn10.5_prebuilds/rose-stem -- --hold
```

The prebuild directory is set in `rose-stem/site/nci/variables.rc` as 
```
{%- set PREBUILD_NCI_ROOT_DIR   = '/g/data/access/cylc-run/vn10.5_prebuilds' %}
```
(the version number is automatically updated by the UM release script).

To create the prebuilds in this directory it's necessary to modify the fcm_make tasks in `rose-stem/site/nci/runtime.rc` and also the fcm_make_um app. E.g. in runtime.rc, define a new variable in each task
```
    [[fcm_make_nci_um_high_omp]]
        [[[environment]]]
	    NCI_PREBUILD_DIR=[PREBUILD_NCI_ROOT_DIR ]/fcm_make_nci_um_high_omp 

    [[fcm_make2_nci_um_high_omp]]
        [[[environment]]]
            NCI_PREBUILD_DIR=[PREBUILD_NCI_ROOT_DIR ]/fcm_make_nci_um_high_omp 
```

Because we're running with PREBUILDS=false, the PREBUILD variable isn't defined so can't use that.

In `app/fcm_make_um/rose_app.conf` add
```
dest-orig=$NCI_PREBUILD_DIR
dest-cont=$NCI_PREBUILD_DIR
```
befeore the `[env]` section.

The resulting fcm-make.cfg file has
```
extract.location{diff}[um] = fcm:um.xm_tr@vn10.5
```
rather than the specific directory a normal rose-stem build would have
```
extract.location{diff}[um] = /home/599/mrd599/vn10.5_prebuilds
```
