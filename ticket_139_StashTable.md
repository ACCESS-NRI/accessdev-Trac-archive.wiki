
## STASH Request Profiles :

| Section | Item | Name | [#DomainProfile Domain Profile] | [#TimeProfile Time Profile] | [#UsageProfile Use] | Package | Included |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 4 | THETA AFTER TIMESTEP | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 10 | SPECIFIC HUMIDITY AFTER TIMESTEP | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 24 | SURFACE TEMPERATURE AFTER TIMESTEP | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 30 | LAND MASK (No halo) (LAND=TRUE) | [#DIAG DIAG] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 31 | FRAC OF SEA ICE IN SEA AFTER TSTEP | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 32 | SEA ICE DEPTH (MEAN OVER ICE)      M | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 33 | OROGRAPHY (/STRAT LOWER BC) | [#DIAG DIAG] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 33 | OROGRAPHY (/STRAT LOWER BC) | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 0 | 211 | CCA WITH ANVIL AFTER TIMESTEP | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 252 | CO2 3D TRACER      MASS MIXING RATIO | [#DALLTH DALLTH] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 0 | 406 | EXNER PRESSURE AT THETA LEVELS | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 0 | 407 | PRESSURE AT RHO LEVELS AFTER TS | [#DALLRH DALLRH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 0 | 407 | PRESSURE AT RHO LEVELS AFTER TS | [#DALLRH DALLRH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 408 | PRESSURE AT THETA LEVELS AFTER TS | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 0 | 408 | PRESSURE AT THETA LEVELS AFTER TS | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 408 | PRESSURE AT THETA LEVELS AFTER TS | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 0 | 409 | SURFACE PRESSURE AFTER TIMESTEP | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 0 | 409 | SURFACE PRESSURE AFTER TIMESTEP | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 0 | 409 | SURFACE PRESSURE AFTER TIMESTEP | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 431 | Dust division 1  mass mixing ratio | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | DUST | Yes |
| 0 | 432 | Dust division 2  mass mixing ratio | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | DUST | Yes |
| 0 | 433 | Dust division 3  mass mixing ratio | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | DUST | Yes |
| 0 | 434 | Dust division 4  mass mixing ratio | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | DUST | Yes |
| 0 | 435 | Dust division 5  mass mixing ratio | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | DUST | Yes |
| 0 | 436 | Dust division 6  mass mixing ratio | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | DUST | Yes |
| 0 | 441 | Seaice surface temperature (cat) (K) | [#DICECAT DICECAT] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 0 | 507 | OPEN SEA SURFACE TEMP AFTER TIMESTEP | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 508 | SEA-ICE SURFACE TEMP AFTER TIMESTEP | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 0 | 509 | SEA ICE ALBEDO AFTER TS | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 201 | NET DOWN SURFACE SW FLUX: SW TS ONLY | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 1 | 201 | NET DOWN SURFACE SW FLUX: SW TS ONLY | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 203 | NET DN SW RAD FLUX:OPEN SEA:SEA MEAN | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 1 | 203 | NET DN SW RAD FLUX:OPEN SEA:SEA MEAN | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 207 | INCOMING SW RAD FLUX (TOA): ALL TSS | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 208 | OUTGOING SW RAD FLUX (TOA) | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 209 | CLEAR-SKY (II) UPWARD SW FLUX (TOA) | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 210 | CLEAR-SKY (II) DOWN SURFACE SW FLUX | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 211 | CLEAR-SKY (II) UP SURFACE SW FLUX | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 223 | LAYER CLOUD WEIGHT FOR MICROPHYSICS | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 235 | TOTAL DOWNWARD SURFACE SW FLUX | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 1 | 235 | TOTAL DOWNWARD SURFACE SW FLUX | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 241 | DROPLET NUMBER CONC * LYR CLOUD WGT | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 1 | 260 | NET DN SW O SEA FLX BLW 690NM:SEA MN | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 2 | 201 | NET DOWN SURFACE LW RAD FLUX | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 203 | NET DN LW RAD FLUX:OPEN SEA:SEA MEAN | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 2 | 203 | NET DN LW RAD FLUX:OPEN SEA:SEA MEAN | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 204 | TOTAL CLOUD AMOUNT IN LW RADIATION | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 205 | OUTGOING LW RAD FLUX (TOA) | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 206 | CLEAR-SKY (II) UPWARD LW FLUX (TOA) | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 2 | 206 | CLEAR-SKY (II) UPWARD LW FLUX (TOA) | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 207 | DOWNWARD LW RAD FLUX: SURFACE | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 208 | CLEAR-SKY (II) DOWN SURFACE LW FLUX | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 2 | 208 | CLEAR-SKY (II) DOWN SURFACE LW FLUX | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 261 | TOTAL CLOUD AMOUNT ON LEVELS | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 284 | SULPHATE OPTICAL DEPTH IN RADIATION | [#DIAGAOT DIAGAOT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 285 | MINERAL DUST OPTICAL DEPTH IN RADN. | [#DIAGAOT DIAGAOT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 300 | AITKEN MODE (SOLUBLE) OPTICAL DEPTH | [#DIAGAOT DIAGAOT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 2 | 301 | ACCUM MODE (SOLUBLE) OPTICAL DEPTH | [#DIAGAOT DIAGAOT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 2 | 302 | COARSE MODE (SOLUBLE) OPTICAL DEPTH | [#DIAGAOT DIAGAOT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 2 | 303 | AITKEN MODE (INSOL) OPTICAL DEPTH | [#DIAGAOT DIAGAOT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 2 | 308 | GRIDBOX LSC Qcl IN RADIATION   KG/KG | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 309 | GRIDBOX LSC Qcf IN RADIATION   KG/KG | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 2 | 422 | DUST OPTICAL DEPTH FROM PROGNOSTIC | [#DIAGAOT DIAGAOT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 60 | RHOKH_MIX | [#DPBLTH DPBLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 64 | DTRDZ_CHARNEY_GRID | [#DPBLTH DPBLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 65 | GRID-LEVEL OF SML INVERSION (kent) | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 66 | Rho * entrainment rate  (we_lim) | [#DPFTS DPFTS] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 67 | Fraction of the timestep (t_frac) | [#DPFTS DPFTS] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 68 | zrzi | [#DPFTS DPFTS] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 69 | GRID-LEVEL OF DSC INVERSION (kent) | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 70 | Rho * entrainment rate dsc | [#DPFTS DPFTS] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 71 | Fraction of the timestep dsc | [#DPFTS DPFTS] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 72 | zrzi dsc | [#DPFTS DPFTS] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 73 | ZHSC  Top of decoupled layer | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 209 | 10 METRE WIND U-COMP | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 210 | 10 METRE WIND V-COMP | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 217 | SURFACE SENSIBLE  HEAT FLUX     W/M2 | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 217 | SURFACE SENSIBLE  HEAT FLUX     W/M2 | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 3 | 217 | SURFACE SENSIBLE  HEAT FLUX     W/M2 | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 223 | SURFACE TOTAL MOISTURE FLUX  KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 224 | WIND MIX EN'GY FL TO SEA:SEA MN W/M2 | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 228 | SFC SH FLX FROM OPEN SEA:SEA MN W/M2 | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 230 | 10 METRE WIND SPEED ON C GRID | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 230 | 10 METRE WIND SPEED ON C GRID | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 230 | 10 METRE WIND SPEED ON C GRID | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 3 | 230 | 10 METRE WIND SPEED ON C GRID | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 232 | EVAP FROM OPEN SEA: SEA MEAN KG/M2/S | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 234 | SURFACE LATENT HEAT FLUX        W/M2 | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 236 | TEMPERATURE AT 1.5M | [#DIAG DIAG] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 236 | TEMPERATURE AT 1.5M | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 3 | 236 | TEMPERATURE AT 1.5M | [#DIAG DIAG] | [#TDAYMAX TDAYMAX] | [#UPD UPD] |  | Yes |
| 3 | 236 | TEMPERATURE AT 1.5M | [#DIAG DIAG] | [#TDAYMIN TDAYMIN] | [#UPD UPD] |  | Yes |
| 3 | 237 | SPECIFIC HUMIDITY  AT 1.5M | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 3 | 237 | SPECIFIC HUMIDITY  AT 1.5M | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 245 | RELATIVE HUMIDITY AT 1.5M | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 3 | 245 | RELATIVE HUMIDITY AT 1.5M | [#DIAG DIAG] | [#TDAYMAX TDAYMAX] | [#UPD UPD] |  | Yes |
| 3 | 245 | RELATIVE HUMIDITY AT 1.5M | [#DIAG DIAG] | [#TDAYMIN TDAYMIN] | [#UPD UPD] |  | Yes |
| 3 | 245 | RELATIVE HUMIDITY AT 1.5M | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 256 | Heat flux through sea ice (W/m2) | [#DICECAT DICECAT] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 256 | Heat flux through sea ice (W/m2) | [#DICECAT DICECAT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 257 | Heat flux in sea ice surface melt | [#DICECAT DICECAT] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 257 | Heat flux in sea ice surface melt | [#DICECAT DICECAT] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 258 | SURFACE SNOWMELT HEAT FLUX      W/M2 | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 261 | GROSS PRIMARY PRODUCTIVITY KG C/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 262 | NET PRIMARY PRODUCTIVITY KG C/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 263 | PLANT RESPIRATION KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 287 | CANOPY EVAPORATION ON TILES | [#DTILE DTILE] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 288 | TRANSPIRATION+SOIL EVP ON TILES | [#DTILE DTILE] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 291 | NET PRIMARY PRODUCTIVITY ON PFTS | [#DPFTS DPFTS] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 293 | SOIL RESPIRATION           KG C/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 296 | EVAP FROM SOIL SURF : RATE   KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 297 | EVAP FROM CANOPY : RATE      KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 298 | SUBLIM. SURFACE (GBM) : RATE KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 317 | SURFACE TILE FRACTIONS | [#DTILE DTILE] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 321 | CANOPY WATER ON TILES          KG/M2 | [#DTILE DTILE] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 331 | SUBLIMATION MOISTURE FLUX ON TILES | [#DTILE DTILE] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 332 | TOA OUTGOING LW RAD AFTER B.LAYER | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 353 | SUBLIM. SEAICE:SEA MEAN RATE KG/M2/S | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 353 | SUBLIM. SEAICE:SEA MEAN RATE KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 392 | X-COMP OF MEAN SEA SURF STRESS N/M2 | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 394 | Y-COMP OF MEAN SEA SURF STRESS N/M2 | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 395 | FRACTION OF LAND | [#DIAG DIAG] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 460 | X-COMP SURFACE BL STRESS | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 461 | Y-COMP SURFACE BL STRESS | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 3 | 462 | STOMATAL CONDUCTANCE ON PFTS (M/S) | [#DPFTS DPFTS] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 465 | FRICTION VELOCITY | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 473 | TURBULENT KINETIC ENERGY | [#DPBLTH DPBLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 3 | 509 | Seaice sublimation (cats)  (kg/m2/s) | [#DICECAT DICECAT] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 510 | Net surf seaice ht flux (cats)(W/m2) | [#DICECAT DICECAT] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 3 | 531 | LW UP OVER ICE, WEIGHTED(aggr)(W/m2) | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 4 | 203 | LARGE SCALE RAINFALL RATE    KG/M2/S | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 4 | 203 | LARGE SCALE RAINFALL RATE    KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 4 | 204 | LARGE SCALE SNOWFALL RATE    KG/M2/S | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 4 | 204 | LARGE SCALE SNOWFALL RATE    KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 4 | 205 | CLOUD LIQUID WATER AFTER LS PRECIP | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 4 | 222 | RAINFALL RATE OUT OF MODEL LEVELS | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 4 | 223 | SNOWFALL RATE OUT OF MODEL LEVELS | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 4 | 247 | RIMING RATE CRY kg/kg/s | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 4 | 248 | RIMING RATE AGG kg/kg/s | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 4 | 253 | MELTING RATE CRY  kg/kg/s | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 4 | 254 | MELTING RATE AGG  kg/kg/s | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 4 | 257 | RAIN AUTOCONV RATE  kg/kg/s | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 4 | 258 | RAIN ACCRETION RATE  kg/kg/s | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 5 | 205 | CONVECTIVE RAINFALL RATE     KG/M2/S | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 5 | 205 | CONVECTIVE RAINFALL RATE     KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 206 | CONVECTIVE SNOWFALL RATE     KG/M2/S | [#DIAG DIAG] | [#TCOUPMN TCOUPMN] | [#UPCOUP UPCOUP] |  | Yes |
| 5 | 206 | CONVECTIVE SNOWFALL RATE     KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 214 | TOTAL RAINFALL RATE: LS+CONV KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 215 | TOTAL SNOWFALL RATE: LS+CONV KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 216 | TOTAL PRECIPITATION RATE     KG/M2/S | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 5 | 216 | TOTAL PRECIPITATION RATE     KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 218 | LOWEST CONV CLOUD BASE LEVEL NO. | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 5 | 219 | LOWEST CONV CLOUD TOP LEVEL NO. | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 5 | 227 | NOMINAL 3D CONVECTIVE RAINFALL RATE | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 5 | 228 | NOMINAL 3D CONVECTIVE SNOWFALL RATE | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 5 | 231 | CAPE TIMESCALE (DEEP)              S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 232 | INDICATOR REDUCED CAPE TIMESCALE | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 250 | UPDRAUGHT MASS FLUX (Pa/s) | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 251 | DOWNDRAUGHT MASS FLUX (PA/S) | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 269 | DEEP CONVECTION INDICATOR | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 5 | 270 | SHALLOW CONVECTION INDICATOR | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 23 | SNOW MASS AFTER HYDROLOGY      KG/M2 | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 202 | LAND SNOW MELT HEAT FLUX        W/M2 | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 208 | SOIL MOISTURE CONTENT | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 209 | CANOPY WATER CONTENT | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 223 | SOIL MOISTURE CONTENT IN A LAYER | [#DSOIL DSOIL] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 8 | 223 | SOIL MOISTURE CONTENT IN A LAYER | [#DSOIL DSOIL] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 225 | DEEP SOIL TEMP. AFTER HYDROLOGY DEGK | [#DSOIL DSOIL] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 229 | UNFROZEN SOIL MOISTURE FRACTION | [#DSOIL DSOIL] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 8 | 229 | UNFROZEN SOIL MOISTURE FRACTION | [#DSOIL DSOIL] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 230 | FROZEN SOIL MOISTURE FRACTION | [#DSOIL DSOIL] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 8 | 230 | FROZEN SOIL MOISTURE FRACTION | [#DSOIL DSOIL] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 231 | LAND SNOW MELT RATE          KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 233 | CANOPY THROUGHFALL RATE      KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 234 | SURFACE RUNOFF RATE          KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 235 | SUB-SURFACE RUNOFF RATE      KG/M2/S | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 236 | SNOW AMOUNT ON TILES           KG/M2 | [#DTILE DTILE] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 237 | SNOW MELT RATE ON TILES      KG/M2/S | [#DTILE DTILE] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 8 | 242 | CH4 WETLAND FLUX(FOR UKCA) UG C/M2/S | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 15 | 101 | H OF THETA MODEL LEVS FROM SEA LEVEL | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 15 | 218 | PV on model theta levels | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 16 | 222 | PRESSURE AT MEAN SEA LEVEL | [#DIAG DIAG] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 16 | 222 | PRESSURE AT MEAN SEA LEVEL | [#DIAG DIAG] | [#TDAYM TDAYM] | [#UPD UPD] |  | Yes |
| 17 | 220 | PM10 CONCENTRATION | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 17 | 221 | PM2.5 CONCENTRATION | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 17 | 257 | TOTAL DUST CONC (microg/m3) | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 26 | 4 | RIVER OUTFLOW       KG/M2/S | [#DIAG DIAG] | [#T3HR T3HR] | [#UPCOUP UPCOUP] |  | Yes |
| 30 | 201 | U COMPNT OF WIND ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 202 | V COMPNT OF WIND ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 203 | W COMPNT OF WIND ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 204 | TEMPERATURE ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 205 | SPECIFIC HUMIDITY ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 206 | RELATIVE HUMIDITY ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 207 | GEOPOTENTIAL HEIGHT ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 208 | OMEGA ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 215 | UQ ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 225 | VQ ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#T6HDMPM T6HDMPM] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 294 | TEMPERATURE ON P LEV/T GRID | [#PLEV19 PLEV19] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 295 | SPECIFIC HUMIDITY ON P LEV/T GRID | [#PLEV19 PLEV19] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 296 | RELATIVE HUMIDITY ON P LEV/T GRID | [#PLEV19 PLEV19] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 297 | GEOPOTENTIAL HEIGHT ON P LEV/T GRID | [#PLEV19 PLEV19] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 298 | OMEGA ON P LEV/T GRID | [#PLEV19 PLEV19] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 301 | HEAVYSIDE FN ON P LEV/UV GRID | [#PLEV19 PLEV19] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 304 | HEAVYSIDE FN ON P LEV/T GRID | [#PLEV19 PLEV19] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 403 | TOTAL COLUMN DRY MASS  RHO GRID | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 404 | TOTAL COLUMN WET MASS  RHO GRID | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 405 | TOTAL COLUMN QCL  RHO GRID | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 406 | TOTAL COLUMN QCF  RHO GRID | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 428 | dry mass col int u*q  per unit area | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 429 | dry mass col int v*q  per unit area | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 30 | 453 | Height at Tropopause Level | [#DIAG DIAG] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 30 | 461 | TOTAL COLUMN Q (WATER VAPOUR PATH) | [#DIAG DIAG] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 34 | 71 | DMS MASS MIXING RATIO AFTER TIMESTEP | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 72 | SO2 MASS MIXING RATIO AFTER TIMESTEP | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 73 | H2SO4 MASS MIXING RATIO AFTER TSTEP | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 101 | NUCLEATION MODE (SOLUBLE) NUMBER | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 102 | NUCLEATION MODE (SOLUBLE) H2SO4 MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 103 | AITKEN MODE (SOLUBLE) NUMBER | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 104 | AITKEN MODE (SOLUBLE) H2SO4 MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 105 | AITKEN MODE (SOLUBLE) BC MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 106 | AITKEN MODE (SOLUBLE) OC MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 107 | ACCUMULATION MODE (SOLUBLE) NUMBER | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 108 | ACCUMULATION MODE (SOL) H2SO4 MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 109 | ACCUMULATION MODE (SOL) BC MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 110 | ACCUMULATION MODE (SOL) OC MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 111 | ACCUMULATION MODE (SOL) SEA SALT MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 113 | COARSE MODE (SOLUBLE) NUMBER | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 114 | COARSE MODE (SOLUBLE) H2SO4 MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 115 | COARSE MODE (SOLUBLE) BC MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 116 | COARSE MODE (SOLUBLE) OC MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 117 | COARSE MODE (SOLUBLE) SEA SALT MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 119 | AITKEN MODE (INSOLUBLE) NUMBER | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 120 | AITKEN MODE (INSOLUBLE) BC MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 121 | AITKEN MODE (INSOLUBLE) OC MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 34 | 126 | NUCLEATION MODE (SOLUBLE) OC  MMR | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] | UKCA diagnostics | Yes |
| 38 | 401 | DRY PARTICLE DIAMETER NUCLEATION-SOL | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 38 | 402 | DRY PARTICLE DIAMETER AITKEN-SOL | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 38 | 403 | DRY PARTICLE DIAMETER ACCUMULATN-SOL | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 38 | 404 | DRY PARTICLE DIAMETER COARSE-SOL | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 38 | 405 | DRY PARTICLE DIAMETER AITKEN-INS | [#DALLTH DALLTH] | [#TALLTS TALLTS] | [#UPUKCA UPUKCA] | UKCA Coupling Macro | Yes |
| 38 | 437 | CN  NUMBER CONCENTRATION | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 38 | 440 | CCN NO. CONCENTRN. (ACC+COR+AIT>35r) | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 38 | 441 | CD NUMBER CONCENTRATION | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |
| 50 | 63 | AIR MASS DIAGNOSTIC (WHOLE ATMOS) | [#DALLTH DALLTH] | [#TDMPMN TDMPMN] | [#UPMEAN UPMEAN] |  | Yes |





## Domain Profiles : [=#DomainProfile]

| [[span(id=ProfileName, class=wikianchor, title=#ProfileName, Profile Name)]] | Levels | Area | Masking | Meaning | Weighting | Time Series Domains | Included |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [[span(id=DALLRH, class=wikianchor, title=#DALLRH, DALLRH)]] | Model rho levels. Contiguous range. From 1 to 85. | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=DALLTH, class=wikianchor, title=#DALLTH, DALLTH)]] | Model theta levels. Contiguous range. From 1 to 85. | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=DIAG, class=wikianchor, title=#DIAG, DIAG)]] | Single level | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=DIAGAOT, class=wikianchor, title=#DIAGAOT, DIAGAOT)]] | Single level | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=DICECAT, class=wikianchor, title=#DICECAT, DICECAT)]] | Single level. Sea ice categories ( 1, 2, 3, 4, 5 ) | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=DPBLTH, class=wikianchor, title=#DPBLTH, DPBLTH)]] | Model theta levels. Contiguous range. From 1 to 50. | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=DPFTS, class=wikianchor, title=#DPFTS, DPFTS)]] | Single level. Land and Vegetation Surface Types ( 1, 2, 3, 4, 5 ) | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=DSOIL, class=wikianchor, title=#DSOIL, DSOIL)]] | Deep soil levels. Contiguous range. From 1 to 4. | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=DTILE, class=wikianchor, title=#DTILE, DTILE)]] | Single level. Land and Vegetation Surface Types ( 1, 2, 3, 4, 5, 6, 7, 8, 9 ) | Global | All points | None | None | No Time Series Domains | Yes |
| [[span(id=PLEV19, class=wikianchor, title=#PLEV19, PLEV19)]] | Pressure levels : 1000.000, 925.000, 850.000, 700.000, 600.000, 500.000, 400.000, 300.000, 250.000, 200.000, 150.000, 100.000, 70.000, 50.000, 30.000, 20.000, 10.000, 5.0, 1.0 | Global | All points | None | None | No Time Series Domains | Yes |





## Time Profiles : [=#TimeProfile]

| [[span(id=ProfileName, class=wikianchor, title=#ProfileName, Profile Name)]] | Type | Output intervals | Sampling | Processing period | Processing period Start | Included |
| --- | --- | --- | --- | --- | --- | --- |
| [[span(id=T3HR, class=wikianchor, title=#T3HR, T3HR)]] | Replace | Regular output times (timesteps). Start # 8. End -1. Frequency = 9. | -- | -- | -- | Yes |
| [[span(id=T6HDMPM, class=wikianchor, title=#T6HDMPM, T6HDMPM)]] | Time mean. | Regular output times (dump periods). Start # 1. End -1. Frequency = 1. | 6 hours | 1 dump periods | 0 dump periods | Yes |
| [[span(id=TALLTS, class=wikianchor, title=#TALLTS, TALLTS)]] | Replace | Regular output times (timesteps). Start # 1. End -1. Frequency = 1. | -- | -- | -- | Yes |
| [[span(id=TCOUPMN, class=wikianchor, title=#TCOUPMN, TCOUPMN)]] | Time mean. | Regular output times (hours). Start # 3. End -1. Frequency = 3. | 1 timesteps | 3 hours | 0 hours | Yes |
| [[span(id=TDAYM, class=wikianchor, title=#TDAYM, TDAYM)]] | Time mean. | Regular output times (days). Start # 1. End -1. Frequency = 1. | 1 timesteps | 1 days | 0 days | Yes |
| [[span(id=TDAYMAX, class=wikianchor, title=#TDAYMAX, TDAYMAX)]] | Maximum | Regular output times (days). Start # 1. End -1. Frequency = 1. | 1 timesteps | 1 days | 0 days | Yes |
| [[span(id=TDAYMIN, class=wikianchor, title=#TDAYMIN, TDAYMIN)]] | Minimum | Regular output times (days). Start # 1. End -1. Frequency = 1. | 1 timesteps | 1 days | 0 days | Yes |
| [[span(id=TDMPMN, class=wikianchor, title=#TDMPMN, TDMPMN)]] | Time mean. | Regular output times (dump periods). Start # 1. End -1. Frequency = 1. | 1 timesteps | 1 dump periods | 0 dump periods | Yes |





## Usage Profiles : [=#UsageProfile]

| [[span(id=ProfileName, class=wikianchor, title=#ProfileName, Profile Name)]] | Output Destination | TAG/Stream name | File / Base Name | Reinitialisation | Packing              | Reserved Headers | Included |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [[span(id=UPA, class=wikianchor, title=#UPA, UPA)]] | Write to output stream | File ID # pp0 | $DATAM/${RUNID}a.pa%C | Periodic reinitialisation in Days. Start 0. End # -1. Step 30. | New Climate packing  | 0                | No       |
| [[span(id=UPC, class=wikianchor, title=#UPC, UPC)]] | Write to output stream | File ID # pp2 | $DATAM/${RUNID}a.pc%C | Periodic reinitialisation in Days. Start 0. End # -1. Step 90. | New Climate packing  | 32000            | No       |
| [[span(id=UPCOUP, class=wikianchor, title=#UPCOUP, UPCOUP)]] | Dump store with user specified tag | Tag = 10 | None | -- | --                   | --               | Yes      |
| [[span(id=UPD, class=wikianchor, title=#UPD, UPD)]] | Write to output stream | File ID # pp3 | $DATAM/${RUNID}a.pd%C | Periodic reinitialisation in Days. Start 0. End # -1. Step 30. | New Climate packing  | 16000            | Yes      |
| [[span(id=UPD, class=wikianchor, title=#UPD, UPD)]] | Write to output stream | File ID # pp3 | $DATAM/${RUNID}a.pd%C | Periodic reinitialisation in Days. Start 0. End # -1. Step 30. | New Climate packing  | 16000            | Yes      |
| [[span(id=UPF, class=wikianchor, title=#UPF, UPF)]] | Write to output stream | File ID # pp5 | $DATAM/${RUNID}a.pf%C | Periodic reinitialisation in Days. Start 0. End # -1. Step 90. | New Climate packing  | 0                | No       |
| [[span(id=UPMEAN, class=wikianchor, title=#UPMEAN, UPMEAN)]] | Dump store with climate mean tag | Tag = 15 | None | -- | --                   | --               | Yes      |
| [[span(id=UPUKCA, class=wikianchor, title=#UPUKCA, UPUKCA)]] | Secondary dump store with user tag | Tag = 98 | None | -- | --                   | --               | Yes      |

----
