**Procedure of updating bias update code**

Before I can put in the changes related to my commandline arguments there are a few changes that Vinod made on his local copy. I've put Vinod's changes first followed by my changes. The steps I've followed to put Vinod changes are:

1. Check out a working copy to, 

   raijin3:/home/548/jtl548/da/sat_da/aps2/scripts/shell/r51_bias_correction/scripts 


2. I have an updated copy of LaunchBiasCorrection.ksh called 'LaunchBiasCorrection.au-aa094.ksh' under: 

   raijin3:/home/548/jtl548/da/sat_da/aps2/scripts/shell/bias_correction/scripts/LaunchBiasCorrection.au-aa094.ksh 


   This is copied to my working dir (raijin3:/home/548/jtl548/da/sat_da/aps2/scripts/shell/r51_bias_correction)

3. Vinod's local copy on Ngamai, Ngamai:/g/sc/home/vinodk/public/bias_correction/scripts was copied to Raijin

4. Did recursive diff between Vinod's and mine and put diff into my working copy
   a. code changes associated with renaming of mtsat to mtsatclr
   b. use of a single coefficient update script, CalculateBiasCoeffs.ksh (called by launch script) and associated change

My changes involve replacing hard-wired values with values supplied from an input file. 
