----
```
#!html
<h1 style="text-align: center; color: blue"> Rose Stem FAQ </h1>
```
----

# Frequently Asked Questions about Rose and Cylc

## General

#### Q: What is Rose Stem?
**A:** A means to test code changes against standard tests. Each source code also contains a rose-stem directory which contains the tests. These are run as cylc suites and tested against known good output (KGO).

[Rose Stem Documentation](http://metomi.github.io/rose/doc/rose-rug-stem.html)

[The UM rose-stem Suite for External Users](https://code.metoffice.gov.uk/doc/um/vn10.1/papers/umdp_X09.pdf)

[VAR & OPS Rose Stem Documentation](http://ngamai04/~jinlee/var_ops_src/OPS32.0.0/rose-stem/doc/rose-stem.html)

#### Q: Where is the platform-specific information for the rose-stem suite?
**A:** Under rose-stem/site/<SITE>/ are a series of directories containing suite*.rc files which contain site-specific configurations, environment variables, suite families and groups of tasks to run.

#### Q: How do I compile my code with rose-stem?
**A:** The rose-stem/app directory contains fcm_make_extract and fcm_make tasks that extract code from the various repositories, and compile the code. Note that the extract and build config is part of the source code under src/config.

To run, the command is:

```
rose stem -vv --task=fcm_make:ops_x86_64_ifort_opt_mirror
```

This specifies the configuration to use (the platform, compiler and optimization level) and in this case extract from a mirror. fcm_make is dependent on fcm_make_extract, so fcm_make_extract will run first, if it hasn't been run yet. Executing this command will result in a gcylc window opening and the fcm_make family of tasks running.

#### Q: How do I run a rose-stem test?
**A** Like the rose-stem command used to do a build the command option, '--task' is used to specify the ID of the application to run and the FCM make config file to be used in the build.

To run, the command is:
 
```
rose stem -vv --task=<task_name>:<config_version> --define-suite=DEP_TASKS_COMPILE=false
e.g.
rose stem -vv --task=process_atms_glb:ops_x86_64_ifort_opt_mirror --define-suite=DEP_TASKS_COMPILE=false
```

#### Q: How do I have a look at a processed suite definition which was produced using 'meto' as the value of SITE
**A** Sometimes during the development of rose-stem suites and tasks for our site it's useful to examine processed rose-stem suite definitions ('suite.rc.processed') which are produced as if 'meto' was used for SITE.

Use following rose-stem arguments:

```

rose stem --group=ops_createbufrdirodb_kma_iasi_global: -S SITE='"meto"' -- --hold

```

This runs the group/task, "ops_createbufrdirodb_kma_iasi_global" using a default configuration. SITE is 'meto'.

## Issues

#### Q: What does it mean if I run a task and it can't find the host?
**A:** This usually means that the configuration was not defined correctly. 



