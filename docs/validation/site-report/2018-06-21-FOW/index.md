# 2018-06-21 FOW: Fowlers Gap, Sentinel-2A overpass

This is a report of the field data collected on 21 June 2018 at the location of Fowlers Gap
to validate the satellite data of the Sentinel-2A overpass.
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

"Instrument(s) used","ASD FR4 (16356/2)"
"Time of field site measurements (UTC)","2018-06-21 01:07:25 to 2018-06-21 02:02:14"
"Time of overpass (UTC)", 2018-06-21 00:37:04
"GPS quality","Bad"
"Reference position","141.751203E, 31.066231S (WGS84)"
"Matchup quality","Excellent"
:::

## Surface Reflectance Results

The surface reflectance statistics collected on this day are grouped into bands.
This allows the data to be used to validate Geoscience Australia's other datasets that use the same standardised bands.

```{eval-rst}
.. container:: 

   :download:`Download results as CSV <./SiteValidationResults-2018-06-21-FOW.csv>`
```

:::{csv-table} Results of Field data versus Sentinel-2A Satellite
:class: validation-report-results-table

"Band","Sat Mean","Sat rms","Field mean","Field rms"
"CA","0.056","0.001","0.055","0.006"
"blue","0.073","0.004","0.074","0.008"
"green","0.135","0.008","0.137","0.015"
"red","0.255","0.015","0.252","0.028"
"RE1","0.281","0.015","0.273","0.03"
"RE2","0.296","0.016","0.291","0.031"
"RE3","0.308","0.016","0.301","0.031"
"NIR1","0.307","0.018","0.307","0.03"
"NIR2","0.318","0.015","0.31","0.03"
"SWIR2","0.443","0.019","0.439","0.035"
"SWIR3","0.354","0.015","0.366","0.033"
"CA","0.16","0.007","0.184","0.012"
"blue","0.199","0.013","0.227","0.014"
"green","0.3","0.017","0.327","0.016"
"red","0.439","0.029","0.473","0.019"
"RE1","0.482","0.029","0.506","0.021"
"RE2","0.497","0.028","0.527","0.022"
"RE3","0.493","0.026","0.52","0.022"
"NIR1","0.497","0.026","0.517","0.022"
"NIR2","0.492","0.023","0.516","0.023"
"SWIR2","0.639","0.035","0.665","0.021"
"SWIR3","0.554","0.036","0.589","0.017"
:::

## Figures

The following figures provide visual representations of the surface reflectance data. (Click a figure to view it at full size.)

:::::{grid} 1 1 2 3
::::{grid-item}
:::{figure} ./RGB-2018-06-21-FOW.png

A satellite imagery tile of true colour (RGB) surface reflectance.
It covers an area of approximately 2&nbsp;km &times; 2&nbsp;km.
The white box indicates the size and location
of the field site.
:::
::::
::::{grid-item}
:::{figure} ./SiteComparison-2018-06-21-FOW.png

A band-by-band plot of surface reflectance for satellite and field data.
Satellite uncertainty error bars for each band are the standard deviation
of pixel values over and surrounding the field site.
Field uncertainty error bars are the standard deviation of values after
averaging all spectra within the same satellite pixels.

:::
::::
::::{grid-item}
:::{figure} ./OverallComparison-2018-06-21-FOW.png

A plot of Satellite Surface Reflectance versus Field Site Surface Reflectance on this day.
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
No Landsat overpasses were matched to this dataset.

% :::{tags} validation, site_validation, landsat_8_validation, sentinel_2_validation
% :::
    