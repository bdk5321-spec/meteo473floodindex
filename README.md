# meteo473 Flash Flood Index
# **Purpose**
Use for Emergency Alert Services and People in Risk of Flash Flooding/
**Methods**: See 'script.js/index.html'
-----------------------------------------------
# **What does this Index tell you?**
This is a flash flooding index we developed that relies on multiple data points to create a map of potential flash flooding locations.
-----------------------------------------------
**The 5 variables we decided to settle on for this FFTI (Flash flooding threat index) were:**

-*Total precipitation*\
-*Precipitable water*\
-*Water Runoff*\
-*Soil Moisture*\
-*Convective Available Potential Energy*

--------------------------------------------------
**We used the formula *(0.30C_tp+0.30C_pwat+0.20C_watr+0.10C_soilw+0.10C_cape)* where c is a 0-1 contribution and all 5 C's values add up to a total of 1.**

-The most important variables **(*Total precipitation* and *Precipitable water*)** are weighted at 0.30 for its importance in the equation, since they are large contributors for flooding.\
-***Water Runoff*** are weighted at 0.20 due to being important but not heavily recorded in GFS data.\
-***Soil Moisture*** and ***Convective Available Potential Energy*** are weighted the least because though they are important to the data, they have the least amount of impact to the flooding happening.

-----------------------------------------------------
**Why combine these fields?**\
No single field is enough.
High PWAT, for example, is common in summer months, without actual flooding occuring. 
Flash flooding needs heavy rain rates **(*tp*)** + deep moisture **(*PWAT*)** + a land surface that sheds water **(*water runoff, soil moisture*)** + instability to keep rain rates high **(*CAPE*)**.\
A weighted sum of normalized ingredients shows where several of these line up.

This index is hypothetically intended for NWS forecasters, county emergency managers and highway/road crews. If they need a quick screening map 6–48 hours ahead showing where the flash-flood ingredients overlap, our index could potentially be helpful to decide where to message a Flood Watch, pre-position high-water rescue teams, or stage barricades for roads that wash out. The FFTI points to areas for a closer look. 

**It is not a warning, and it does not replace Flash Flood Guidance or radar.**
-----------------------------------------------------
Software used is HERBIE which uses GFS, pathlib, xarray, cartopy, numpy, pandas, and matplotlib.  
----------------------------------------------------
#**How to reproduce**

Using the MS1, MS2, and the code within our website, you are able to reproduce this code with the help of GFS data. MS2 demonstrates how to create the maps used for the website along with the equations used to calculate data.
----------------------------------------------------
# **Website Links and Files** 
The link to the Flash Flood Index is linked below:
**https://www.meteo.psu.edu/meteo473/fa26/group6/**

**Images used:**
<img width="1280" height="721" alt="nc-storm-surge-2b-ap" src="https://github.com/user-attachments/assets/d1fd3436-331c-42b9-b9b5-72b34459f606" />



