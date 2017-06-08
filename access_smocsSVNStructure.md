The Layout of the SMOCS svn Repository

SMOCS
 --> bin
        --> job_pool.sh   -  bash script to run a pool of jobs
 --> data
        --> APS_names.json  - field name dictionary for BoM names
 --> doc
 --> python
        --> Collect
              --> * run_mpi_smocs.py
                  * UM_ScanConcat.py
                  * UM_ScanFile.py
                  * UM_ScanTest.py
                  * UM_DecumDir.py
                  * UM_ScanDir.py
                  * UM_scanSingleTime.py
        --> Harvest
              --> * accumExtrema.py
                  * cf_smocs_models_term.py
                  * compareAccums.py
                  * plot_spinup.py
                  * audit_fields.py
                  * coll_health_series.py
                  * genTimeAccum.py
                  * sanityCheck.py
                  * audit_files.py
                  * compAccumVar.py
                  * plot_health.py 
        --> SMOCS
              --> * binTables.py
                  * Classes.py
                  * Collect.py 
                  * Harvest.py 
                  * __init__.py 
                  * Utils.py
 --> scripts
        --> * collect_smocs_data.sh
            * run_smocs_collect.sh
            * smocs_collect_bom_mpi.sh
            * redo_smocs_collect.sh
            * run_special_collect.sh
            * smocs_collect_rose_dir.sh
            * run_collect_expt.sh
            * run_subdom_smocs.sh
            * test_smocs.sh
            * run_dev_ts_collect.sh
            * run_ts_smocs_collect.sh
 --> tools
        --> bodoView.py
