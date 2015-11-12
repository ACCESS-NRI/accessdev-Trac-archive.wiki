= Running GA6 configurations with Rose

 * NCI is a supported site for Met Office GA6 runs after UM10.3
 * GA6 documentation available at GA:wiki:GADocumentation/GA6.0

== 1. Register with ACCESS & Met Office Repository

  * ACCESS - https://my.nci.org.au/mancini/project/access/join
  * Met Office - Email access_help@nf.nci.org.au

== 2. Log on to accessdev server

 * SSH Agent wiki:Guides/SSH
 * GPG Agent wiki:Guides/GPG

== 3. Check out a rose job

 * `rosie go`
  * Experiment list
 * Copy job
  * Metadata
  * Job editor
 * Set job site to `nci_raijin`
  * Disable post-processing
  * Set decomposition

== 4. Submit the job

 * Cylc
  * Pausing and restarting
