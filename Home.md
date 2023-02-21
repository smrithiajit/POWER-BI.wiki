# Microsoft Power BI
Power BI is a powerful visualization tool that helps us produce interactive data visualizations. The tool allows us to clean, prepare and visualize the data. Additionally, it is possible to connect power BI to databases like oracle, MS SQL etc using data connectors that makes it easy to write a SQL query to extract a specific subset of data. Python and R code can also be used within the Query editor to do additional processing or manipulation to the data.

# Project 1: Crash data Analysis
This is a very simple visualization analyzing 3 years of accident data. The following inferences were made (https://github.com/smrithiajit/POWER-BI/blob/main/crashdata.pdf):
* Hot spot states with highest crashes were identified to be :California, Texas, Florida, Georgia, Illinois
* These hot spot states accounted for 63% of the total crashes
* We can see a steady growth in the number of crashes in these states from 13k to 29 K from 2018 to 2020 which is 123% increase in a span of 3 years
<p align="center">
  <img width="800" height="500" src="https://github.com/smrithiajit/POWER-BI/blob/main/crashdata1024_1.jpg">
</p>

### Looking at one of the hotspots: Texas
* Analytics of people affected or injured and number of people fatally injured reveals that nearly 45 to 50% of the people involved in the crashes are fatally injured
* Hotspot cities within Texas: Houston, Dallas, San Antonio, Fort Worth and Austin
* When examining the trend by route and city, we see that Municipality roads have the highest proportion of fatalities followed by Interstate. The trend is the same across the 3 years.
* When examining monthly trends we see that the highest number of fatalities were in the months of October and November but they are not disproportionately higher than other months. If we look at the seasonal trend we see that pattern clearly. The number of crashes are staying steady irrespective of the season, quite counter-intuitive to what we would expect. 
<p align="center">
  <img width="800" height="500" src="https://github.com/smrithiajit/POWER-BI/blob/main/crashdata1024_2.jpg">
</p>

<p align="center">
  <img width="800" height="500" src="https://github.com/smrithiajit/POWER-BI/blob/main/crashdata1024_3.jpg">
</p>
<p align="center">
  <img width="800" height="500" src="https://github.com/smrithiajit/POWER-BI/blob/main/crashdata1024_4.jpg">
</p>

# Project 2: Recommendations for A flexible Auto Insurance

This was a class related project where Power BI as used to perform data analytics on FARS crash data to help identify specific combination of features that result in a higher fatality in order to be able to provide Flexible Auto insurance. More specific objectives included 

* Identify trends and patterns in fatalities
* Analyze hotspot areas for the crashes 
* Identify the most important temporal and spatial features that play a critical role in crashes
* Give insights about if the Vehicle Make or Model Year show fatalities
<p align="center">
  <img width="800" height="500" src="https://github.com/smrithiajit/POWER-BI/blob/main/heatmap1.gif">
</p>
The link to report is found here: 
(https://github.com/smrithiajit/POWER-BI/blob/main/Recommendation System for Flexible Auto Insurance.pdf)

We developed a pipeline on Azure to extract, process, store and visualize the data
<p align="center">
  <img width="800" height="500" src="https://github.com/smrithiajit/POWER-BI/blob/main/bigdata_pipeline.gif">
</p>



Source and Acknowledgements: 
* National Highway Traffic Safety Administration (NHTSA) https://www.nhtsa.gov/research-data/fatality-analysis-reporting-system-fars
* Other group project members I would like to acknowledge for contribution and advice in the project: Jinfeng Chen, Kavita Jain, Abhishek Gurram, Mriga Kher from my MIS 515 class and Prof Antonio Lora