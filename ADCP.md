Two LinkQuest FlowQuest 1000 Acoustic Doppler Current Profilers (ADCP's) are installed on the turbine deployment platform (TDP).  

## Specifications
The LinkQuest FlowQuest 1000 is an ADCP with an operating frequency of 1000kHz used to measure the current speed and direction throughout the water column at the Living Bridge site. [Data Sheet](https://github.com/kaelinchancey/Living-Bridge-Project/blob/master/FlowQuest%201000%20ADCP%20Data%20Sheet.pdf)

## Mounting Locations
The ADCP's are surface mounted and located at the bow and stern of the TDP with the instruments numbered so that the #1 is on the bow and #2 is on the stern.  The locations are detailed in the following diagram: 
![](https://github.com/kaelinchancey/Living-Bridge-Project/blob/master/Instrument_Mounting_Locations.PNG)

## Settings

|Parameter | Current Setting|
|---| ---|
|Bin Size|0.25 m|
|Ensemble Interval|120 s|
|Ping Interval|2 s|

## Data Download
Data from the ADCP's can be downloaded from the [Living Bridge Project website.](http://livingbridge.unh.edu/?page_id=1988)

The ADCP data is separated into different tables, described below.  For some of the tables the format differs from ADCP #1 and ADCP #2, so they are documented separately.  

|Table:|ADCP1|Header Information|
|---|---|---|
|Column Number|Parameter|Description|
|1|timestamp|EST (mm:ssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4|ADCP1ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|5|ADCP1BAD_PINGS_VAL0|Number of abnormal ping results|
|6|ADCP1BATT_VOLT_VAL0|Battery voltage [V]|
|7|ADCP1BIN_LENGTH_VAL0|Bin length [cm]|
|8|ADCP1BLANK_DIST_VAL0|Blanking distance [cm]|
|9|ADCP1ERR_CODE_VAL0|Error code from ADCP (zero is normal)|
|10|ADCP1HEADING_MEAN_VAL0|Heading, mean [degrees]|
|11|ADCP1HEADING_STDDEV_VAL0|Heading, standard deviation [degrees]|


*# is the instrument number as specified in the figure above (1 or 2)

