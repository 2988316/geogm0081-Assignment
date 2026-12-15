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
 - `multispectral` directory: Landsat Collection 2 Level-2 surface reflectance (blue, green, red, NIR, SWIR1, SWIR2), two files per date, named `e_<n for north or s for south>_<date>_landsat-<8 or 9>.tif`.
 - nbr, dnbr, RGB images, ndvi, nbr transect and change in nbr and ndvi area subplots for different time periods
 - Evros Climate data plots

All rasters are in UTM zone 35N (EPSG:32635) at 30 m resolution.

Landsat data courtesy of the U.S. Geological Survey, accessed via [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2).
