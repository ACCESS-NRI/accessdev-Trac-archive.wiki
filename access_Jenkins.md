```
#!div style="max-width: 1000px; margin: 0 auto;"

# Automated Rose Stem Testing with Jenkins

ARCCSS CMS has set up a [Jenkins](https://jenkins-ci.org/) server on the NCI cloud to automatically test changes made to the trunk of the UM (and other models)

You can find the Jenkins server at https://climate-cms.org/jenkins. Note you will need to log in using your NCI credentials in order to see the UM test results.

## What is Jenkins?

Jenkins is an open source continuous integration (CI) tool, used to automatically build a program, run its tests, then report on the test results. We use Jenkins to automatically run the UM's Rose Stem test suite every night, to make sure changes contributed to the model trunk aren't causing the model to break on Raijin. If tests fail then the ACCESS infrastructure admins are notified, they can then identify if this is due to a change breaking or an expected alteration to the model output.

## What tests are run?

Jenkins runs the **nightly** test group every night, and the **weekly** test group every Saturday. At the time of writing the **nightly** test group includes two N98 endgame runs, one with the IO server enabled and one without, as well as the **developer** tests. The **weekly** test group includes all tests currently available at NCI.

```
