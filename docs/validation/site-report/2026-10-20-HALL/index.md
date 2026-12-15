# 2026-10-20 HALL: CSIRO Hall, Sentinel-2B overpass

This is a report of the field data collected on 20 October 2026 at the location of CSIRO Hall
to validate the satellite data of the Sentinel-2B overpass.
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
"Time of field site measurements (UTC)","2026-10-20 00:15:26 to 2026-10-20 04:49:43"
"Time of overpass (UTC)", 2026-10-20 00:06:31
"GPS quality","Good"
"Reference position","149.065348E, 35.182784S (WGS84)"
"Matchup quality","Good"
:::

## Surface Reflectance Results

The surface reflectance statistics collected on this day are grouped into bands.
This allows the data to be used to validate Geoscience Australia's other datasets that use the same standardised bands.

```{eval-rst}
.. container:: 

   :download:`Download results as CSV <./SiteValidationResults-2026-10-20-HALL.csv>`
```

:::{csv-table} Results of Field data versus Sentinel-2B Satellite
:class: validation-report-results-table

"Band","Sat Mean","Sat rms","Field mean","Field rms"
"CA","0.029","0.001","0.023","0.003"
"blue","0.029","0.002","0.029","0.003"
"green","0.058","0.003","0.065","0.005"
"red","0.029","0.004","0.031","0.009"
"RE1","0.094","0.003","0.102","0.007"
"RE2","0.327","0.021","0.366","0.045"
"RE3","0.428","0.031","0.499","0.071"
"NIR1","0.447","0.038","0.524","0.07"
"NIR2","0.464","0.029","0.537","0.069"
"SWIR2","0.163","0.007","0.198","0.019"
"SWIR3","0.068","0.004","0.083","0.016"
:::

## Figures

The following figures show the site imagery, swath location and surface reflectance comparisons. (Click a figure to view it at full size.)

:::::{grid} 1 1 2 2
::::{grid-item}
:::{figure} ./RGB-2026-10-20-HALL.png

A satellite imagery tile of true colour (RGB) surface reflectance.
It covers an area of approximately 2&nbsp;km &times; 2&nbsp;km.
The white box indicates the size and location
of the field site.
:::
::::
::::{grid-item}
:::{figure} ./Swath-2026-10-20-HALL.png

Satellite swath coverage relative to the field site. The yellow star marks the site,
the RGB picture shows the image footprint, and the dashed white line shows
the estimated swath midline. Panel titles give the satellite and signed view angle
at the site.

:::
::::
::::{grid-item}
:::{figure} ./SiteComparison-2026-10-20-HALL.png

A band-by-band plot of surface reflectance for satellite and field data.
Satellite uncertainty error bars for each band are the standard deviation
of pixel values over and surrounding the field site.
Field uncertainty error bars are the standard deviation of values after
averaging all spectra within the same satellite pixels.

:::
::::
::::{grid-item}
:::{figure} ./OverallComparison-2026-10-20-HALL.png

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
    
