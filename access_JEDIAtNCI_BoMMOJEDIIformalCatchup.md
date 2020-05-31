# BoM/MO JEDI informal catchup, 29 May, 2020

Present: Chiara Piccolo, Stefano Migliorini, David Simonin, Peter Steinle, Fiona Smith, Andy Smith, Jin Lee

## Broad outline of NG-OPS and NG-DA - Chiara

* NG-OPS is the name of the project; the actual software will be called JOPA (JEDI Observation Processing <something>)
* After or with PS45 any further development of OPS will freeze
* Timeline,
  * first phase finishing in 2023
    * Aim for like-for-like: implement within JEDI all the processing currently available in OPS (inc 1D-Var)
    * Plan is to implement the software in operations in the first PS after the next HPC upgrade
  * second phase
    * New science will be added
* There's a load of work to do
  * Partners are most welcome to take on part of the work
  * Workpackages in NG-DA require significant effort and often are big chunks of work that are hard to tackle in parallel whereas different workpackages in NG-OPS can progress more or less independently of others; so it's better for BOM to work on NG-OPS
* Will require concentration of effort and time - e.g. learning JEDI system and C++; Chiara suggested that for each workpackage it's more efficient for BOM to devote 1 FTE instead of 2 x 1/2 FTE

## NG-OPS - David

* Priority is the global
* Workpackage 1 (WP1) is for the general infrastructure
* WP2 is for processing radiance observations
  * led by Chawn Harlow
* WP3 is for processing AMV's, scatterometer and GPS-RO
  * led by Mary Forsythe
* WP4 is for processing surface observations and products (i.e. GeoCloud; ????any others????)
  * led by ????
* [any other workpackages????]
  * led by ????
* Timeline,
  * By Apr 2022 have all the observation types in JEDI
  * By 2023 ????
* UKMO would be more than happy for BOM to take on one or more WP's
* 1DVar (????)
* General comments on learning C++ and code development within JEDI,
  * it takes about 2 months for a scientist to learn enough JEDI, C++, etc. to be able to participate in code development
  * in UKMO they hold weekly or bi-weekly (????) meetings where people can raise questions on C++ and JEDI code
  * Initially an external provider was hired to provide web-based C++ training; face-to-face is a better option
  * recommended contacting JEDI core development team before start making code changes
    * JEDI uses specific code design and it's better to find out if your planned code change conforms with their design
    * need to keep in mind that JEDI is JCSDA code and there are certain constraints
    * however the people in JEDI core development team are C++ experts and so seek their help
 
## NG-DA - Stefano

* NG-DA officially started in April
* By the end of this financial year (or next????) Marek Wlasak is aiming to implement UKMO background error covariance model within SABER
  * parameter, horizontal and vertical transforms
  * use ECMWF's TRANS package for spectral transform as BUMP doesn't use spectral transform
* By Sep, 2023 (????is this date right????) aim to implement 3DVar within JEDI
  * compare 3DVar-JEDI with 3DVar-UM
* for 4DVar use a linearised version of LFRic
  * finish testing linearised LFRic within JEDI by Sep, 2023
  * STFC to develop automatic differentiator for the TL/Adj of the dynamical core of GungHo
  * use Local Ensemble Tangent Linear Model (LETLM; Craig Bishop and Tim Payne or Mike Cullen????) for physics
* By Sep, 2024 (or 2025????) have 4DVar with a linearised LFRic ready within JEDI 
  * backup plan is 4DEnVar if 4DVar performance unsatisfactory
  * assumption is that LFRic will be used and ENDGAME will retire
* Priority is the global but a lot of the work will be applicable to LAM
  * however, at the moment UKMO is not clear about the strategy for LAM
    * 2 options: 4DEnvar (favoured by Adndrew) vs. EnKF (favoured by Jonathan)
* Jonathan Flowerdew appointed to head DA Methods
