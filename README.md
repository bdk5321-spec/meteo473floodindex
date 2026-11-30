# meteo473floodindex
# **What does this Index tell you?**
This is a flash flooding index we developed that relies on multiple data points to create a map of potential flash flooding locations
-The 5 variables we deicded to settle on for this FFTI (Fash flooding threat index) were Total precipitation, Precipitable water, water runoff, volumetric soil moisture,   
and convective available potential energy
We used the formula (0.30Ctp+0.30Cpwat+0.20watr+0.10soil+0.10cape) wehre c is a 0-1 contribution and all5 C's values add up to a total of 1.

Why combine these fields. No single field is enough. High PWAT, for example, is common in summer months, without actual flooding occuring. Flash flooding needs heavy rain rates (tp) + deep moisture (PWAT) + a land surface that sheds water (runoff, soil state) + instability to keep rain rates high (CAPE). A weighted sum of normalized ingredients shows where several of these line up.
