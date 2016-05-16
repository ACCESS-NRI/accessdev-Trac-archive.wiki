```
#!html
<h1  style="text-align: center; color: green">APS Utilities Development, Maintenance and Documentation</h1>
```
----

[[PageOutline]]
[Back to ACCESS Wiki front page](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access#)


[Bureau (ngamai) utilities portal ](http://ngamai04.bom.gov.au:8011/APS1/wiki/APSUtilsWG)

# Minutes for 17th May 2016 
People: Tomasz, Chris, Susan, Robin, Nathan, Wenming, Tan

Apologies: Lawrie




1. Tan's update
 * obstat is under test; Since Xiao is busy working on porting, Susan to provide some G3 odb2 data for testing 
 * archival: works fine for model output; further work/test to be done for odb data




2. Lawrie's update
 * STASH: global one is bit straightforward and to be done this week; move to regional after that




3. Wenming's update
 * nwp_plot module 0.0.9 is under test; works woth G2 and R2, C2 to be tested; user instruction to be done after test
 * move from matplotlib 1.2.1 to 1.4.3 (need module six) to fix the background transparency bug




4. Nathan's query
 * Nathan is working on checking metadata of some cilmate data and needs CF_compliant_check tool (CF: [conventions for Climate and Forecast metadata](http://cfconventions.org/));
   Tan to provide Nathan the location of the tool on raijin; this issue will be fixed in aps3




5. Related issue
 * Please be aware that on raijin, there are two main modules: 
  ```
    /apps/Modules/modulefiles : send request to help@nf.nci.org.au
    /projects/access/modules : send request to access_help@nf.nci.org.au
 ```
  Please check two modules thoroughly before making request
