This code accompanies the paper 'How was vegetation effected by the Evros 2023 fire and to what extent has it recovered so far?' submitted for the Geospatial Scientific Computing module. It looks at the 2023 Evros fire and impact on vegetation recovery.

## Setup

Create and activate the conda environment, which will be called `gsc`:

```
conda env create -f environment.yml
conda activate gsc
```

Then start Jupyter Lab from the repository directory:

```
jupyter lab
```

# Data

## Included

 - `Evros.json` – MODIS-derived perimeter of Evros Fires, downloaded from the [European Forest Fire Information System (EFFIS)](https://forest-fire.emergency.copernicus.eu/applications/data-and-services).
 - The following three datasets were downloaded from the ERA-5 Climate Data Store (https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=overview). Lesson learned- do not download each time period seperately.
 - `decade.grib` – Climate data across 2023-2026, containing 2m Temperature (K) and Total Precipitation (M)
 - `data.grib` - Climate data from 2013-2023 with 2m Temp and precipitation in the Evros region
 - `all_time.grib` – Full Dataset from 1950 to 2026 for temperature in the Evros region
   

## Not included (recreated by the notebooks)

Running the notebooks in order will recreate:
 - Landsat Collection 2 Level-2 surface reflectance (blue, green, red, NIR, SWIR1, SWIR2), two files per date, named `e_<n for north or s for south>_<date>_landsat-<8 or 9>.tif`.
 - Mosaics of the two files per date
 - nbr, dnbr, RGB images, ndvi, nbr transect and change in nbr and ndvi area subplots for different mosaics
 - Evros Climate data plots

All rasters are in UTM zone 35N (EPSG:32635) at 30 m resolution.

Landsat data courtesy of the U.S. Geological Survey, accessed via [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2).


## Usage

Run the notebooks in `notebooks/` in order:

1. `1-DownloadData` searches the Microsoft Planetary Computer for Landsat 8/9 imagery.
2. `2-ProcessingandPlotting` is a folder containing several notebooks, each focusing on different research areas, 2.1 Is plotting subplots for all the time periods from the step above, with various spectral indices such as nbr, dnbr, ndvi. 2.2  and 2.3 are specifically plotting the EFFIS burn region before and after, isolating only that area to calculate burn statistics and get better visual representations
3. `3-OtsuMethod` is a folder showing containing notebooks running the otsu methods across each of the mosaics
4.  `3-ClimateAnalysis.ipynb` is a notebook plotting the climate data across various time scales

Each notebook should be able to be run from start to finish with no further input, some errors came up from Windows Permissions which are usually solved by closing the notebook and miniforge and restarting the kernal.

## License

Code is released under the MIT License (see `LICENSE`).



