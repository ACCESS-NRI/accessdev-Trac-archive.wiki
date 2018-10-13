Purpose: try to apply high pass filter to the atmospheric variables


1. on raijin: concatenate


   cdo cat /g/data1/ua8/JRA55-do/v1-3/${var}*.nc ${var}.1958-2018.07092018.nc


2. break into  nx * ny blocks

   cdo selindexbox,$xS,$xE,$yS,$yE $ifile ${ofile}.nc


3. move outputs to ruby and apply filtering then break into each year

;=====high pass=====

    opt   = 0

    ihp   = 1

    sigma = 1.

    nWgt  = 2 * 100 * pNum + 1

    fca   = 1./(pNum*365*7)      ; start freq 7 years 3 hourly data

    fcb   = 1./(pNum*365*5/12)   ; last freq 5 months 3 hourly data

    wgt = filwgts_lanczos (nWgt, ihp, fca, -999, sigma)

;=====band pass=====


4. add on climatology data.




