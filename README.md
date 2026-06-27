# Extracting Regional Land Surface Temperature Trends Using MODIS Data

[![Google Earth Engine](https://img.shields.io/badge/Google_Earth_Engine-JavaScript-blue?logo=googleearthengine&logoColor=white)](https://earthengine.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This repository contains a cloud-based Google Earth Engine (GEE) script designed to process, map, and export regional Land Surface Temperature (LST) metrics. The script utilizes the MODIS 8-day composite product to compute seasonal mean surface temperatures over a user-defined area of interest. 

The primary goal of this workflow is to convert raw satellite observations into physically meaningful temperature values (°C), laying down the empirical groundwork needed for climate resilience mapping and urban heat island (UHI) investigations.

---

## 🛰️ Data Source & Preprocessing Logic

The code works with the **MODIS Aqua/Terra Land Surface Temperature/Emissivity 8-Day L3 Global 1km product (`MODIS/061/MOD11A2`)**. 

Because raw satellite data comes tightly packed in digital numbers to minimize file storage sizes, the script applies an automated mapping function to correct the pixel scale:

* **The Scaling Factor Calculation:** The raw `LST_Day_1km` band is scaled down by multiplying it by $0.02$ (the official sensor multiplier) to return the actual temperature value in Kelvin ($K$).
* **Unit Transformation:** To make the final metrics relevant for regional climate reporting, the script subtracts $273.15$ from the scaled pixels, converting the layer directly into **Degrees Celsius (°C)**.
* **Temporal Integrity:** During this pixel-by-pixel map transformation, the script explicitly copies the original observation timestamp property (`system:time_start`) to prevent the data frame from losing its chronological tracking properties.

---

## 📊 Operational Steps inside the Script

1. **Asset Ingestion:** Loads custom shapefile boundaries directly from the user's personal GEE cloud asset manager (`projects/ee-zaman02/assets/2024_minus2000`).
2. **Filtering:** Sifts through the 8-day satellite data stack to isolate collections hitting the specified temporal window and intersecting spatial boundaries.
3. **Statistical Reduction:** Collapses the entire image stack down to a single geographic frame using a `.mean()` reduction matrix, capturing the overarching seasonal thermal signature.
4. **Zonal Summaries:** Runs a statistical spatial reducer (`ee.Reducer.mean()`) to compute and print the net average temperature baseline of the entire region to the console panel.

---

## 💻 How to Use and Adapt This Script

### Prerequisites
* An active [Google Earth Engine](https://earthengine.google.com/) account.
* A pre-uploaded vector geometry asset in your GEE repository path.

### Execution Instructions
1. Copy the code from this repository and paste it into the online [GEE Code Editor canvas](https://code.earthengine.google.com/).
2. Change the file directory path in **Step 1** to point to your own cloud asset location if you are utilizing custom study area boundaries.
3. Click **Run**. The canvas map will automatically center over your coordinates, rendering a color-coded thermal matrix transitioning from blue (cool) through yellow to red (hot spots).

---

## 📦 Exporting Options (Commented Block)
The architecture includes pre-configured, modular image tasks (`Export.image.toDrive`) ready to be un-commented. When activated, this pushes the finalized seasonal LST layer straight to your personal Google Drive as a georeferenced **GeoTIFF** raster at its original 1-kilometer spatial scale—fully prepared for advanced predictive modeling inside desktop software like QGIS or RStudio.

---

## 📜 License
This workflow is open-source and shared under the terms of the [MIT License](LICENSE).
