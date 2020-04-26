= Manage your dp9 disk and inode storage

This wiki is about the disk space management policy and procedure for resources available for BoM *dp9* project on NCI platforms, i.e. how to manage individual usage on disk and inode in *dp9*.

These procedures are managed by the *dp9* resource manager and Wenming Lu is currently taking up this role.




## dp9 in General

*dp9* is a resource project on NCI platforms for NWP members of BoM Earth System Modelling program for research and development work.

*dp9* has been allocated storage space on ***/scratch***, ***/g/data***, and ***mdss*** (tape drive), as well as CPU resources not covered by this wiki.

### Resources

 * ***/g/scratch/dp9*** on *gadi* has very large amount of disk and inodes space, but it has limited lifetime, with a 6 months data deletion policy.
 * ***/g/data/dp9*** has total disk space of [[span(style=color: #FF0000, 220T )]] and [[span(style=color: #FF0000, 45 Million inodes )]]; ***/g/data/dp9*** is accessible from *accessdev* as well as *gadi*.
 * *dp9* has on mdss tape drive total of [[span(style=color: #FF0000, 1700T )]] and [[span(style=color: #FF0000, 82.1 Million inodes )]].
 * Particular ACCESS NWP projects also make use of specific project storage, such as the RDS national research archive for nationally significant ACCESS NWP development and operational systems.  These resources are not covered in this document.

### Users

 * There are total of 52 users in *dp9*.
 * Core *dp9* users are the members of Atmospheric Modelling and Data Assimilation teams, and Ilia Bermous, Zhihong Li, Tan Le, Milton Woods and Wenming Lu from the Modelling Systems Team.
 * All other BOM users, external users and former ESM team members are guest users of *dp9*.




## Resource Management Policy

### Principle
 * Requests to users to do disk management tasks should be kept to minimum level.
 * The management system should be automated, preemptive and proactive.
 * The policy is subject to changes as resources of *dp9* change.


  
### Click for 
[Policy: dp9 Resource Management](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/bomnwpscience/wenminglu/nci_dp9_user_guide2/policy#)





## Check and Manage Your dp9 Usage
[User Guide](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/bomnwpscience/wenminglu/nci_dp9_user_guide2/user_guide#)

[Administrator Guide](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/bomnwpscience/wenminglu/nci_dp9_user_guide2/admin_guide#)
