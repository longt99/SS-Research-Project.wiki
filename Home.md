# SS-Research-Project

## Overview of Week 1

The first few days were spent reading through papers and going through SunPy examples. After meeting on Wednesday, got STIXpy working and started going through the material provided by Brendan. Spent a good bit of time on Wed/Thur going through the SWW Tutorials. Then, using both Brendan's code and code from tutorials, started to make some (rough) plots of data from a few different instruments for a specific day (07-09-2021):

* SWAVES

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%201/SWAVES_plot.png)
* GOES

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%201/GOES_X-ray_plot.png)
* STIX

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%201/STIX_plot.png)
* I-LOFAR

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%201/i-lofar_plot.png)
* WIND WAVES

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%201/wind_plot.png)
* Summary Plot with GOES + STIX + SWAVES

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%201/summary_plot.png)

## Overview of Week 2

Most of this week was spent working on code for the summary plot. The plot below takes data from SWAVES, GOES, STIX, I-LOFAR and WIND WAVES, but other instruments such as CALISTO, EOVSA etc. can also be added. I ran into a few issues that took longer than expected to fix (mainly normalising the spectrograms). Also, the plot is still a bit rough around the edges (overlapping frequencies, titles, legends, etc.)

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%202/sum_plt.png)

Also made a few plots using AIA, HMI and GOES XRS data to show the change in activity before and after a period of significant solar activity. This code was mostly derived from SunPy sample code. The following is an example of the plots for a specific day (28-08-2021):

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%202/solar_monitor_goes.png)
![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%202/solar_monitor.png)
