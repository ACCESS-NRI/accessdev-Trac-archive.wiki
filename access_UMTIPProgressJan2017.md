[[PageOutline]]

= ACCESS UMTIP Dec-Jan 2017 Highlight Reports

== Revision status

[Michael Naughton 09/02/2017] **Work in progress:** This page is currently being updated.  Information below is subject to change.  

Highlight reports for UM Partners activities were requested to be provided.  Here are ACCESS responses for BoM, CSIRO, ARCCSS and NCI contributions, and additional ACCESS-related comments collated from the individual highlight report pages in https://code.metoffice.gov.uk/trac/TI/wiki/TIAG/TAG/highlightReports/0217.

Please advise me if there's any items missed here.

== TIAG: Advisory Group

 * ''[Michael Naughton: updated 10/02/2017]
 * Peter May represented ACCESS in UM Partner Board meetings and discussions.
 * Michael Naughton, Martin Dix and Scott Wales participated in TAG meetings and discussions.
 * BoM hosted CAWCR Workshop and Reanalysis Workshops at start of December, with large number of Australian and overseas UM Partnership participants.
 * Keir Bovis visited BoM from 28 November to 9 December for the Reanalysis and DA Workshops and UMTIP discussions. 
 * Peter May visited Met Office in January for collaboration discussions.
 * Tony Hirst, Oscar Alves and Harry Hendon will attend Wellington GMED meeting in February.
 
== TIAN: Ancillary files software

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TIAN highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TIAN/highlightReports/0217)
 * CSIRO
   * Development towards reading NetCDF Ancillary Files in the UM. Prototype code tested on wider range of input files and further integrated into replanca-rcf_replanca. 

== TIAV: Data processing and visulalisation

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TIAV highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TIAV/highlightReports/0217)

== TICD: Collaboration facilities

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TICD highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TICD/highlightReports/0217)
 * BoM
   * Jin Lee, Martin Dix and Michael Naughton attended November TICD video-conference.
   * Intermittent connectivity problems from Australia and New Zealand were discussed.
   * Use of IP address range white-listing to be expanded at partner sites to allow Trac page viewing without requiring authenticated sign-in is under discussion for BoM. 

== TICT: UM versions and configuration testing

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TICT highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TICT/highlightReports/0217)

== TIDA: Data assimilation

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TIDA highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TIDA/highlightReports/0217)
 * Met Office
   * TIDA videoconference took place in November.
     * Focus of discussion centred on paper outlining scope for the development of an observation capability covering:
       * ODB based monitoring - Have ability to utilise ODB data but need to undertake more work to exploit the capability further.
       * Improving the way we ingest BURF data
       * Improved ODB Infrastructure - ODB-1 to ODB-2 conversion
       * Improved OPS infrastructure 
     * Paper to be presented at next TAG meeting
 * BoM
   * BoM progress to-date can be found [found here](https://code.metoffice.gov.uk/trac/TI/ticket/68)

== TIHP: HPC benchmarking and optimisation

 * ''[Michael Naughton: BoM section updated 10/02/2017]
 * [MOSRS TIHP highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TIHP/highlightReports/0217)
 * BoM
   * Ilia's work
    - Continued work on the OpenMP coverage improvement in the UM and JULES sources; see following tickets:
      - um (15):UM: 1960, 2023, 2370, 2404, 2512, 2516, 2540, 2551, 2595, 2614, 2617, 2620, 2630, 2641, 2683
      - jules: 433
    - Successfully ran 10km PS39 job on NCI Raijin machine (Fujitsu), ported to BoM Terra machine (Cray) using Cray compiler.
 * NCI
  * Ben Evans has completed ACCESS-Opt project Apr-Sep 2016 progress report (to be added)
  * Ben Evans and Rui Yang (?) attended ECMWF HPC Workshop

== TILS: Land surface modelling

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TILS highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TILS/highlightReports/0217)
  * CSIRO
   * The interoperability between CABLE and JULES Land-Surface Schemes (LSSs) was introduced in the [JULES(35)](https://code.metoffice.gov.uk/trac/jules/ticket/35#ticket) and the [UM(264)](https://code.metoffice.gov.uk/trac/um/ticket/264) ticketing, management systems . A staged approach has been adopted to implement the use of CABLE, via coupling to JULES, as an alternative Land-Surface Scheme. The above tickets have been updated to reflect this staged approach. [JULES(393)](https://code.metoffice.gov.uk/trac/jules/ticket/393#ticket) and [UM(2433)](https://code.metoffice.gov.uk/trac/um/ticket/2433#ticket) tickets have been submitted to specifically address the implementation of stage 1. 
   * In addition to the more official, ticketed, development of the CABLE-JULES interoperability, we have also coupled CABLE to the UM via JULES for UM8.5 and UM10.1.  We have a long coupled (atmosphere/ocean) run with UM8.5 now and are reasonably happy with the results. 
   * Ian Harman (CSIRO) has been reviewing our coupling strategy from a science perspective and has suggested some improvements which have been tested in ACCESS1.4 (UM7.3) and will now be ported to versions running with ENDGAME dynamics (UM8.5). 
   * CABLE has been coupled via JULES to the UM10.1 and standard AMIP runs of 10 years completed, although further assessment has not been done. We are currently porting CABLE via JULES to the UM10.5 for intended use in CMIP6 experiments. 
   * Collaborative meetings were held via video conference in [August](https://code.metoffice.gov.uk/trac/TI/wiki/TILS/checkpoints/0816) and [September](https://code.metoffice.gov.uk/trac/TI/wiki/TILS/checkpoints/0916) to update on current status and discuss future direction of project. Agenda, participants, actionable items resulting from these meetings are described in the links.
   * Ian Harman (CSIRO) visiting the Met Office for 1 week during November 2016

== TISD: Suite Design

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TISD highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TISD/highlightReports/0217)
 * Met Office
   * [TISD videoconference took place in October and was well attended.](https://code.metoffice.gov.uk/trac/TI/wiki/TISD/checkPoints/1016)
   * Concerns from partners about improving Global research suite portability and improvements to the handling of STASH are being considered within the Met Office.
   * Availability of key Met Office resource to help coordinate these activities is being reviewed.
   * Met Office model owners continue to provide advice and support over a range of model suite configurations.

== TISU: Small utilities for model diagnosis, monitoring, optimisation 

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TISU highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TISU/highlightReports/0217)

== TIVE: Verification

 * ''f5689c5fa3e8f040c24ab6cdbf9a3a86f2212ad1
 * [MOSRS TIVE highlights link](https://code.metoffice.gov.uk/trac/TI/wiki/TIVE/highlightReports/0217)

== Links

 * [UM Consortium Technical Infrastructure Trac wiki main page](https://code.metoffice.gov.uk/trac/TI)
 * Back to [ACCESS UMTIP main page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/UmPartnersTechnicalInfrastructureProject#)
