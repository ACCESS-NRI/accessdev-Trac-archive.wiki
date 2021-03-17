----
```
#!html
<h1 style="text-align: center; color: blue"> Rainfields3 data archive on Gadi </h1>
```
----
[[PageOutline]]
 = Rainfields3 Archive
Gary used to collect and archive Rainfields3 data on NCI to be used for things such as verification. I (Shaun) have taken this over. There are currently rainfields3 data sitting on disk at NCI from 2016 through to (approximately) present. 
 - I update these data once per month, usually at the start of the month.​
 - These data are located here on Gadi:​ ` /g/data/dp9/slc548/Rainfields3_Data​ `
 - Currently 1.1Tb on my /data allocation!​

Proposed archival policy for these observations:​
 - Retain the last ~12 months on disk​
 - Move all older data onto MDSS​
 - I have written some scripts to zip up the data and move to MDSS​
  - Zip up all observations for a given day (30 minute rainfall accums, so 48 files per day).​
  - Move them to `slc548/Rainfields3_Data` on MDSS.​
  - Remove the data from the dp9 data disk.

= Scripts to process the Rainfields3 data
[Copy](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/gsd_RF3_Scripts#) of Gary's wiki from Logan describing his scripts to process the rainfields data.
