----
```
#!html
<h1 style="text-align: center; color: blue"> Rose Stem FAQ </h1>
```
----

# Frequently Asked Questions about Rose Stem

[[PageOutline(2-8,Contents,inline)]]

## General

### Q: What is Rose Stem?
**A:** A means to test code changes against standard tests. Each source code also contains a rose-stem directory which contains the tests. These are run as cylc suites and tested against known good output (KGO).

[Rose Stem Documentation](http://metomi.github.io/rose/doc/rose-rug-stem.html)

[The UM rose-stem Suite for External Users](https://code.metoffice.gov.uk/doc/um/vn10.1/papers/umdp_X09.pdf)

[VAR & OPS Rose Stem Documentation](http://ngamai04/~jinlee/var_ops_src/OPS32.0.0/rose-stem/doc/rose-stem.html)

### Q: Where is the platform-specific information for the rose-stem suite?
**A:** Under rose-stem/site/<SITE>/ are a series of directories containing suite*.rc files which contain site-specific configurations, environment variables, suite families and groups of tasks to run.

### Q: How do I compile my code with rose-stem?
**A:** The rose-stem/app directory contains fcm_make_extract and fcm_make tasks that extract code from the various repositories, and compile the code. Note that the extract and build config is part of the source code under src/config.

To run, the command is:

```
rose stem -vv --task=fcm_make:ops_x86_64_ifort_opt_mirror
```

This specifies the configuration to use (the platform, compiler and optimization level) and in this case extract from a mirror. fcm_make is dependent on fcm_make_extract, so fcm_make_extract will run first, if it hasn't been run yet. Executing this command will result in a gcylc window opening and the fcm_make family of tasks running.

### Q: How do I run a rose-stem test?
**A** Like the rose-stem command used to do a build the command option, '--task' is used to specify the ID of the application to run and the FCM make config file to be used in the build.

To run, the command is:
 
```
rose stem -vv --task=<task_name>:<config_version> --define-suite=DEP_TASKS_COMPILE=false
e.g.
rose stem -vv --task=process_atms_glb:ops_x86_64_ifort_opt_mirror --define-suite=DEP_TASKS_COMPILE=false
```

To avoid running rose-ana tasks, you can use the following
```
rose stem --task=... -S DEP_TASKS_COMPARE_EXTERNAL=false
```

=== Q: How do I run stem tests to test code changes for a component, ?
**A** Stem testing is intended to make sure you haven't broken anything when you modify the source code. You should always run all the relevant stem tests after any code changes, and check that the outputs haven't changed (unless they are supposed to). The outputs are tested against KGOs using rose-ana tasks, which exist along side the stem tests.

For UM testing, see [The UM rose-stem Suite for External Users](https://code.metoffice.gov.uk/doc/um/vn10.1/papers/umdp_X09.pdf)

For OPS stem testing, there are a range of apps to test ODB creation, and OPS processing of all the various observation types that are in use. These stem tests are run by the Met Office as well as by NCI, and include almost all stem tests with _bom_ in the name, as well as tasks with access_c in the name.
You can run the full array of OPS stem tests by typing
` rose stem --task=bomall `
This will compile the code using the default config `ops_x86_64_ifort_opt_mirror` and run all the stem tests, comparing against KGOs. N.B. the KGOs are not always updated in sync with the trunk, so it's a good idea to check if the tests fail before making any code changes.

For SURF and VAR, stem tests are not set up and controlled. However, it is probably possible to run some of the existing stem tests as the input files usually exist on jasmin (if not in the jasmin mirror at NCI).

### Q: How do I have a look at a processed suite definition which was produced using 'meto' as the value of SITE
**A** Sometimes during the development of rose-stem suites and tasks for our site it's useful to examine processed rose-stem suite definitions ('suite.rc.processed') which are produced as if 'meto' was used for SITE.

Use following rose-stem arguments:

```

rose stem --group=ops_createbufrdirodb_kma_iasi_global: -S SITE='"meto"' -- --hold

```

This runs the group/task, "ops_createbufrdirodb_kma_iasi_global" using a default configuration. SITE is 'meto'.

## Issues

### Q: What does it mean if I run a task and it can't find the host?
**A:** This usually means that the configuration was not defined correctly. 



