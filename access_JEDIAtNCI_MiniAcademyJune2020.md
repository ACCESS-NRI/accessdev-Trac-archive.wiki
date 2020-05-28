# Mini JEDI Academy - June 2020

All the lecture slides and tutorial instructions are in [http://academy.jcsda.org/2020-02/index.html](http://academy.jcsda.org/2020-02/index.html).


## Preparing for the tutorial

* Go to the official page of the JEDI academy held at Monterey (http://academy.jcsda.org/2020-02/index.html). Follow the link, "Preparation and Resources" and read as much as you can.
* Make sure your user environment on Gadi is set up properly to run JEDI applications. Go back and follow the instructions under the heading, "Running JEDI subsystems and applications" on the JEDIAtNCI wiki if you haven't done so already.
* Read the lecture presentation slides for each day before starting on interactive activities. You will most likely go back and forth between the lecture slides and the interactive exercises. Don't feel discouraged if you don't understand the lecture slides fully. Understanding will come slowly over time as you learn more about various aspects of JEDI and the C++ language.

\\\\

## How the online training will run

Most of the communication leading up to and on the day of the tutorial will be through the MS Teams channel, "JEDI" which is under the "Resarch Program" team. Check on MS Teams whether you can see the JEDI channel. If you can't then let me know so that we can add your name on its membership list.  

Here're some guidelines on how we will use MS Teams,
  * On each day of training please leave MS Teams running. Training will be conducted as if every participant is in a same (physical) room. This means there will be some interruptions.
  * During any training session if you have any question or want to discuss something which you think is of general interest please start an MS Teams meeting. This type of meeting could be started after writing a short summary of what you want to discuss so that people can decide whether to join the meeting based on the topic.
  * While reading the lecture slides or attempting tutorial exercises on your own outside of the tutorial sessions Jin will be available. Use `@Jin Lee` to draw my attention or other mini JEDI academy participant who you think will be able to answer your question.

\\\\

## Interactive activity 1

This covers "Monday A: Getting Started with AWS, Singularity, and JEDI"

### Steps 1 and 2

As `jedi-stack`, the software stack for running JEDI applications is already set up on Gadi you can skip Steps 1 and 2.

### Step 3

We will have to make a slight change with this step as the tutorial assumes the code is available on disk. I suggest you do the following,

```
mkdir -p ${TOP_DIR}/academy/jedi/src               # preferably on /g/data
cd ${TOP_DIR}/academy/jedi/src                     # underneath this directory fv3-bundle repo will be cloned
git clone https://github.com/JCSDA/fv3-bundle.git  # clone a bundle
cd ..                                              # we are now on academy/jedi
mkdir build                                        # a build directory that is separate from the source
cd build                                           # we are now in the build directory
ecbuild ../src/fv3-bundle                          # configure build - this is a step before compile/link
                                                   # this step clones repos that fv3-bundle requires, among other things
```

`${TOP_DIR}` is where you would prefer to work in. Make sure the location has a plenty of disk space. An example might be `$TOP_DIR=/g/data/dp9/${USER}`.

After the commands go to the `fv3-bundle` source directory and you should see various repositories that are cloned. Follow the rest of Step 3.

### Steps 4 and 5

Since we use libraries that were built natively we don't have the need to use the JEDI container. So skip these two steps.

### Step 6

You should be able to do this step as it is. One additional step you will have to do is to install the run-time libraries built by `make`. To do this run `ecbuild` with the following commandline option,

```
ecbuild --prefix=$WHERE_YOU_WANT_INSTALL_TO_BE ../src/fv3-bundle
```

where $WHERE_YOU_WANT_INSTALL_TO_BE is the location where you want the libraries to be installed. I suggest,

```
${TOP_DIR}/academy/jedi/install
```

To install the newly built libraries of fv3-bundle use the following command,

```
make install
```

\\\\

= [[span(style=color:#FF0000, **Under Construction!!!!)]]

## Interactive activity 2

This covers "Monday B: Running an Application, Git Flow, and ZenHub"

### Steps 1

In the original tutorial all the scripts, configurations and data files were installed on AWS instances. Unfortunately these are not available and so we will have to manually copy files to run the example applications.

Here we will run an executable built during `Interactive activity 1` (fv3jedi_var.x) using a yaml configuration file (hyb-3dvar_gfs.yaml) that is used in one of the ctest tests. A script to be qsub'ed (run_fv3jedi_var.bash) is provided. All the input files are under `Data/` directory.

Prepare by running the following commands,

```
cd ${TOP_DIR}/academy/jedi/build  # go to the build directory
cd fv3-jedi            # this is where fv3-jedi component was built
cd test                # where ctest tests are
mkdir mytest           # where we will set up our tests
cd mytest              #
cp ../../../bin/fv3jedi_var.x .       # copy one of the executables built
cp ../testinput/hyb-3dvar_gfs.yaml .  # copy a config file
cp -r ../Data .                       # copy all the input data files
cp /home/548/jtl548/academy/public/activity2/step1/scripts/run_fv3jedi_var.bash .  # copy script that runs fv3jedi_var.x
```

Have a look at the yaml configuration file (explanation on yaml is in Lecture Tuesday, Feb 25 - System Configuration) and identify various input files including observations. 

Instead of running `./run.bash hyb-3dvar` as suggested in the Monterey tutorial use the script you copied to launch MPI processes,

```
qsub run_fv3jedi_var.bash
```

The outputs come out in CWD and subdirectories underneath. Browse through some of the output files,

* `hyb-3dvar_gfs.run` and `hyb-3dvar_gfs.run.*` - log output
* `Data/analysis` - analysis

### Steps 2

In the Monterey academy participants used AWS instances where all the software packages were pre-installed. We don't have access to AWS so we will have to do this step differently.

All the Python scripts used in this step are available from the `feature/academy` branch of fv3-jedi. I have copied them so that participants can use them without checking them out. To use the Python scripts do,

```
export PATH=/home/548/jtl548/academy/public/activity2/step2/scripts:${PATH}  # add location of tools to PATH
```
**ToDo.** May need to change location by removing step?

Now use `convergence.py` to plot how cost function changes during inner-loop iteration,

```
convergence.py --help                   # help on commandline options
convergence.py -l hyb-3dvar_gfs.run     # produce convergence plot
```

Use ImageMagick or your favourite graphics viewer to look at the plot. Try plotting other cost functions.



????

And then add the location of the installed libraries to the run-time library search path environment variable,

```
export LD_LIBRARY_PATH=$WHERE_YOU_WANT_INSTALL_TO_BE/lib
```
????

### Steps 4




\\\\

## Help

I recommend that you read `Presentation Slides` given on each day and then attempt `Interactive Activities` listed under the same day. The course at the Academy was 4 days long but this will not be the case when you are doing self-paced learning. Please contact Jin LEE (`jin.lee@bom.gov.au`) when you get stuck. Good luck and may the force be with you!

I will be available for the duration of the tutorial. Use MS Teams.
