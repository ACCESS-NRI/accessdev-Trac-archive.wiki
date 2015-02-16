[[PageOutline]]

# Meeting Notes: ACCESS Technical Infrastructure Working Group

**MON 03-Feb-2015 6CONF2**

**Attendees**: Michael Naughton, Martin Dix, Peter Steinle, Chris Tingwell, Scott Wales, Fabrizio Baordo, Paul Gregory, Jim Fraser, Jin Lee, Wenming Lu

**Video**: 

**Apologies**: 


## 1. Rose and Cylc

### `Rose/Cylc` upgrades
   * Cylc6 installation on `accessdev` (Martin).
   * Rose 10-2014 installation on `accessdev` (Martin).
   * Cylc6 installed on `twister` (Xiao).
   * Rose 10-2014 installation on `accesdev` (**Action: Xiao, Arn**).
   * Testing the new `Rose/Cylc` installation on `accessdev`: Wenming could not submit job to `raijin` from `accessdevtest`; 

     Martin tested few suites without any problems. The installation will roll over to `accessdev`. 

     wiki to illustrate how to choose `Cylc5/6`
   * Rosebud default value for the content display (Jin & Wenming)


### BoM Rosebush web server
   * No update.  To follow up with Arnold (**Action: Xiao & Robin**).

### Suite design & Executables Working Groups
   * No updates; Xiao to report in the next meeting
   * These are separate groups to handle those issues; only report to this meeting with no deep discussion.
   * Xiao is in charge of the APS Suite Design Working Group.
   * Asri & Xiao are in charge of the APS Exectuables Working Group.
   * Currently focussing on passing APS2 suites to BNOC.
   * Subject to further discussion, longer term scope may include climate suites, research suites, common working practice etc.
   * Non-NWP aspects currently covered by TIWG (i.e. this group)

## 2. UM

### UM shared repository
   * Group registration took place in Feb 2015 (Note: registration works with `Firefox` not `IE`) (Mike and others).
   * Mirror of UM shared repository to be on `ngamai` (Asri).
   * Rosestem in the shared repository; first task um vn10 (Martin & Scott)
### UM Related Issues
   * prebuild (Martin?).
   * Coupled model bilding to be done.
   * Removing UM non-sensible warning messages (Mike & Ilia, 2016?)

## 3. NCI

### Switch off `accesscollab`
 * Only two users left on `accesscollab`. Contact the two users and proceed to shutdown (**Action: Scott & Ben**). 

### `/apps` tools on `accessdev`
   * `/apps` available on `accessdev`; to align with `/apps` on `raijin` (Scott?).
   * Standard module commands work, eg., module av, module load (Robin).
   * Switch to align `accessdev` modules practices with `raijin` and BoM.

### IT security
 *  No updates.

### Tester account
 * Mostly done, more testing to expose limitations is needed by access.admin members (Robin).

### Trac wiki to `accessdev`
 * One porting test has been done to prove it is feasible (Scott).
 * Attachments also need to be copied (Martin).
 * Simple mechanism for addition of outside users required (Mike). 
 * Changeover timing and steps to be actioned (**Action: Scott & Wenming**).

### RDSI 
 * NCI /g/data1 RDSI filesystems.
 * Ben Hu has assembled collections metadata.
 * Operational ACCESS NWP current data being copied daily (Tan Le).
 * Ben Hu has moved some historical ACCESS NWP data; no one available at this time to complete task.
 * Metadata collecting still underway.
 * Management processes including licensing, ownership, permissions: work in progress by ISS/EIM.
 
## 4. Training and Documentation

### Hilary Oliver BoM visit
 * Hilary has produced [attachment:HilaryOliver-TripReport-BoM-Oct2014-Final.docx report] on his BoM visit (Mike).

### Next Rose/Cylc Training Workshop
 * Next Rose/Cylc Training Workshop is planned to be in Mar 2015, aligned with next ACCESS Model Evaluation Workshop (Mike).  
 * Aiming to set up standard ACCESS Training Course for this.

### Access Bulletin
 * This is needed! (Robin).
 * Shared repository, CWSLab, etc. would be good to notify users about (Martin). 

## 5. Other Issues

### BoM HPC Tender
 * Tender has closed; evaluation is in progress (Robin).

### NeCTAR CWSLab
 * NeCTAR CWSLab project is wrapping up by end of 2014. Likely extension to "NeCTAR 2" project for 1H2015 (Martin, Mike).

## 6. Next Meeting

 * Tuesday 3 Feb 2015, 9E Conference Room.

## 7. Links

 * Back to [ACCESS Technical Infrastructure Working Group main page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/AccessTechnicalInfrastructureWorking#)
  
