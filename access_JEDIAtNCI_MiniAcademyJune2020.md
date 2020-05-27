# Mini JEDI Academy - June 2020

All the lecture slides and tutorial instructions are in [http://academy.jcsda.org/2020-02/index.html](http://academy.jcsda.org/2020-02/index.html).


## Preparing for the tutorial

* Go to the official JEDI academy held at Monterey (http://academy.jcsda.org/2020-02/index.html). Follow the link, "Preparation and Resources" and read as much as you can.
* Make sure your user environment on Gadi is set up properly to run JEDI applications. Go back and follow the instructions under the heading, "Running JEDI subsystems and applications" on the JEDIAtNCI wiki if you haven't done so already.
* Read the lecture presentation slides for each day before starting on interactive activities. Sometimes the link between the lecture slides and the activities may seem a little tenuous but the slides should give you important background information. Don't feel discouraged if you don't understand the lecture slides fully. Understanding will come slowly later as you learn more about various aspects of JEDI and the C++ language.

\\\\

## How the online training will run

Most of the communication leading up to and on the day of the tutorial will be through MS Teams channel, JEDI. Check on MS Teams whether you can see the JEDI channel. If you can't then let me know so that we can add your name on its membership list.  

Here's a few guidelines on how we will use MS Teams,
  * While reading the lecture slides or attempting tutorial exercises on your own if you want to discuss something and if you think it is of general interest please start an MS Teams meeting. This type of meeting could be started after writing a short summary of what you want to discuss so that people can decide whether to join the meeting based on the topic. A meeting like this can help others [????]
  * On the day of the training please leave MS Teams running. Training will be conducted as if every participant is in the same (physical) room. This means there will be some interruptions.

\\\\

## Interactive activity 1

This covers "Monday A: Getting Started with AWS, Singularity, and JEDI"

### Steps 1 and 2

As `jedi-stack`, the software stack for running JEDI applications is already set up on Gadi you can skip Steps 1 and 2.

### Step 3

We will have to make a slight change with this step as the tutorial assumes the code is available on disk. I suggest you do the following,

```
mkdir -p academy/jedi/src  # preferably on /g/data
cd academy/jedi/src        # underneath this directory fv3-bundle repo will be cloned
git clone https://github.com/JCSDA/fv3-bundle.git  # clone a bundle
cd ..                      # we are now on academy/jedi
mkdir build                # a build directory that is separate from the source
cd build                   # we are now in the build directory
ecbuild ../src/fv3-bundle  # configure build - this is a step before compile/link
                           # this step clones repos that fv3-bundle requires, among other things
```

After the commands go to the `fv3-bundle` source directory and you should see various repositories that are cloned. Follow the rest of Step 3.

### Steps 4 and 5

As we use libraries that were built natively we don't have the need to use the JEDI container. So skip these two steps.

### Step 6

You should be able to do this step as it is. One additional step you will have to do is to install the run-time libraries built by `make`. To do this run `ecbuild` with the following commandline option,

```
ecbuild --prefix=$WHERE_YOU_WANT_INSTALL_TO_BE ../src/fv3-bundle
```

where $WHERE_YOU_WANT_INSTALL_TO_BE is the location where you want the libraries to be installed. I suggest,

```
academy/jedi/install
```

To install the newly built libraries of fv3-bundle use the following command,

```
make install
```

\\\\

## Interactive activity 2

This covers "Monday B: Running an Application, Git Flow, and ZenHub"

### Steps 1

In the original tutorial all the scripts, configurations and data files were installed on AWS instances. Unfortunately these are not available and so we will have to manually copy files to run the example applications. Prepare by running the following commands,

```
cd academy/jedi/build  # go to the build directory
cd fv3-jedi            # this is where fv3-jedi component was built
cd test                # where ctest tests are
mkdir mytest           # where we will set up our tests
cd mytest              #
cp ../../../bin/fv3jedi_var.x .       # copy one of the executables built
cp ../testinput/hyb-3dvar_gfs.yaml .  # copy a config file
cp -r ../Data .                       # copy all the input data files
cp /home/548/jtl548/academy/public/activity2/scripts/run_fv3jedi_var.bash .  # copy script that runs fv3jedi_var.x
```

With the executable, config and data files ready instead of running `./run.bash hyb-3dvar` as suggested in the tutorial use the script you copied to launch MPI processes,

```
qsub run_fv3jedi_var.bash
```

????Then follow the rest of Step 1 noting that the outputs come out in the CWD.

To produce diagnostic plots????

????
One additional complication is that in the original academy participants used AWS instances to run non-parallel and MPI processes. Gadi is different and so we will have to launch MPI processes differently. Try running an execu  

And then add the location of the installed libraries to the run-time library search path environment variable,

```
export LD_LIBRARY_PATH=$WHERE_YOU_WANT_INSTALL_TO_BE/lib
```
????

### Steps 2


\\\\

## Help

I recommend that you read `Presentation Slides` given on each day and then attempt `Interactive Activities` listed under the same day. The course at the Academy was 4 days long but this will not be the case when you are doing self-paced learning. Please contact Jin LEE (`jin.lee@bom.gov.au`) when you get stuck. Good luck and may the force be with you!

I will be available for the duration of the tutorial. Use MS Teams.
