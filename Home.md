# SS-Research-Project

## Week 1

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

## Week 2

Most of this week was spent working on code for the summary plot. The plot below takes data from SWAVES, GOES, STIX, I-LOFAR and WIND WAVES, but other instruments such as CALISTO, EOVSA etc. can also be added. I ran into a few issues that took longer than expected to fix (mainly normalising the spectrograms). 

![](https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%202/images/sum_plt.png)

Also made a few plots using AIA, HMI and GOES XRS data to show the change in activity before and after a period of significant solar activity. This code was mostly derived from SunPy sample code. The following is a plot of GOES XRS data over a 14 day period:

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%202/images/solar_monitor_goes.png" alt="drawing" width="500"/> <img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%202/images/solar_monitor.png" width="500"/>

## Week 3

I was not very productive for the first half of this week due to a family bereavement and spent a lot of time travelling. I used the time I had to work on the summary plot code and my project report. In order to get the summary plots for multiple days, I added code which takes a start and end date and returns a list of days where there were co-observations between the instruments. I then generated summary plots for (almost) every day with co-observations between the instruments since June 2020. An issue that arose a couple of times was multiple I-LOFAR .dat files for a single day with different start times. There were also only a few days which light curve data from STIX was available on the same day as I-LOFAR observations in 2020 between June and November. Examples of some of the plots generated are shown below and a .pdf of the complete list of summary plots generated can be found in the week 3 folder, along with the code.

<img src="https://github.com/longt99/SS-Research-Project/blob/main/week%203/plots/sp_2020-11-17.png" alt="drawing" width="500"/> <img src="https://github.com/longt99/SS-Research-Project/blob/main/week%203/plots/sp_2021-03-09.png" alt="drawing" width="500"/> <img src="https://github.com/longt99/SS-Research-Project/blob/main/week%203/plots/sp_2021-06-09.png" alt="drawing" width="500"/> <img src="https://github.com/longt99/SS-Research-Project/blob/main/week%203/plots/sp_2021-09-14.png" alt="drawing" width="500"/>


## Week 4

The start of the week was spent working on generating two sets of summary plots. The first set was for plots of I-LOFAR and STIX co-observations with the start and end times restricted by I-LOFAR observations. The second set of plots was for each day so far this year. I was able to fix the issue with multiple I-LOFAR files by updating the code, along with some other changes. The plots are also looking a lot better. The code works but could use some tidying up.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/sp_2021-06-09.png" alt="drawing" width="500"/> <img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/sp_2021-06-22.png" alt="drawing" width="500"/> <img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/sp_2021-06-29.png" alt="drawing" width="500"/> <img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/sp_2021-07-26.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/sp_2021-09-07.png" alt="drawing" width="500"/> <img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/sp_2021-09-08.png" alt="drawing" width="500"/>

From the first set of plots, some candidate events for further analysis were picked out. An example is an event that occurred on 22-JUN-2021. Below are some plots of the event. The time offset due to Solar Orbiter location has been corrected in the summary plot.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/sp5_2021-06-22.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/polar_plot_0622.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/science_1_cnts.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/solar_monitor.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%204/images/zoomed_aia.png" alt="drawing" width="500"/>

## Week 5

The main aim this week was starting more detailed analysis of specific events. I continued working on the 22-JUN-2021 event. STIX science time series data were plotted for the event and compared to time series data from I-LOFAR. Since the event is quite small, the time cadence of the science data only reaches ~ 4 s at best which is no better than the quicklook data. The first of the following two plots below show the I-LOFAR radio data with the STIX science time series data over plotted. The second plot shows the normalised time series data from I-LOFAR for a few frequency ranges.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%205/images/jun_22_overplot.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%205/images/norm_radio_timeseries.png" alt="drawing" width="500"/>

I spent some time focusing on how to determine electron speeds, density and location of the event above the surface. I tried to determine these properties for the event on 22-JUNE-2021. The event looks like it could be split up into a number of mini bursts so Shane suggested getting the speed for each mini burst and comparing the results. The bursts are not very easy to resolve and so only two bursts were compared. Here, the Newkirk model (1961) was used in order to determine the heliocentric distances that the start and end of the bursts occurred and subsequently approximate the electron speed. For the two mini bursts shown in the figure, electrons speeds were ~ 0.3 c.

