Two LinkQuest FlowQuest 1000 Acoustic Doppler Current Profilers (ADCP's) are installed on the turbine deployment platform (TDP).  

## Specifications
The LinkQuest FlowQuest 1000 is an ADCP with an operating frequency of 1000kHz used to measure the current speed and direction throughout the water column at the Living Bridge site. [Data Sheet](https://github.com/kaelinchancey/Living-Bridge-Project/blob/master/FlowQuest%201000%20ADCP%20Data%20Sheet.pdf)

## Mounting Locations
The ADCP's are surface mounted and located at the bow and stern of the TDP with the instruments numbered so that the #1 is on the bow and #2 is on the stern.  The locations are detailed in the following diagram: 
![](https://github.com/kaelinchancey/Living-Bridge-Project/blob/master/Instrument_Mounting_Locations_ADCP.png)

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

|Column Number**|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4,8|ADCP#ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|5,4|ADCP#BAD_PINGS_VAL0|Number of abnormal ping results|
|6,5|ADCP#BATT_VOLT_VAL0|Battery voltage [V]|
|7,6|ADCP#BIN_LENGTH_VAL0|Bin length [cm]|
|8,7|ADCP#BLANK_DIST_VAL0|Blanking distance [cm]|
|9|ADCP#ERR_CODE_VAL0|Error code from ADCP|
|10|ADCP#HEADING_MEAN_VAL0|Heading, mean [degrees]|
|11|ADCP#HEADING_STDDEV_VAL0|Heading, standard deviation [degrees]|
|12|ADCP#NUM_BINS_VAL0|Number of bins|
|13|ADCP#NUM_PINGS_VAL0|Number of pings|
|14|ADCP#PITCH_MEAN_VAL0|Pitch, mean [degrees]|
|15|ADCP#PITCH_STDDEV_VAL0|Pitch, standard deviation [degrees]|
|16,21|ADCP#POWER_VAL0|Power [on/off]|
|17,16|ADCP#PRESSURE_VAL0|Pressure [psi]|
|18,17|ADCP#ROLL_MEAN_VAL0|Roll, mean [degrees]|
|19,18|ADCP#ROLL_STDDEV_VAL0|Roll, standard [degrees]|
|20,19|ADCP#SENSOR_DEPTH_VAL0|Sensor depth [m]|
|21,20|ADCP#TEMP_VAL0|Temperature [degrees C]|
|22|ADCP#BOTTOM_ESTIMATE_VAL0|***|
|23|ADCP#BT_TEMPERATURE_VAL0|***|

### ADCP#_ INSVEL_%* - Instrument Coordinate Velocity
X,Y, and Z components as defined in figure above: X (beam 3 → beam 1), Y (beam 4 → beam 2), Z (Away from ADCP, down)

|Column Number**|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4,204|ADCP#ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|5:204,4:203|ADCP#INSVEL_%_VAL0...VAL199|Instrument coordinate velocity for bins 1 to 200**** [mm/s]|

### ADCP#_ EARTHVEL_%* - Earth Velocity
X,Y, and Z components as defined as North,East, and Down based on the internal ADCP compass heading.

|Column Number**|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4,204|ADCP#ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|5:204,4:203|ADCP#EARTH_VEL_%_VAL0...VAL199|Earth velocity for bins 1 to 200**** [mm/s]|

### ADCP#_ RADVEL_CH$* - Radial Velocity
Along beam velocity for the beams numbered 1 through 4 as pictured in the figure above.

|Column Number**|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4,204|ADCP#ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|5:204,4:203|ADCP#RAD_VEL_CH$_VAL0...VAL199|Radial velocity for bins 1 to 200**** [mm/s]|

### ADCP#_BT* - Bottom Tracking
Water depth as calculated by ADCP.

|Column Number**|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4,5|ADCP#ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|5,4|ADCP#BTBOTT_ESTIMATE_VAL0|Bottom estimate [m]|
|6|ADCP#BTERROR_VAL0|Flag if depth found for each beam|
|7|ADCP#BTPING_NUM_VAL0|Bottom ping number in the ensemble, from 1 to 4|
|8|ADCP#BTTEMPERATURE_VAL0|Water temperature [degrees C]|
|9|ADCP#BTVOLTAGE_VAL0|Batter voltage [V]|
|10:13|ADCP#VTDEPTH_VAL0...VAL3|Depth recorded from beams numbered 1 to 4|
|14:17|ADCP#BTGOOD_VAL0...VAL3|Good bottom flag for beams numbered  1 to 4|
|15|ADCP#BTRPH_VAL0|Roll|
|16|ADCP#BTRPH_VAL1|Pitch|
|17|ADCP#BTRPH_VAL2|Heading|
|18:20|ADCP#BTVEL_INS_VAL0...VAL2|Instrument coordinate velocity in X,Y,Z directions|
|21|ADCP#BTVEL_INS_VAL3|Instrument coordinate velocity flag|
|22:24|ADCP#BTVEL_NAV_VAL0...VAL2|Earth velocity in north, east, and down directions|
|25|ADCP#BTVEL_NAV_VAL3|Earth velocity flag|
|26:28|ADCP#BTVEL_RAD_VAL0...VAL3|Radial velocity along beams 1 to 4|

### ADCP#_GOODPINGS* - Percentage Good
Number of good pings in each bin.

|Column Number**|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4:203|ADCP#GOOD_PINGS_VAL0...VAL199|Number of good pings in bins 1 to 200|
|204|ADCP#ENS_NUM_VAL0|Ensemble number assigned by ADCP|

### ADCP#_SIGSTR_CH$* - Signal Strength
Signal strength along each beam numbered 1 through 4 in each bin.

|Column Number**|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4|ADCP#ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|5:204|ADCP#SIGSTR_CH$_VAL0...VAL199|Signal strength in bins 1 to 200 [dBm]|

### ADCP#_SNR_CH$* - Signal to Noise Ratio
Signal to noise ratio along each beam numbered 1 through 4 in each bin.

|Column Number**|Parameter|Description|
|---|---|---|
|1|timestamp|EST (YYYY-MM-DD hh:mm:ssssssssss)|
|2|timestamp_utc|UTC (YYYY-MM-DD hh:mm:ssssssssss)|
|3|sequence_number|Internal database number|
|4|ADCP#ENS_NUM_VAL0|Ensemble number assigned by ADCP|
|5:204|ADCP#SNR_CH$_VAL0...VAL199|Signal to noise ratio in bins 1 to 200 [dB]|


*The # symbol represents the instrument number as specified in the figure above (1 or 2).  The % symbol represents the direction.  For instrument coordinate velocity and earth velocity % is X,Y,or Z (representing north,east, and down for earth velocity).  The $ symbol represents the beam number, the beams numbered 1 through 4 are pictured in the figure above.

**Some of the table structures diff between ADCP #1 and ADCP #2.  If the parameter is in the same column number for both instruments then only one number is listed.  If the column numbers differ then the first number refers to ADCP #1 and the second number refers to ADCP #2.  

***Should be ignored in the header table.  This information is available in the bottom tracking table.  

****Columns after the number of bins recorded (column 12 in header table) have values of 0.
