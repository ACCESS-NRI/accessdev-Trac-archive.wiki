```
#!div style="max-width: 800px; margin: 0 auto;color: red;"
[[PageOutline]]
# **Analysis of GA6** 
```
```
#!div style="max-width: 800px; margin: 0 auto;"
[[PageOutline]]
[{
#!html
<h1 style="color: blue; font-size: 90%">(Abhik Santra, Christian Jakob, Hongyan Zhu, Harry Hendon, Matthew Wheeler and Jing-Jia Luo)</h1>
```

In this section, the standard diagnostics are applied to GA6 output to identify the model biases in simulating the tropical climate during DJF and JJA seasons.

**Experimental Design**
|=**Model**=|=**Resolution\\(grid points)**=|=**Vertical\\Resolution**=|=**Start Date**=|=**SST &\\Sea ice**=|=**Period**=|
| --- | --- | --- | --- | --- | --- |
|UM8.6|=N96\\(192x145)=|=85 levels=|=1 September\\1995=|=Observed monthly\\(AMIP)=|1996-2010\\(15 years)|
|UM8.6|=N216\\(432x325)=|=85 levels=|                                   |=Observed monthly\\(AMIP)=|1996-2010\\(15 years)|

**Observed Dataset**

The following dataset are used to evaluate the performance of the model and to identify the model biases.
|=**Dataset**=|=**Variables**=|=**Horizontal Resolution**=|=**Vertical\\Resolution**=|=**Period**=|
| --- | --- | --- | --- | --- |
|=GPCP=|=Rainfall=|=1 degree x 1 degree=|# -|=1997-2010=|
|=AVHRR=|=Outgoing Longwave\\Radiation (TOA)=|=2.5 degree x 2.5 degree=|# -|=1996-2010=|
|=ERA-interim\\(ERAI)=|=u,v,T,q,relative humidity=|=T255(~80 km)=|=60 levels=|=1996-2010=|

**Level 1 Diagnostics**

1) __Seasonal Mean Precipitation__

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/Precip.Mean.Obs.Model.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/Precip.Mean.Obs.Model.Bias.JJA.png)

2) __Seasonal Mean Outgoing Longwave Radiation at TOA__

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/OLR.Mean.Obs.Model.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/OLR.Mean.Obs.Model.Bias.JJA.png)

3) __Seasonal Mean Zonal Wind at 850 hPa __

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/U850.Mean.Obs.Model.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/U850.Mean.Obs.Model.Bias.JJA.png)

4) __Seasonal Mean Zonal Wind at 200 hPa __

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/U200.Mean.Obs.Model.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/U200.Mean.Obs.Model.Bias.JJA.png)

5) __Seasonal Mean Velocity Potential and Divergent Wind at 200 hPa __

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/VeloPot.Divwind200.Mean.Obs.Model.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/VeloPot.Divwind200.Mean.Obs.Model.Bias.JJA.png)

6) __Seasonal Mean Zonal Wind Profile __

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/Uwind.Mean.Obs.Model.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/Uwind.Mean.Obs.Model.Bias.JJA.png)

7) __Seasonal Mean Temperature Profile __

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/TK.Mean.Obs.Models.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/TK.Mean.Obs.Models.Bias.JJA.png)

8) __Seasonal Mean Specific Humidity Profile __

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/SpHum.Mean.Obs.Model.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/SpHum.Mean.Obs.Model.Bias.JJA.png)

9) __Seasonal Mean Relative Humidity Profile __

[DJF](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/RelHum.Mean.Obs.Model.Bias.DJF.png)
[JJA](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/wiki/GATropicsDevelopment/RelHum.Mean.Obs.Model.Bias.JJA.png)

**Single Column Model (SCM) Experiments**

The experiment results are 
[here](https://accessdev.nci.org.au/trac/wiki/GATropicsDevelopment/SCMexperiments)

# Suggestions

Any advice would be most welcome.\\
Please write your comments 
[#221 here]

# Acknowledgements

```
#!html
<center>
<a href="http://cawcr.gov.au"><img src="http://cawcr.csiro.au/wp-content/uploads/2015/08/CAWCR-logos-e1440147415279.png" alt="CAWCR Logo" height=50></a>
<a href="https://go8.edu.au"><img src="https://go8.edu.au/sites/default/files/images/institution/monash.png" alt="Monash Logo" height=50></a><br/>
<a href="http://www.climatescience.org.au"><img src="http://www.climatescience.org.au/sites/all/themes/coeclean/images/coe/logo_coecss.jpg" alt="ARCCSS Logo" height=50></a>
</center>
</div>
```
# Attachments

- [OLR.Mean.Obs.Model.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/OLR.Mean.Obs.Model.Bias.DJF.png)
- [OLR.Mean.Obs.Model.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/OLR.Mean.Obs.Model.Bias.JJA.png)
- [Precip.Mean.Obs.Model.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/Precip.Mean.Obs.Model.Bias.DJF.png)
- [Precip.Mean.Obs.Model.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/Precip.Mean.Obs.Model.Bias.JJA.png)
- [RelHum.Mean.Obs.Model.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/RelHum.Mean.Obs.Model.Bias.DJF.png)
- [RelHum.Mean.Obs.Model.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/RelHum.Mean.Obs.Model.Bias.JJA.png)
- [SpHum.Mean.Obs.Model.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/SpHum.Mean.Obs.Model.Bias.DJF.png)
- [SpHum.Mean.Obs.Model.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/SpHum.Mean.Obs.Model.Bias.JJA.png)
- [TK.Mean.Obs.Models.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/TK.Mean.Obs.Models.Bias.DJF.png)
- [TK.Mean.Obs.Models.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/TK.Mean.Obs.Models.Bias.JJA.png)
- [U200.Mean.Obs.Model.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/U200.Mean.Obs.Model.Bias.DJF.png)
- [U200.Mean.Obs.Model.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/U200.Mean.Obs.Model.Bias.JJA.png)
- [U850.Mean.Obs.Model.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/U850.Mean.Obs.Model.Bias.DJF.png)
- [U850.Mean.Obs.Model.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/U850.Mean.Obs.Model.Bias.JJA.png)
- [Uwind.Mean.Obs.Model.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/Uwind.Mean.Obs.Model.Bias.DJF.png)
- [Uwind.Mean.Obs.Model.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/Uwind.Mean.Obs.Model.Bias.JJA.png)
- [VeloPot.Divwind200.Mean.Obs.Model.Bias.DJF.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/VeloPot.Divwind200.Mean.Obs.Model.Bias.DJF.png)
- [VeloPot.Divwind200.Mean.Obs.Model.Bias.JJA.png](https://github.com/ACCESS-NRI/accessdev-Trac-archive/tree/main/attachments/wiki/GATropicsDevelopment/VeloPot.Divwind200.Mean.Obs.Model.Bias.JJA.png)