In addition, I have started to picked out potentially interesting events from the other summary plot set (plots for each day in 2021). For these events that don’t have I-LOFAR observations, CALLISTO data is being used. The following is an example of events that occurred on 23-MAY-2021 and 28-JUN-2021 with (a) WIND/WAVES, (b) CALLISTO (Glasgow), (c) GOES, (d) STIX.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%205/images/sp_2021-05-23.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%205/images/sp2_2021-06-28.png" alt="drawing" width="500"/>

## Week 6

Continuing on from the work I was doing last week, I have identified ~20 events so far which seem to be suitable with CALLISTO being used as a substitute for I-LOFAR data. For each event, the drift velocity is being approximated from radio data using the Newkirk model, and plots of counts/keV/s vs energy from STIX science data are being generated. The slope obtained from a fit to the data is to be used in a plot of the slope vs the drift velocity for all the events in order to see if a relationship exists. Below is a first attempt at this with only 7 events. There's also an example of the counts/keV/s vs energy plot from an event on 23-MAY. I am in the process of carrying out this analysis for the remainder of the events.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%206/images/rough_plot.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%206/images/cts_vs_energy.png" alt="drawing" width="500"/>

Also, there’s a nice event from 12-OCT with good I-LOFAR data that I plan on using as the case study event for the report. The STIX science data is not yet available but once it is I can study the hard x-ray data in more detail. I’ve done some surface level analysis such as correcting the time difference, making AIA and HMI maps of the event and also approximated the electron speed which was ~ 0.39c.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%206/images/corrected_2021-10-12.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%206/images/solar_monitor_10-12.png" alt="drawing" width="500"/><img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%206/images/zoomed_aia_10-12.png" alt="drawing" width="300"/>

## Week 7

I have approximated the drift velocities and spectral indices for 15 events. The drift velocities for these events were all approximated from either I-LOFAR or CALLISTO data. The following is an example of the plots generated for each event. I am currently waiting on STIX science science data for another four events.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%207/images/2021-05-22_15%3A00.png" alt="drawing" width="500"/>
<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%207/images/spectrum_2021-05-22_15:13.png" alt="drawing" width="500"/>

I have used three different density models to approximate the drift velocities; the Newkirk, Mann and Saito models. An inversely proportional relationship between the spectral index and drift velocity is observed in all three cases, as expected.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%207/images/sp_in_vs_v.png" alt="drawing" width="500"/>

I am also trying to see if any of the bursts have some sort of periodic particle acceleration. I am doing this by comparing plots of radio time series with the derivative of GOES SXR data, but I’m not having much luck so far. Here is an example of the type of plot I’m using to try and identify this.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%207/images/radio_timeseries_2021-05-22_15:00.png" alt="drawing" width="500"/>

## Week 8

Spent a good bit of the week working on the report and was also quite busy with postgrad applications. I worked on plots for each event that contain dynamic radio spectra, radio time series, GOES with the GOES x-ray derivative and STIX. I had to go back to make sure the time at which the count spectra were taken aligned up with the burst used for the speed approximation, which took me a good while to do. I’ve added a vertical line representing this time on the plots. 

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%208/images/summary_plot_2021-08-28_04%3A14.png" alt="drawing" width="500"/>

Some of the radio bursts don’t seem to align up exactly with the onset of x-ray emission, which could be an issue. However, after adjusting the time alignments, the relationship plot still shows the same inversely proportional relationship with relatively good correlation, just slightly shifted to lower spectral indices. This is because, in general, the count spectra were initially being generated at slightly later times than the drift velocity approximations because I was choosing the time index associated with the maximum summed counts over all the energy channels, as opposed to the onset of the radio emission. The correlation coefficients for the Newkirk, Mann and Saito models are approx 0.976, 0.971 and 0.964, respectively. I’ve added the Spectral Index vs. Drift Velocity plots for each model below, excluding error bars here for the sake of clarity.

<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%208/images/i_vs_v_newkirk.png" alt="drawing" width="500"/>
<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%208/images/i_vs_v_mann.png" alt="drawing" width="500"/>
<img src="https://raw.githubusercontent.com/longt99/SS-Research-Project/main/week%208/images/i_vs_v_saito.png" alt="drawing" width="500"/>
