## User Guide

This instruction guides users through the journey how to use on *Gadi* the module of ***nci_admin*** to check general information and settings for a project, top users and overview of a project, and the information about an individual user.



==== Load Module nci_admin
You must load the correct module to be able to run any of the following commands to get corresponding information,
```
module purge
module use /projects/access/modules/
module load bom_envs/python_3.7.5
module load nci_admin/3.0.0
```
Note: The version jumps to 3.0.0 from 1.0.0  to denote that this version of ***nci_admin*** is Python3 ready.



==== Check Individual User
This is to check the detailed information about a particular user,
```
nci_admin.py -p dp9 -u wml548
```

Here is the output,
```
Wenming_Lu
wenming.lu@bom.gov.au
wml548

dp9
/g/data/ usage  #    2424G  share 1.08%
/g/data/ iUsage #       0M  share 0.77%
mdss     usage  #    3856G  share 0.22%
```

By default, the script uses the current date to produce the latest information for the user. If aiming for a particular date, an extra argument is needed,
```
nci_admin.py -p dp9 -u wml548 -d 20200401
```

If you are a guest user, those commands are,
```
nci_admin.py -p dp9 -u wml548 -c guest
nci_admin.py -p dp9 -u wml548 -c guest -d 20200401
```

Note:
 * NCI only updates the usage once a day. Therefore, any changes will not be reflected in real time. Users have to come back the second day to get the details after changes.
 * Uers may get an error if the report for the date input does not exist. This applies to all commands in the later part of the guide.
 * NCI only updates ***mdss*** report for *dp9* quarterly (It is in talk whether a monthly report could be issued).
 * Users will get an error message if not a member of *dp9* or specifying wrong category of the user, i.e., using *-c guest* when being a core member and not using *-c guest* when actually a guest member.



==== General Project Information
To check the general information of a project,
```
nci_admin.py -p dp9 -r 1  
```    
The output is,
```        
### Project: dp9
massdata Grant=1700T Usage=1189T(69%) Avail= 510T iGrant=  82M iUsage=   0M( 0%) iAvail=  82M
gdata1a  Grant= 220T Usage= 175T(79%) Avail=  44T iGrant=  45M iUsage=  26M(58%) iAvail=  18M
```
The total granted quota on disk and inode of ***mdss*** and ***/g/data/*** are displayed along with the usages. Please note that due to technical reasons, it is not possible to present the information for ***mdss*** inode usage. 

If you are aiming for a particular date, then likewise,
```
nci_admin.py -p dp9 -r 1 -d 20200401
```
However, please be noted that the report may not be available for the date and an error message will pop up.



==== List Top Users
To check top 10 users on ***mdss*** tape drive of *dp9*,
```
nci_admin.py -p dp9 -r 2a 
```
with output as,
```
hhz548    198T
ttl548    162T
ycx548    132T
cit548    115T
zhl548    111T
cnf599     73T
sjr548     72T
mxk548     61T
jrf548     43T
zxs548     37T
```

To check top 10 users on ***/g/data/*** disk of *dp9* (output omitted),
```
nci_admin.py -p dp9 -r 2b
```

To check top 10 users on ***/g/data/*** inode of *dp9* (output omitted),
```
nci_admin.py -p dp9 -r 2c
```

Similarly, if you are interested in top users for any particular date, an extra argument is needed,
```
nci_admin.py -p dp9 -r 2a -d 20200401 
nci_admin.py -p dp9 -r 2b -d 20200401
nci_admin.py -p dp9 -r 2c -d 20200401
```



==== Check Current Project Setting
This is to check the current settings for the project,
```
nci_admin.py -p dp9 -r 3   
```
The settings are,
```          
### General Setting for dp9
Max Individual Share of mdss Tape = 10% (170T)
Max Individual Share of /g/data Disk = 15% (33T)
Max Individual Share of /g/data inode = 15% (6.75M)
Emergency Level of mdss Tape Usage = 90%
Emergency Level of /g/data Disk Usage = 85%
Emergency Level of /g/data inode Usage = 85%
Emergency mdss Big User Threshold = 50T
Emergency /g/data Disk Big User Threshold = 5T
Emergency /g/data inode Big User Threshold = 2M
Guest /g/data/dp9 Usage <= 500G
Guest /g/data/dp9 inode <= 1M
Guest dp9 mdss Usage = 0T
```
The detailed explanation of those items,
 * Max Individual Share of mdss Tape = 10% (170T): for core users
 * Max Individual Share of /g/data Disk = 15% (33T): for core users
 * Max Individual Share of /g/data inode = 15% (6.75M): for core users
 * Emergency Level of mdss Tape Usage = 90%: trigger for sending auto notice to users by email
 * Emergency Level of /g/data Disk Usage = 85%: trigger for sending auto notice to users by email
 * Emergency Level of /g/data inode Usage = 85%: trigger for sending auto notice to users by email
 * Emergency mdss Big User Threshold = 50T: users with equal or higher usage will be notified by email at emergency
 * Emergency /g/data Disk Big User Threshold = 5T: users with equal or higher usage will be notified by email at emergency
 * Emergency /g/data inode Big User Threshold = 2M: users with equal or higher usage will be notified by email at emergency
 * Guest /g/data/dp9 Usage <= 500G: guest users can use up to 500G on ***/g/data/dp9***
 * Guest /g/data/dp9 inode <= 1M: guest users can have up to 1M files on ***/g/data/dp9***
 * Guest dp9 mdss Usage = 0T: guest users should not use ***mdss*** tape drive of *dp9*



