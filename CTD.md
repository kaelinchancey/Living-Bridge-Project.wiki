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

| Column Number | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Parameter | Timestamp (EST) | Timestamp (UTC) | Sequence Number | Conductivity | Density | Chlorophyll | Power | Pressure | Salinity | Script Running | Sound Speed | Temperature | Turbidity |
| Units | - | - | - | mS/cm | kg/m^3 | micro-g/l | On/Off | bar | PSU | - | m/s | degrees F | FTU |
