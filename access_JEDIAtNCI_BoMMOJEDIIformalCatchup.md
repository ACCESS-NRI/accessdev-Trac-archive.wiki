# BoM/MO JEDI informal catchup, 29 May, 2020

Present: Chiara Piccolo, Stefano Migliorini, David Simonin, Peter Steinle, Fiona Smith, Andy Smith, Jin Lee

## Broad outline of NG-OPS and NG-DA - Chiara

* NG-OPS is the name of the project; the actual software will be called JOPA (JEDI Observation Processing <something>)
* After or with PS45 any further development of OPS will freeze
* Timeline,
  * first phase finishing in 2023
    * Aim for like-to-like: implement within JEDI all the processing currently available in OPS (inc 1D-Var)
    * Plan is to implement the software in operations in the first PS after the next HPC upgrade
  * second phase
    * New science will be added
* There's a load of work to do
  * Partners are most welcome to take on part of the work
* Workpackages in NG-DA require significant effort and often are big chunks of work whereas different workpackages in NG-OPS can progress more or less independently of others it's better for BOM to start work on NG-OPS
* Will require concentration of effort and time - e.g. learning JEDI system and C++; Chiara suggested it's more efficient for BOM to devote 1 FTE instead of 2 x 1/2 FTE for a workpackage

## NG-OPS - David

* priority is the global
* Workpackage 1 (WP1) is for the general infrastructure
* WP2 is for processing radiance observations
  * led by Chawn Harlow
* WP3 is for processing AMV's, scatterometer and GPS-RO
  * led by Mary Forsythe
* WP4 is for processing surface observations and products (e.g. GeoCloud ????)
  * led by ????
* [any other workpackages????]
  * led by ????
* Timeline,
  * By Apr 2022 have all the observations types in JEDI
  * By 2023 ????
* UKMO would be more than happy for BOM to take on one or more WP's
* 1DVar (????)
* A general comment on learning C++ by David,
  * it takes about 2 months for a scientist to learn enough JEDI, C++, etc. to be able to participating in code development
  * in UKMO they hold weekly (bi-weekly) meetings where people can raise questions on C++ and JEDI code
  * Initially an external provider of C++ was hired to provide web-based training; face-to-face is better option
  * recommended contacting JEDI core development team before start making code changes
    * JEDI uses specific code design and it's better to find out if your planned code change conforms with JEDI code design
    * need to keep in mind that JEDI is JCSDA code and there are certain constraints
    * however the people in JEDI core development team are C++ experts and so seek help
 
## NG-DA - Stefano

* NG-DA officially started in April
* by the end of this financial year (or next????)
  * Marek Wlasak is aiming to implement UKMO background error model within SABER
    * parameter, horizontal, vertical transforms
    * use ECMWF's TRANS package for spectral transform 
* By Sep, 2023 aim to implement 3DVar within JEDI
  * compare 3DVar-JEDI with 3DVar-UM
* for 4DVar use a linearised model of LFRic
  * finish testing LFRic within JEDI by Sep, 2023
  * STFC to develop automatic differentiator for the TL/Adj of the dynamical part of GungHo
  * use Local Ensemble Tangent Linear Model (LETLM; Craig Bishop and Tim Payne or Mike Cullen????) for physics
* By Sep, 2024 (or 2025????) have 4DVar with LFRic within JEDI ready
  * backup plan is 4DEnVar if 4DVar performance unsatisfactory
  * assumption is that LFRic will be used ENDGAME will retire
* priority is the global but a lot of the work will be applicable to LAM
* not clear strategy for LAM
  * 4DEnvar (favoured by Adndrew) vs. EnKF (favoured by Jonathan)
* Jonathan Flowerdew appointed to head DA Methods
