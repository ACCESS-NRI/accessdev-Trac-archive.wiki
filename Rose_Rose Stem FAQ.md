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

=== Q: How do I run stem tests to test code changes for a component like OPS?
**A** Stem testing is intended to make sure you haven't broken anything when you modify the source code. You should always run all the relevant stem tests after any code changes, and check that the outputs haven't changed (unless they are supposed to). The outputs are tested against KGOs using rose-ana tasks, which exist along side the stem tests.

For UM testing, see [The UM rose-stem Suite for External Users](https://code.metoffice.gov.uk/doc/um/vn10.1/papers/umdp_X09.pdf)

For **OPS** stem testing, there are a range of apps to test ODB creation, and OPS processing of all the various observation types that are in use. These stem tests are run by the Met Office as well as by NCI, and include almost all stem tests with _bom_ in the name, as well as tasks with access_c in the name.
You can run the full array of OPS stem tests by typing
` rose stem --task=bomall `
This will compile the code using the default config `ops_x86_64_ifort_opt_mirror` and run all the stem tests, comparing against KGOs. N.B. the KGOs are not always updated in sync with the trunk, so it's a good idea to check if the tests fail before making any code changes.

For **SURF** and **VAR**, stem tests are not set up and controlled. However, it is probably possible to run some of the existing stem tests as the input files usually exist on jasmin (if not in the jasmin mirror at NCI). Some modification of the source code might be required to run the stem tests.

=== Q: How do I make a new stem test to go with my source code changes?
**A** When you add to the source code, sometimes you need to create a stem test to exercise that new part of the code. In that case, there should be a stem test to go with your code changes, when you submit them for review. Here's how to create a stem test.

- Create  a branch off the trunk.
- Compile and run the stem tests to see which ones fail rose-ana (the controls need to be updated but no one is assigned to it).
- Check the stdout in the logs (or in the control logs) to pick which ones should fail the odb migration
- If necessary, update the control for the test (this requires a new ticket, copying the controls to the control directory, changing the path to the controls in rose-stem/site/nci/ops/suite-controls.rc, retest, submit for review. Once committed to trunk, take a new branch for your stem test. In theory, this whole process only takes a day minimum).
- Take a look at the ops_createodb2_<obtype>_global_small test and see if that is the kind of thing you are doing
- Create your test
- Run your test
- Copy results to a control dir and set up suite-controls
- set up rose_ana task
- retest branch
- submit to review


=== Q: The stem test controls are failing at the head of the trunk
Often, code changes are made without information us that they will alter the KGOs for some stem tests. If it is known that they are tests run by specific partners, ideally the person making the changes will notify the partners, and a new control can be organized to be added at the same time as the changes are committed to the trunk. However for OPS the stem tests were only recently introduced and VAR and SURF are not set up, so this hasn't been happening. The end result is that our KGOs become out of date, and need to be updated. This is a description of how to update the controls once they start to fail.

- Create a ticket and cc at least one code owner, plus appropriate ITO (if you aren't one).
- Create  a branch off the trunk.
- Compile and run the stem tests to see which ones fail rose-ana.
- At this point you might want to check why the tests are failing. 
 - If you go to <your_branch>/rose-stem/site/meto/<component>/suite-controls.rc you can see which controls have been updated since the last release.
 - You may need to flick back through previous revisions to find all relevant changes
 - The Met Office controls include the ticket number for which the controls were updated, and you can check the ticket to see why the controls changed.
 - Alternatively, if you click on 'blame' at the top of the page, you can see the revision when the control changed. If you click on the revision number (right columm) you will get the change set, which usually includes the ticket number as well.
- Once you're satisfied which controls need to be updated, you need to copy the control files to the shared location. For OPS this is "/g/data/access/OPS/KGO/"
 - Create a new directory for the controls, which for example is named "control-t<ticket_number>", either the ticket number which altered the code, or your ticket to update the controls.
 - Into this directory copy the log and work directories, i.e. `cp $CYLC_SUITE_DIR/log <your_control_dir>; cp $CYLC_SUITE_DIR/work <your_control_dir>`
- Modify the <your_branch>/rose-stem/site/nci/<component>/suite-controls.rc to point to your control dir for the relevant tasks.
- Rerun the stem tests and check that no rose-anas fail.
- If necessary, get an ITO to copy the new controls to the correct directory, then repeat the above two steps, with the correct path.
- Commit your changes to the repository
- Update your ticket with changeset info and anything else
- Submit your ticket for review and assign to a code owner.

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



