# Mini JEDI Academy - June 2020

All the lecture slides and tutorial instructions are in [http://academy.jcsda.org/2020-02/index.html](http://academy.jcsda.org/2020-02/index.html).


## Before the tutorial read

* Read preparation
* Follow the instruction under the heading, "Running JEDI subsystems and applications" to set up the environment to run JEDI.
* Read the lecture presentation slides for each day before starting on interactive activities. Sometimes the link between the lecture slides and the activities are a little tenuous but the slides should give you important background.

\\\\

## Interactive activity - Day1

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
                           # this step clones repos that fv3-bundle requires
```

After the commands go to the `fv3-bundle` source directory and you should see various repositories that are cloned. Follow the rest of Step 3.

### Steps 4 and 5

As we use libraries that are built natively we don't have the need to use the JEDI container. So skip these two steps.

### Step 6

You should be able to do this step as it is.

\\\\

## Interactive activity - Day2

This covers "Monday B: Running an Application, Git Flow, and ZenHub"





## Help

I recommend that you read `Presentation Slides` given on each day and then attempt `Interactive Activities` listed under the same day. The course at the Academy was 4 days long but this will not be the case when you are doing self-paced learning. Please contact Jin LEE (`jin.lee@bom.gov.au`) when you get stuck. Good luck and may the force be with you!

I will be available for the duration of the tutorial. Use MS Teams.
