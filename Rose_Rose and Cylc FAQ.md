----
```
#!html
<h1 style="text-align: center; color: blue"> Frequently Asked Questions about Rose and Cylc </h1>
```
----

## Committing Suites into Rosie
#### Q: How do I commit a suite A into `rosie` on accessdev?
**A:**  1. Run `rosie create`, you will be prompted an editor for inserting suite information. Type `y` for yes after exit the editor.  You will see message as,

             [INFO] au-aa153: created at svn+ssh://accessdev.nci.org.au/home/access-svn/roses_au_svn/a/a/1/5/3 

             [INFO] au-aa153: local copy created at /home/548/wml548/roses/au-aa153
          2. Copy everything in suite A to suite au-aa153. 

          3. Run `fcm status` to check status of all files and run `fcm add file` to add files you are committing to repository.
          4. Run `fcm commit` to put the suite into svn.
          5. Run `rosie checkout au-aa153` to check out the suite by users.



## Viewing Suites

#### Q: How do I view a list of Rose suites on accessdev?

**A:** Run the command `rosie go`. By default this shows the suites you have checked out. You can also search by username or search with string "au" to show everything.

#### Q: How do I view a list of my running Cylc suites on accessdev?

**A:** Run the command `cylc gsummary`. By default this shows the suites you are running at moment. Click one will pop up a seperate Cylc window for this suite.

## Running Suites
#### Q: How do I validate a suite.rc ?
**A:**When designing/testing a new suite, you often validate the definition file suite.rc to remove any errors before testing jobs on HPC. The best way to validate a progressive suite.rc
is to run the suite in a simulation mode without really sending jobs to super computer, simply use

`rose suite-run -- --mode=simulation`

#### Q: How do I view log files from running a suite?
**A:** Log files are located on Accessdev in $HOME/cylc-run/SUITE/log/ where SUITE is the name of the suite. Alternatively log files can be viewed using the Rose Bush web interface https://accessdev.nci.org.au/rose-bush/

#### Q: I made changes to my suite that is running, how do I load these changes without stopping the suite?
**A:** Run the command `rose suite-run --reload`

#### Q: How do I allow other users to monitor my suite that is running?
**A:** While the suite is running run the command `rose monitor --allow SUITE` where SUITE is the name of the suite. Other users can then monitor this suite by running `rose monitor --user USER SUITE` where USER is the login id of the user who is running the suite.

#### Q: How do I run the model under the totalview debugger
**A:** See [[access/TotalviewCylc]]

## Error Messages
#### Q: Cylc is able to submit jobs to raijin but gets the error message as
Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password).

ERROR: remote command failed 255 

Received signal ERR 

Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password). 

ERROR: remote command failed 255 


**A:** Please check the ssh communication between `raijin`-`raijin`, `raijin`-`accessdev`, `accessdev`-`accessdev`, and `accessdev`-`raijin`.
To check that you need to run on `accessdev`,

`ssh raijin ls` 

the communication is fine if the content of your `raijin` $HOME is printed out. Then try to run 

`ssh raijin cylc` 

If you are asked to input your password, just quit the test and run on `accessdev`, 

`remote-job-submission` 

This will set up Cylc be able to send jobs to `raijin` computing nodes.



#### Q: Rose gives error message
[FAIL] Suite "access_x_vn7.6_4km" may still be running.

[FAIL] Host "localhost" has port-file:

[FAIL]~wml548/.cylc/ports/access_x_vn7.6_4km

[FAIL] Try "rose suite-shutdown access_x_vn7.6_4km" first?"


**A:** Go to ~wml548/.cylc/ports/ and delete access_x_vn7.6_4km on `accessdev` then rerun the `rose suite-run` in /home/548/wml548/roses/access_x_vn7.6_4km.
If this still does not work, apply the following solutions.

#### Q: Rose gives error message "[FAIL] [Errno 16] Device or resource busy: 'log.20140415T053044Z/suite/.nfs0000000000e458190000057e'" when running `rose suite-run`
Note: The solutions here may apply in the general cases when a suite cannot be run or restarted

**A:** This message usually appears 
 * When you have a process like an editor opening one of the log files or job scripts from the particular suite. Closing these processes and re-running `rose suite-run` should work.
 * Try running "rose suite-shutdown" or "cylc control stop $suite" if previous step does not work.
 * Run `ps -ef | grep $suite` and kill the job related to $suite by `kill -9 $JOBNO`.

#### Q: My log files from raijin don't appear on accessdev
**A:** There is a delay in the generation of  STDOUT and STDERR log files created from a PBS job. Event hooks should call the wrapper script `rose task-hook2` instead of `rose task-hook` to ensure log files are pulled back from raijin to accessdev

#### Q: I'm receving an error about not finding the rose or cylc command
**A:** Check to see if you suite.rc file contains the following lines in the initial scripting section
```
module use ~access/modules
module load rose
module load cylc
```
You may also need to check you .bashrc file to see if there are any conflicts with modules there or your environment variable $PATH. 
