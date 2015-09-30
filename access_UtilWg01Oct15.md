```
#!html
<h1  style="text-align: center; color: green">APS Utilities Development, Maintenance and Documentation</h1>
```
----

[[PageOutline]]
[Back to ACCESS Wiki front page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access#)

[Bureau (ngamai) utilities portal ](http://ngamai04.bom.gov.au:8011/APS1/wiki/APSUtilsWG)

# Minutes for 1st October 2015 

  ## RECOMMENDATION
    - Documentation of all scripts have a Future Developments section or sub-page
    - If there are definite timelines or due dates (as opposed to "would be nice") there should be a ticket

  ## bufr_split
     - Waiting for Met Office to create project under MOSRS utils

  ## Satellite Monitoring
     - Ticket yet to be created (Jin on rec leave so no reviewing this week)

  ## Archiving
     - Script can wait for a while yet (Important but not needed in the next 2-3 weeks)
     - Naming convention of files should be driven by OpENDAP requirements
     - Initially can include a quick hack to make G3 match other APS3 systems
     - One script should allow for
         um2netcdf for use under OpENDAP at NCI, and
         um2grb2 for use by ISS/BNOC for VisualWeather and MARS-op
     - Two scripts one for grid files and one for ODB2
     - Future (potential issues)
         - speed of conversion (can we do away with packing of UM files)
         - will other optimizations of um2grb2 be required?
     - **ALL OF THIS TO BE INCLUDED IN TICKET FOR THE DEVELOPMENT OF THIS SUITE**
         - best to have as a sub-page to the ticket as can then be editted
         - Unsure who should dothis, but the 3 main people involved appear to be Xiao, Tan and Wenming
     - Do not need to pursue development of Les Logan legacy script.
  

----------------------------------------------------------------------------------------------------------------

  ## Tickets with keyword 'UtilsWG'

    ### Active last month
      [[TicketQuery(format=table,keywords=~UtilsWG, modified=2015-09-01..,order=priority)]]

      [From OPS @ Met Office](https://code.metoffice.gov.uk/trac/ops/query?status!=closed&keywords=~UtilsWG&modified=2015-09-01..2015-10-01&col=id&col=summary&col=status&col=type&col=milestone&col=severity&order=priority)

      [From Utils @ Met Office](https://code.metoffice.gov.uk/trac/utils/query?status!=closed&keywords=~UtilsWG&modified=2015-09-01..2015-10-01&col=id&col=summary&col=status&col=type&col=milestone&col=severity&order=priority)

    ### Open
      [[TicketQuery(format=table,keywords=~UtilsWG, modified=..2015-10-01, status!=closed,order=priority)]]

      [From OPS @ Met Office](https://code.metoffice.gov.uk/trac/ops/query?status!=closed&keywords=~UtilsWG&modified=..2015-10-01&col=id&col=summary&col=status&col=type&col=milestone&col=severity&order=priority)

      [From Utils @ Met Office](https://code.metoffice.gov.uk/trac/utils/query?status!=closed&keywords=~UtilsWG&modified=..2015-10-01&col=id&col=summary&col=status&col=type&col=milestone&col=severity&order=priority)

# Links
