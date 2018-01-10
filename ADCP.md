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

The ADCP data is separated into different tables, described below.  
### ADCP#* - Header Information

|Column Number [1,2]|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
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
|12|ADCP1NUM_BINS_VAL0|Number of bins|
|13|ADCP1NUM_PINGS_VAL0|Number of pings|
|14|ADCP1PITCH_MEAN_VAL0|Pitch, mean [degrees]|
|15|ADCP1PITCH_STDDEV_VAL0|Pitch, standard deviation [degrees]|
|16|ADCP1POWER_VAL0|Power [on/off]|
|17|ADCP1PRESSURE_VAL0|Pressure [psi]|
|18|ADCP1ROLL_MEAN_VAL0|Roll, mean [degrees]|
|19|ADCP1ROLL_STDDEV_VAL0|Roll, standard deviation [degrees]|
|20|ADCP1SENSOR_DEPTH_VAL0|Sensor depth [m]|
|21|ADCP1TEMP_VAL0|Temperature [degrees C]|
|22|ADCP1BOTTOM_ESTIMATE_VAL0|***|
|23|ADCP1BT_TEMPERATURE_VAL0|***|

### ADCP2 - Header Information

|Column Number|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4|ADCP2BAD_PINGS_VAL0|Number of abnormal ping results|
|5|ADCP2BATT_VOLT_VAL0|Battery voltage [V]|
|6|ADCP2BIN_LENGTH_VAL0|Bin length [cm]|
|7|ADCP2BLANK_DIST_VAL0|Blanking distance [cm]|
|8|ADCP2ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|9|ADCP2ERR_CODE_VAL0|Error code from ADCP (zero is normal)|
|10|ADCP2HEADING_MEAN_VAL0|Heading, mean [degrees]|
|11|ADCP2HEADING_STDDEV_VAL0|Heading, standard deviation [degrees]|
|12|ADCP2NUM_BINS_VAL0|Number of bins|
|13|ADCP2NUM_PINGS_VAL0|Number of pings|
|14|ADCP2PITCH_MEAN_VAL0|Pitch, mean [degrees]|
|15|ADCP2PITCH_STDDEV_VAL0|Pitch, standard deviation [degrees]|
|16|ADCP2PRESSURE_VAL0|Pressure [psi]|
|17|ADCP2ROLL_MEAN_VAL0|Roll, mean [degrees]|
|18|ADCP2ROLL_STDDEV_VAL0|Roll, standard deviation [degrees]|
|19|ADCP2SENSOR_DEPTH_VAL0|Sensor depth [m]|
|20|ADCP2TEMP_VAL0|Temperature [degrees C]|
|21|ADCP2POWER_VAL0|Power [on/off]|
|22|ADCP2BOTTOM_ESTIMATE_VAL0|***|
|23|ADCP2BT_TEMPERATURE_VAL0|***|

*Instrument number, #, replaced by 1 or 2 (locations indicated in the figure above)
**For some of the tables the format differs from ADCP #1 and ADCP #2, so they are documented separately.  
***Ignore this column in the header table.  This information is correctly reported in the bottom tracking table.  


