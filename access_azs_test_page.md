


#   AZS TEST PAGE
[[PageOutline]]









-----
## access ge links

  * APS2 ACCESS-GE Master Table  (ngamai)
  * [ APS2 ACCESS_GE Portal](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G) (ngamai)
    * [agreps Suite Documentation Page](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Suites_Documentation) (ngamai)
    * [ACCESS-GE Master Table ](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Master_Table) (ngamai) 




## APS Build Documentation Links

  * [APS2 Build Documentation Page ](https://accessdev.nci.org.au/trac/wiki/access/APS2_Build_Documentation) (nci)
   * [Access NWP Build Documentation (old) ](https://accessdev.nci.org.au/trac/wiki/access/Access_NWP_Build_Procedures) (nci)
   * [https://accessdev.nci.org.au/trac/wiki/access/AGREPS-GE1_Build_Documentation](https://accessdev.nci.org.au/trac/wiki/access/AGREPS-GE1_Build_Documentation) Agreps-GE 1 Build Documentation ] (nci)




## azs UKD Links

  * UKD page (nci) https://accessdev.nci.org.au/trac/wiki/access/UKD





## BNOC guidelines for handover of development suites to operations


* [BNOC guidelines for handover of development suites to operations](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Handover_Documentation) APS2 Agreps G Handover Documentation (ngamai)
    * REF FROM http://ngamai04.bom.gov.au:8011/APS1/wiki/WG20150402 (ngamai)
     * refer to word doc http://ngamai04.bom.gov.au:8011/APS1/attachment/wiki/WG20150402/BNOChandover_guidelines.docx (ngamai)

    * Initial Revision (1) [http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Handover_Documentation?version=1](http://ngamai04.bom.gov.au:8011/APS1/wiki/APS2_Agreps_G_Handover_Documentation?version=1) ( also known as Revision Zero ).


```


(Copied from Word Document)  

BNOC guidelines for handover of development suites to operations

 This document sets out what is expected to be received when
 BNOC is handed a development suite for implementation as an operational system.


Documentation 
•	Summary of suite and documents provided
•	Summary list of suite components, including programs, 
            categories of scripts, categories of files
•	How to obtain Code, including code for compilation, 
               build scripts and run scripts
•	How to build Executables
•	How to obtain input files, including control files, 
           component files, namelist,  environment and basis files.
•	How to obtain input data files
•	List of names of all input and output files for each executable and script,
         with content details, including sample of metadata and details
         of fields and levels if not included in metadata
•	List of computer resources used by the suite components,
        including memory, elapsed time, cores/nodes, disk space
•	List of significant suite science changes, including references
           to science papers, internal and external websites
                  (for inclusion in Ops Bulletin)
•	List of expected changes in suite output, including surface fluxes,
               ?what else should be explicitly mentioned?
•	Set of verification results, including skill scores, 
                verification against sonde(?), rainval, ?other?
•	List of STASH changes, including fields output, 
                 number of bits used to encode fields, ?other?
•	List of reference data files and locations to be used for 
                  comparison with the suite during testing
•	List of lead development staff contacts for each aspect of the suite.
•	Description of testing, code and script checking 
         (no CAWCR directory references), validation of changes,
            including comparisons with current operational suite components

Code and Data
•	Repository location(s) (SVN or Git)
•	How to extract the source codes, scripts and control files
               from the tagged/numbered repository
o	SCS and UM specific
o	Get BASIS file from repo
o	Location of CAWCR used SCS ENVFILE
•	Description of directory structure if not embedded in extract process
•	List of dependencies not included in suite handover, eg libraries,
        including version and source code location if applicable
•	Description of ancillary data files and their management, including creation,
        specifications, update frequency
•	List of new environment variables
•	List of new libraries, ancillary files, programs, scripts, ?other?
•	Recommended and alternate run configurations, eg number of nodes, decomposition
•	Rerun recommendations, eg change timestep

Executables
•	Self-contained build scripts
•	Location of CAWCR compiled executables
           to allow test runs of these in BNOC suite

Datasets
•	Start files to initiate the first warm run
```
-----
# LINKS 
 * [ACCESS TRAC WIKI MAIN PAGE (nci)](https://accessdev.nci.org.au/trac/wiki/access)


 * [NWP-WG Trac Wiki Main (ngamai)](http://ngamai04.bom.gov.au:8011/APS1)


 * [UM Source browser (old access-svn um repository)](https://access-svn.nci.org.au/trac/um/browser)













= =
-----