==== Produce Usage Overview
To get an overview of usage on ***/g/data/*** and ***mdss***, 
```
nci_admin.py -p dp9 -r 4
```
will do the job. This command produces the total ***/g/data/*** disk usage and inode usage, and ***mdss*** tape usage by all *dp9* core users, followed by a table with four columns,
 * 1^st^: User NCI ID
 * 2^nd^: User's ***/g/data/*** disk usage (this column is used to order users in the table)
 * 3^rd^: User's ***/g/data/*** inode usage
 * 4^th^: User's ***mdss* tape usage

Here is a sample output,
```
### Core User Info for dp9
Total /g/data/dp9 Core Usage = 171T
Total /g/data/dp9 Core inode = 25M
Total dp9 mdss Core Usage = 1131T

  USER   GDATA_DISK      GDATA_INODE     MDSS TAPE
jtl548   64422.0G          5362K          32933G
cnf599   31641.6G           256K          75300G
hhz548   18432.0G          1627K         202931G
fs5892   12108.5G            88K           8271G
ycx548   9431.8G           3527K         136102G
mxk548   7017.0G            732K          62479G
vvk548   4340.0G           1415K            247G
iib548   4066.0G           2763K           2307G
cit548   3878.0G            130K         118411G
glr548   2608.0G           1404K           1529G
wml548   2424.0G            344K           3856G
xds548   2183.0G            186K          15527G
jrf548   1994.0G            333K          44995G
sjr548   1731.5G           1610K          74139G
yxm548   1694.0G            147K          13575G
slc548   1690.0G            133K           6682G
ixd548   1134.9G            491K           2182G
as2291   1050.3G            311K            631G
mjn548   1007.0G           3317K              0G
chs548   800.0G              23K          33640G
zxs548   392.0G             821K          38162G
mjw548   357.0G              22K              0G
zhl548   342.0G             160K         113898G
ttl548   166.4G             343K         166576G
hqz548   151.0G               0K             98G
sss548    65.2G               5K              0G
pjs548    22.7G              35K           4154G
jfl548     0.0G               0K              0G
```

To get an overview for core users for a specific date,
```
nci_admin.py -p dp9 -r 4 -d 20200401
```

Similarly, to get an overview for guest users for the current date and a specific date,
```
nci_admin.py -p dp9 -r 4 -c guest
nci_admin.py -p dp9 -r 4 -c guest -d 20200401
```


===== END OF THE GUIDE
