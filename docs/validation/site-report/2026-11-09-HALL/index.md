# 2026-11-09 HALL: CSIRO Hall, Sentinel-2B and Landsat 9 dual overpass

This is a report of the field data collected on 9 November 2026 at the location of CSIRO Hall
to validate the satellite data of the Sentinel-2B and Landsat 9 dual overpass.
The full collection of data is contained in the [National Spectral Database](https://www.ga.gov.au/scientific-topics/dea/dea-data-and-products/national-spectral-database).
Satellite data can be found on [DEA maps](https://maps.dea.ga.gov.au/). An explanation of how to read these reports can be found on the
[Daily Validation Summary Reports](https://knowledge.dea.ga.gov.au/guides/setup/validation/daily-summary-reports/) page.

:::{contents} In this report
:local:
:backlinks: none
:::

## Variables

These variables and environmental factors were present on the day the data were collected.

:::{csv-table}
:class: validation-report-variables-table

"Instrument(s) used","ASD FR4 (18179/3)"
"Time of field site measurements (UTC)","2026-11-08 23:09:39 to 2026-11-09 01:04:48"
"Time of Sentinel-2B overpass (UTC)", 2026-11-09 00:06:32
"Time of Landsat 9 overpass (UTC)", 2026-11-08 23:50:50
"GPS quality","Good"
"Reference position","0E, 0S (WGS84)"
"Matchup quality","Good for Sentinel2b, Good for Landsat9"
:::

## Surface Reflectance Results

The surface reflectance statistics collected on this day are grouped into bands.
This allows the data to be used to validate Geoscience Australia's other datasets that use the same standardised bands.

```{eval-rst}
.. container:: 

   :download:`Download results as CSV <./SiteValidationResults-2026-11-09-HALL.csv>`
```

:::{csv-table} Results of Field data versus Sentinel-2B Satellite
:class: validation-report-results-table

"Band","Sat Mean","Sat rms","Field mean","Field rms"
"CA","0.029","0.002","0.02","0.003"
"blue","0.033","0.004","0.028","0.006"
"green","0.062","0.004","0.056","0.007"
"red","0.046","0.012","0.041","0.015"
"RE1","0.113","0.011","0.1","0.015"
"RE2","0.282","0.028","0.259","0.041"
"RE3","0.36","0.045","0.345","0.065"
"NIR1","0.394","0.051","0.367","0.065"
"NIR2","0.402","0.043","0.381","0.064"
"SWIR2","0.166","0.014","0.158","0.027"
"SWIR3","0.076","0.011","0.071","0.019"
:::

:::{csv-table} Results of Field data versus Landsat 9 Satellite
:class: validation-report-results-table

"Band","Sat Mean","Sat rms","Field mean","Field rms"
"CA","0.028","0.004","0.019","0.003"
"blue","0.032","0.006","0.024","0.005"
"green","0.063","0.008","0.052","0.007"
"red","0.053","0.015","0.041","0.014"
"NIR","0.391","0.04","0.372","0.063"
"SWIR1","0.169","0.028","0.151","0.026"
"SWIR2","0.082","0.019","0.069","0.019"
:::

## Figures

The following figures show the site imagery, swath location and surface reflectance comparisons. (Click a figure to view it at full size.)

:::::{grid} 1 1 2 2
::::{grid-item}
:::{figure} ./RGB-2026-11-09-HALL.png

Satellite imagery tiles of true colour (RGB) surface reflectance.
They each cover an area of approximately 2&nbsp;km &times; 2&nbsp;km.
The white box indicates the size and location
of the field site.
:::
::::
::::{grid-item}
:::{figure} ./Swath-2026-11-09-HALL.png

Satellite swath coverage relative to the field site. The yellow star marks the site,
the RGB picture shows the image footprint, and the dashed white line shows
the estimated swath midline. Panel titles give the satellite and signed view angle
at the site.

:::
::::
::::{grid-item}
:::{figure} ./SiteComparison-2026-11-09-HALL.png

Band-by-band plots of surface reflectance for field data versus each satellite.
Satellite uncertainty error bars for each band are the standard deviation
of pixel values over and surrounding the field site.
Field uncertainty error bars are the standard deviation of values after
averaging all spectra within the same satellite pixels.

:::
::::
::::{grid-item}
:::{figure} ./OverallComparison-2026-11-09-HALL.png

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
:::{figure} ./FCStats-2026-11-09-HALL.png
Rows show results for Bare Soil (BS), Non-Photosynthetic Vegetation (NPV), Photosynthetic
Vegetation (PV) and Unmixing Error (UE), respectively. The left column shows the range of FC
values, on a pixel-by-pixel basis, using the satellite data. The middle panels show the 
difference between satellite- and field-derived FC values. The right panels show a histogram
of differences, together with summary statistics for the field site.

:::
::::
::::{grid-item}
:::{figure} ./FC-2026-11-09-HALL.png

The four panels show FC values for today (blue) and previous (black) field site measurements.
The solid line represents that one-to-one equality between field and satellite measurements.
Error bars are shown with today's data, which represent the variation in the pixel values over
the field site.

:::
::::
:::::
    


% :::{tags} validation, site_validation, landsat_8_validation, sentinel_2_validation
% :::
    