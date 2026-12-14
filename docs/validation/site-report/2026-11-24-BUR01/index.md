# 2026-11-24 BUR01: Burrinjuck, Landsat 8 and Sentinel-2C dual overpass

This is a report of the field data collected on 24 November 2026 at the location of Burrinjuck
to validate the satellite data of the Landsat 8 and Sentinel-2C dual overpass.
The full collection of data is contained in the [National Spectral Database](https://www.ga.gov.au/scientific-topics/dea/dea-data-and-products/national-spectral-database).
Satellite data can be found on [DEA maps](https://maps.dea.ga.gov.au/). An explanation of how to read these reports can be found on the
[Daily Validation Summary Reports](https://knowledge.dea.ga.gov.au/guides/setup/validation/daily-summary-reports/) page

:::{contents} In this report
:local:
:backlinks: none
:::

## Variables

These variables and environmental factors were present on the day the data were collected.

:::{csv-table}
:class: validation-report-variables-table

"Instrument(s) used","ASD FR4 (18179/3)"
"Time of field site measurements (UTC)","2026-11-23 23:57:20 to 2026-11-24 01:18:44"
"Time of Landsat 8 overpass (UTC)", 2026-11-23 23:56:38
"Time of Sentinel-2C overpass (UTC)", 2026-11-24 00:06:31
"GPS quality","Good"
"Reference position","148.657837E, 35.053023S (WGS84)"
"Matchup quality for Landsat 8","Excellent"
"Matchup quality for Sentinel-2C","Mediocre"
:::

## Surface Reflectance Results

The surface reflectance statistics collected on this day are grouped into bands.
This allows the data to be used to validate Geoscience Australia's other datasets that use the same standardised bands.

```{eval-rst}
.. container:: 

   :download:`Download results as CSV <./SiteValidationResults-2026-11-24-BUR01.csv>`
```

:::{csv-table} Results of Field data versus Landsat 8 Satellite
:class: validation-report-results-table

"Band","Sat Mean","Sat rms","Field mean","Field rms"
"CA","0.037","0.003","0.033","0.003"
"blue","0.044","0.004","0.041","0.004"
"green","0.075","0.004","0.072","0.005"
"red","0.075","0.006","0.072","0.007"
"NIR","0.265","0.017","0.257","0.026"
"SWIR1","0.253","0.01","0.263","0.026"
"SWIR2","0.142","0.007","0.15","0.02"
:::

:::{csv-table} Results of Field data versus Sentinel-2C Satellite
:class: validation-report-results-table

"Band","Sat Mean","Sat rms","Field mean","Field rms"
"CA","0.047","0.002","0.032","0.003"
"blue","0.052","0.002","0.043","0.004"
"green","0.082","0.003","0.073","0.005"
"red","0.08","0.003","0.071","0.007"
"RE1","0.133","0.005","0.112","0.008"
"RE2","0.21","0.014","0.189","0.02"
"RE3","0.248","0.015","0.229","0.025"
"NIR1","0.264","0.018","0.247","0.026"
"NIR2","0.281","0.016","0.258","0.026"
"SWIR2","0.272","0.007","0.264","0.026"
"SWIR3","0.147","0.006","0.15","0.02"
:::

## Figures

The following figures show the site imagery, swath location and surface reflectance comparisons. (Click a figure to view it at full size.)

:::::{grid} 1 1 2 2
::::{grid-item}
:::{figure} ./RGB-2026-11-24-BUR01.png

Satellite imagery tiles of true colour (RGB) surface reflectance.
They each cover an area of approximately 2&nbsp;km &times; 2&nbsp;km.
The white box indicates the size and location
of the field site.
:::
::::
::::{grid-item}
:::{figure} ./Swath-2026-11-24-BUR01.png

Satellite swath coverage relative to the field site. The yellow star marks the site,
the RGB picture shows the image footprint, and the dashed white line shows
the estimated swath midline. Panel titles give the satellite and signed view angle
at the site.

:::
::::
::::{grid-item}
:::{figure} ./SiteComparison-2026-11-24-BUR01.png

Band-by-band plots of surface reflectance for field data versus each satellite.
Satellite uncertainty error bars for each band are the standard deviation
of pixel values over and surrounding the field site.
Field uncertainty error bars are the standard deviation of values after
averaging all spectra within the same satellite pixels.

:::
::::
::::{grid-item}
:::{figure} ./OverallComparison-2026-11-24-BUR01.png

Plots of Satellite Surface Reflectance for each satellite versus Field Site Surface Reflectance on this day.
The solid line represents the one-to-one equality between field and satellite measurements.
The black dots are the values from all field site measurements prior to this date.
The line of best fit is not shown, but its parameters are given in the bottom-right corner.

:::
::::
:::::

## Fractional Cover

A more detailed description of these results can be found at
[Daily Validation Summary Reports](https://knowledge.dea.ga.gov.au/guides/setup/validation/daily-summary-reports/).

[DEA Fractional Cover (FC)](https://www.ga.gov.au/scientific-topics/dea/dea-data-and-products/dea-fractional-cover)
is a derivative product, based on measured surface reflectance. Here, we apply
the same processing to the field measurements to compare the satellite- and
field-derived FC values. Please note, this is not validation of DEA Fractional Cover,
but rather quantifying the differences between field and satellite measurements and
their impact on derivative products. There is currently no FC product based on Sentinel
measurements, so we only validate Landsat-derived FC.
The following figures provide a comparison of FC
derived from Landsat and field data, where available. (Click a figure to view it at full size.)

:::::{grid} 1 1 2 2
::::{grid-item}
:::{figure} ./FCStats-2026-11-24-BUR01.png
Rows show results for Bare Soil (BS), Non-Photosynthetic Vegetation (NPV), Photosynthetic
Vegetation (PV) and Unmixing Error (UE), respectively. The left column shows the range of FC
values, on a pixel-by-pixel basis, using the satellite data. The middle panels show the 
difference between satellite- and field-derived FC values. The right panels show a histogram
of differences, together with summary statistics for the field site.

:::
::::
::::{grid-item}
:::{figure} ./FC-2026-11-24-BUR01.png

The four panels show FC values for today (blue) and previous (black) field site measurements.
The solid line represents that one-to-one equality between field and satellite measurements.
Error bars are shown with today's data, which represent the variation in the pixel values over
the field site.

:::
::::
:::::
    


% :::{tags} validation, site_validation, landsat_8_validation, sentinel_2_validation
% :::
    
