The Dynamic Weather System (DWS) is meant to simulate semi-realistic weather across the in-game world. 

To achieve this, I’m going to have to take into account Temperature (done), Elevation (done), Annual Precipitation (done), Winds (kinda done, not really, need high to low pressure), and probably a lot of other stuff. 

## Cloud Cover
* 0-10% Sunny/Clear
* 10-20% Fair
* 20-30% Mostly Sunny
* 30-60% Partly Cloudy
* 60-70% Partly Sunny
* 70-90% Mostly Cloudy
* 90-100% Overcast

https://www.weather.gov/pqr/wind

## Wind Speed (Beaufort number)
0: Calm
1: Light Air
2: Light Breeze
3: Gentle Breeze
4: Moderate Breeze
5: Fresh Breeze
6: Strong Breeze
7: Near Gale
8: Gale
9: Strong Gale
10: Whole Gale
11: Storm Force
12: Hurricane Force

Affects rate of outside gas dispersal
Higher wind speeds can cause Forced Movement

## Precipitation
Raining
* Drizzle
* Moderate
* Downpour
Hail/Snow
* Light
* Moderate
* Heavy

Affects non-magical fire burn time

## Temperature
Ranges from roughly 0-100F
Affected by time of day, time of year, and latitude


## Other Meteorological Phenomena
Fog
