# NCI implementation of the UM rose stem tests

Since vn10.0 there have been NCI versions of some of the UM rose stem tests, e.g. https://code.metoffice.gov.uk/trac/um/wiki/StandardJobs. These tests all use identical configurations to the Met Office tests except that for some of the N48 tests small processor decompositions like 2x2 have been converted to use a full node.

All tests use Met Office input files mirrored from jasmin to `/g/data/access/TIDS/UM/inputs`. Results are compared against locally generated known good output (KGO) in `/g/data/access/KGO/standard_jobs/rose/`. Note that because the KGO comparison tests for exact matches we can't use Met Office results. The process for updating these still needs to be streamlined (#181)

At 10.5 the tests include (see `rose-stem/site/nci/graph-standard.rc`)

 * nci_n96_amip_eg
 * nci_n96_amip_eg_drhook
 * nci_ukca_eg_strattrop
 * nci_n48_nd_noomp
 * nci_n48_nd_omp_ios_comp_check (compiler bounds checking)
 * nci_n48_eg_omp_noios
 * nci_n48_eg_omp_ios
 * nci_n48_eg_noomp
 * nci_n48_ga7_amip_2day
 * nci_n512_eg (uses IOS)
 * nci_scm_togacoare_ga6
 * nci_scm_gabls3_ga6
 * nci_global_to_lam_eg  (runs SEUKV from N512)

## Running the tests
Check out the UM trunk or a branch and cd to the top level directory. Then
```
rose stem --group=developer
```
There is also an optional runtime variable NCI_EXPRESS_LIMIT (default 16). Jobs using <= this number of cores run on the express queue. For example, use
```
rose stem --group=nightly -S NCI_EXPRESS_LIMIT=32
```
if you want this group including the 32 core ga7_amip jobs to all run in the express queue. The available groups are defined in `rose-stem/site/nci/graph-group.rc`. We're in hte process of setting up a more appropriate [{nci_developer] group of tests https://code.metoffice.gov.uk/trac/um/ticket/1889.

## Compiler and MPI versions

The test configuration in the trunk uses intel-fc/15.0.1.133 and openmpi/1.8.5. The tests use a prebuilt gcom library so the appropriate module must be loaded (`rose-stem/site/nci/family.rc`).

However tests with intel-mpi also work and give **identical** results.

## Automated testing
Scott has set up automatic nightly and weekly runs of the appropriate task groups using [Jenkins](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/Jenkins#).

Results are also available via rosebush at https://accessdev.nci.org.au/rose-bush/suites/accesstester.
