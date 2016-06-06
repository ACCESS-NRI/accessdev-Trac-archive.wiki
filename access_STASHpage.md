STASH and NWP

Planned usage in the rose/cylc era:

Originally I intended to translate the umui NWP STASH (which was relatively common across all model suites) to the rose-app.conf format using a simple python translation script with as few changes as possible. This was to be followed by another script which extracts all user labelled stash requests and their associated profiles out of the UM suite (a copy of u-aa670) saving the extracted namelist blocks in a file in the opt subdirectory.
The last part of the process was to inject the translated BoM stash into the stripped-down rose-app.conf file correcting for duplicate profiles, changes in the hash-based names etc.

In the process I discovered all sorts of interesting quirks which required extra processing to solve and the conversion/translation script now does a few extra changes to improve the layout of the output for our current plans (e.g. removal of the 4v fields, changes to frequency of output, additional fields, removal of some fields etc)

The rose/cylc version of stash has some improvements over the old umui version but also adds some frustrating complications.

Naming the profiles and stash requests with a hash code based on the content is good for finding changes, conflicts etc but it is a nightmare to use:
 * the profile name is not part of the hashing process but it is the profile name which is used by the stash requests. This means that there is no solid link between the profiles and the associated profiles - you need to be able to search for the specified name in the differently named profile namelist blocks. 
