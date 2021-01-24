### RAFT - INITIAL MEETING NOTES

### JAN 22, 2021


# DATA SOURCES

https://data.giss.nasa.gov/gistemp/station_data_v4/

https://data.giss.nasa.gov/gistemp/station_data_v4_globe/station_list.txt

https://www.ncdc.noaa.gov/data-access/land-based-station-data/land-based-datasets/global-historical-climatology-network-ghcn


# 1. DATA 

1.1 Which datasets will we use? We will need at least two types of data sets: 
(1) the GHCN dataset of temperatures from stations; and 
(2) the stations dataset.

  -- However, we need to determine which GHCN dataset to use. There are at least 4 different kinds: unadjusted, adjusted, adjusted-cleaned, and homogenized. 
  -- We may want to use the closest to raw data, but at least cleaned for duplicate records. As such, maybe the “GHCN-adj_cleaned” will be best. 

1.2 How are the datasets named? (e.g. does "USS" mean U.S. south"? Is it possible to identify station data location by name of station?

1.3 How can all temperature data of all stations in the U.S. be retrieved?

1.4 How much data we are dealing with? 

  -- We may download all GISS homogenized station data as a compressed text file. https://data.giss.nasa.gov/gistemp/station_data_v4/ 

1.5 We may want to focus analysis not on overall "annual temperature" and not on monthly temperature either, but on the mean temperature of each of the four seasons (e.g. D-J-F, M-A-M, etc.). This leads to the need to build a model for each season. 



# 2. MODELING

2.1 How are we going to build the models?

  -- We may want to test a few models based on a single station, or a combined list of stations (e.g. all stations within a county) 

2.2 Is linear-regression the best approach to model the data? What other approaches are appropriate?

2.3 What measures must we capture from the models? Accuracy? Confidence-interval? Others?  



# 3. INTERFACE AND ARCHITECTURE

3.1 What can the client/user input?

  -- Should the user input only a county? If so, program will need to aggregate data from all stations within that county
  -- User may also need to determine the year for which the model will predict the average temperature. 

3.2 What does the output look like?

  -- If we build one model for each season, there will be at least 4 “estimated average temperature” reported: Winter, Spring, Summer and Fall. 
  -- We may also want to report the difference between that predicted average temp. with the average temp of a previous “base” year (e.g. 1950). 

3.4 How is the model going to be hosted?

  -- Are we going to deploy pre-built models, or build the model once the user makes a query?

3.5 What are the costs associated with different options for hosting and stack configuration?

