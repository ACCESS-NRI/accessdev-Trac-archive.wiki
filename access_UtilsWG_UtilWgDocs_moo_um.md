## moo user guide

```
Usage: moo <sub-command> [options] [arguments]

sub-commands can be,

   help      Some help message
   mkset     Create a directory
   get       Retrieve data
   put       Archive data

options can be,
   -c=umpp, --local-file-format=umpp     Convert to pp file format during archiving
   -f, --force                           Force action

arguments can be,
   None if sub-command=help 
   Name of directory to create if sub-command=mkset
   Source files/directory and target files/directory if sub-command=get
   Source files/directory and target files/directory if sub-command=put
```
