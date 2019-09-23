[[PageOutline]]

= Summary of BoM contributions to the UM Partnership Technical Infrastructure Collaboration Project

== Revision status

 * [Michael Naughton 24/09/2019] '''Initial page for Jun-Sep 2019 BoM UMTIP contributions for Sep-2019 TAG and UMPB meetings.

This is a summary page of BoM UMTIP progress for the 2019-20 year. 
 
## BoM 2019-2020 contributions

=== TIAG: TAG Advisory Group (and other management contributions)

 * [MOSRS TIAG link](https://code.metoffice.gov.uk/trac/TI/wiki/TIAG)
  * Michael Naughton, Peter May
    * Peter May and Michael Naughton attended Jun 2019 UM Users Workshop, including UM Partner Board and TAG meetings.
      * [[https://bom365.sharepoint.com/sites/rc/Travel/TravelInternational/SubmittedReports/Forms/Overseas%20Visit%20Program.aspx Trip reports] available internally in the Bureau:  [PM report](https://bom365.sharepoint.com/:b:/r/sites/rc/Travel/TravelInternational/SubmittedReports/OVP%20366%20GM%20STS%20UM%20Partnership%20Board%20Exeter_June%202019.pdf?csf=1), [MN report](https://bom365.sharepoint.com/:w:/r/sites/rc/Travel/TravelInternational/SubmittedReports/OVP408_Naughton_UK_Jun2019_trip_report.docx?d=w3012b4adc16a402daaed311327a33cdf&csf=1)
 
 
=== Primary work packages

=== TIAN: Stabilising and re-engineering ancillary file system

 * [MOSRS TIAN link](https://code.metoffice.gov.uk/trac/TI/wiki/TIAN)
 * [Sep-2019 highlight report](https://code.metoffice.gov.uk/trac/TI/wiki/TIAN/highlightReports/0919)
  * Wenming Lu
   * Jamie and Wenming working on ANTS.save for climatology data into AncilFile format
   * Wenming's ANTS visit in Met Office June 2019
   * Evaluation of KMA's IAE
   * Installation of ants/0.10.0 on raijin 
 
=== TICT: UM Configuration Testing and system refresh 

 * [MOSRS TICT link](https://code.metoffice.gov.uk/trac/TI/wiki/TICT)
 * [Sep-2019 highlight report](https://code.metoffice.gov.uk/trac/TI/wiki/TICT/highlightReports/0819)
   * Ilia Bermous
    * Numerous changes in the UM sources using vn11.3 were implemented in June under the following 8 tickets: 4996-5001, 5005, 5053.
    * As the format of Fortran lines were updated in UM11.4, all implemented changes were manually "transferred" to the latest UM11.4 version.
    * At this stage changes made under tickets 4996, 5000 and 5053 have been included in UM11.5 trunk version. Tickets 4997, 4998, 4999, 5005 are still being finalised; progress in reviewing these tickets was very slow.
    * Found and investigated a bug introduced by the development made under ticket 4107, information has been passed to the ticket developer.
    * Detected a umdp3_checker script bug reported under ticket 5030. 
   * Michael Naughhton
    * Circulated information on FAB development proposal, discussed with BoM and NIWA colleagues, provided feedback to Rich.
    * Reviewed KMA and NCWRWF TICT work proposals. 
    * Other BoM TICT work on fcm build scripts and rose-stem not yet commenced; still planned for next couple of months (Milton Woods, Ilia Bermous).     
 
=== TIDA: Data Assimilation and observations capability 

 * [MOSRS TIDA link](https://code.metoffice.gov.uk/trac/TI/wiki/TIDA)
 * [Sep-2019 highlight report](https://code.metoffice.gov.uk/trac/TI/wiki/TIDA/highlightReports/0819)
  * Andy Smith
   * 20 varpy tickets closed. Changes include:
    * Numerous bug fixes
    * Support added to use new wave_number column instead of reading from external files (for PS43+)
    * More consistent plot labelling
    * Filtering to use report_status if ops_report_flags not available or corrupted
    * Some support added for combination plots
    * Plot legend now auto-rescales when many subgroups plotted
    * Some code refactoring to improve modularity, code reuse and generic nature of the processing
   * New module written to interface with ODB files (existing code uses a legacy method that is deprecated). Also handles missing data better.
   * Rose stem runtime for obsmon reduced from approx. 1 hour to 20 minutes by redesigning and improving tests
   * A monitoring rota has been set up in the DA team to check obsmon outputs for operational global model data on a daily basis. The system has proven to be a valuable resource and also in regional model testing.
 * [Sep-2019 checkpoint meeting](https://code.metoffice.gov.uk/trac/TI/wiki/TIDA/obsCapability/checkPoints/0919)

=== TISD: Suite Development and Design 

 * [MOSRS TISD link](https://code.metoffice.gov.uk/trac/TI/wiki/TISD)
 * [Sep-2019 highlight report](https://code.metoffice.gov.uk/trac/TI/wiki/TISD/highlightReports/0819)
  * Fiona Smith and Yi Xiao
   * Operational suites (YX & Team):
     * G3 (using rose/cylc; PS39 with PS40-like DA, additional development in Post Processing and Observation Extraction) is now operational.
     * Gridded OCF (IMPROVER style) cylc suite become operational late August. 
     * Effort now to get C3 and TC3 operational by the end of the year if possible. Much work ongoing to port to the operational realm on the supercomputer and further development in Post processing and product generation.
   * Research trial suites:
     * Nothing to report at the moment. FS planning to start work on porting PS43 imminently - have set milestone for BoM/MO collaboration for end of year
   * Evaluation Suites:
     * Jin Lee, Vinod Kumar, Andy Smith, Milton Woods - have been working on development of a Conda environment at NCI, and have got the GES working using this environment.
   * TIDS:
     * FS has been working with Adam Maycock on getting DA repository up and running for use by partners. Still need to review working practices. Have put in place various summary tables of tickets (by repository; by partner etc).
     * FS has also been testing new summary tables put in place by Steve Oxley for OPS and VAR - aim to make tickets with partner interest more clearly accessible 
     * FS has been talking to Adam and Steve Oxley about notification mechanisms for trunk commits on DA repository. Work still ongoing
     * FS has been working with Amy Doherty on testing the new JASMIN group workspace for sharing evaluation suite results. Planning to test upload of some results from BoM this week.
 * [Sep-2019 checkpoint meeting](https://code.metoffice.gov.uk/trac/TI/wiki/TISD/checkPoints/0919)

=== TIRS: Rose & Cylc Development

 * [Github cylc-admin (TIRS) link](https://cylc.github.io/cylc-admin)
  * BoM report
   * Martin Ryan has been working with Cylc-8 development team on Cylc-8 Graph View.  
   * Robust is involved with Cylc-8 developers, has provided "user stories" examples of security cases to be considered in Cylc-8 design.

=== TING: Next-Generation Modelling Systems

 * [MOSRS TING link](https://code.metoffice.gov.uk/trac/TI/wiki/TING)
 * [Sep-2019 highlight report](https://code.metoffice.gov.uk/trac/TI/wiki/TING/highlightReports/0819)
  * Joerg Henrichs
    * Working on PSyclone aspects of LFRic
      * PSyclone development; ROMS PSyclone proof-of-concept development prototype; Autotuning.
      * 1-month visit to STFC Daresbury and UM User Workshop.
      * Presentations given at Met Office and BoM. 
 * [checkpoint meetings](https://code.metoffice.gov.uk/trac/TI/wiki/TING#Checkpointmeetings)
   * [Jun-2019 checkpoint meeting](https://code.metoffice.gov.uk/trac/TI/wiki/TING/checkpoints/0619)
   * [Oct-2019 checkpoint meeting](https://code.metoffice.gov.uk/trac/TI/wiki/TING/checkpoints/0619) 

=== Additional work packages

=== TIPP: IMPROVER -- NWP probabilistic post-processing and supporting verification

 * [MOSRS TIPP link](https://code.metoffice.gov.uk/trac/TI/wiki/TIPP)
   * Tom Gale
     * 1-year secondment to Met Office Improver Team, commenced Jul-2019.
 
## Links

 * Back to [ACCESS UMTIP main page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/UmPartnersTechnicalInfrastructureProject#)
