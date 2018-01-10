A Valeport Midas Conductivity, Temperature, and Depth Sensor (CTD) is installed on the turbine deployment platform.  

## Specifications
The Valeport Midas CTD+ is a multiparameter CTD that measures the standard conductivity, temperature, and depth (so that salinity, density, and sound speed can be calculated) as well as other water quality parameters.  The device installed as part of the Living Bridge Project also includes a chlorophyll fluorometer and turbidity sensor.  [Data Sheet](https://github.com/kaelinchancey/Living-Bridge-Project/blob/master/Valeport_MIDAS_CTD_plus_Data_Sheet.pdf) 


## Mounting Location
The CTD is mounted on the port side of the turbine deployment platform as shown in the image below:  

![](https://github.com/kaelinchancey/Living-Bridge-Project/blob/master/Instrument_Mounting_Locations.PNG)

## Settings

| Parameter | Current Setting |
|---|---|
| Data Logging Frequency | Every 2 min |
| Turbidity Gain | 1x (2mV/FTU, Max 750 FTU) |
| Chlorophyll Gain | 1x (0.033V/micro-g/l), Max 150 micro-g/l) |

## Data Download
Data from the CTD can be downloaded from the [Living Bridge Project website.](http://livingbridge.unh.edu/?page_id=1988)

The data files are in the following format: 

| Column Number |Parameter |Description |
|---|---|---|
| 1 |timestamp | EST (YYYY-MM-DD hh:mm:ssssssssss) |
| 2 |timestamp_utc | UTC (YYYY-MM-DD hh:mm:ssssssssss) |
| 3 |sequence_number | Internal database number |
| 4 |CTDCONDUCTIVITY_VAL0 | Conductivity [mS/cm] |
| 5 |CTDDENSITY_VAL0 | Density [kg/m^3]* |
| 6 |CTDFLOUROMETER_VAL0 | Chlorophyll [micro-g/l] |
| 7 |CTDPOWER_VAL0|Power to instrument (on/off) |
| 8 |CTDPRESSURE_VAL0|Pressure [bar] | 
| 9 |CTDSALINITY_VAL0|Salinity [PSU]* |
| 10 |CTDSCRIPT_RUNNING_VAL0|Data acquisition code diagnostics |
| 11 |CTDSOUND_VEL_VAL0|Sound Speed [m/s]* |
| 12 |CTDTEMPERATURE_VAL0|Temperature [degrees F] |
| 13 |CTDTURBIDITY_VAL0|Turbidity [FTU] |

*Calculated by data acquisition system using conductivity, temperature, and pressure with salinity based on PSS-78
