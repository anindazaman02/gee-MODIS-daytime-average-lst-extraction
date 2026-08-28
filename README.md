# Regional Land Surface Temperature Extraction (MODIS)

[![Google Earth Engine](https://img.shields.io/badge/Google_Earth_Engine-JavaScript-blue)](https://earthengine.google.com/)

## Overview
This is a Google Earth Engine (GEE) script I wrote to extract and map regional Land Surface Temperature (LST) using MODIS data. The script takes raw satellite observations, converts them into readable temperature values (°C), and calculates seasonal averages. I use this as the empirical baseline for mapping urban heat islands (UHI) and climate resilience.

## How the Script Works
The workflow handles the necessary pixel math and data processing to get the MODIS data ready for analysis:

* **Data Source:** It uses the MODIS 8-Day 1km LST product (`MOD11A2`).
* **Temperature Conversion:** Raw MODIS data is scaled down to save file space. The script automatically multiplies the `LST_Day_1km` band by the official 0.02 scaling factor to get Kelvin, then subtracts 273.15 to convert the map into Celsius.
* **Property Preservation:** During the math conversions, the script explicitly copies over the original image timestamps (`system:time_start`) so the data doesn't lose its chronological order.
* **Temporal Averaging:** It filters the image stack for a specific date range and study area, then collapses the whole stack into a single seasonal mean image using a `.mean()` reducer.
* **Zonal Stats:** It calculates and prints the overall average temperature for the entire study area directly to the GEE console.

## How to Run It
If you want to run this in your own GEE workspace:
1. Make sure you have your study area boundary uploaded to your GEE assets as a shapefile.
2. Paste the script into the [GEE Code Editor](https://code.earthengine.google.com/).
3. Update the asset path in **Step 1** to point to your specific shapefile (the default is set to my `2024_minus2000` asset).
4. Hit **Run**. The map will automatically center on your study area and render a thermal map transitioning from blue (cooler) to red (hotter).

## Exporting Data
I left the `Export.image.toDrive` block commented out at the bottom of the script. If you uncomment it, it will export your final seasonal LST layer straight to your Google Drive as a georeferenced GeoTIFF at its native 1km resolution. This is perfect if you need to pull the raster into desktop software like QGIS or RStudio for further modeling.

## License
MIT License
