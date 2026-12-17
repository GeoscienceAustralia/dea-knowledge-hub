## Changelog

### 11 Dec 2026: Alchemist software stack upgrade

The Alchemist software stack for generating daily Water Observation and Fractional Cover data was upgraded on the 10th of December 2026.  Internal testing has shown:
 
* Fractional Cover data is pixel-identical.  No change in data output has been observed.
* Minor changes have been observed in the “high slope” bit of output Water Observation data. This is due to the effect of upgrading Geospatial Data Abstraction Library (GDAL) across several major versions on the reprojection of input digital elevation model (DEM) data and affects approximately 0.002% of pixels (i.e. roughly one pixel in 50,000). Pixels close to edge of high slope regions may be classified differently in datasets processed after the upgrade date.
* Minor formatting changes to metadata documents, most notably the precision of geometry coordinates is now consistent with analysis ready data (ARD) and more appropriate for the resolution of the data.
 
This upgrade will only affect Water Observation and Fractional Cover data generated after the upgrade date.  Historical data is not being back-processed.  

We anticipate no significant impact on end users from this upgrade. If you do observe any sharp changes in downstream results associated with the upgrade date, please report them to Earth.Observation@ga.gov.au so we can investigate further.

### 3 Sep 2026: Long-term solution for atmospheric water vapour ARD

:::{include} ../../../_components/tech-alert-sep-2026-ecmwf-long-term-solution.md
:::

:::{include} ../../../_components/tech-alert-may-2026-ecmwf-data-summary.md
:::

:::{include} ../../../_components/tech-alert-2024-annual-product-update-summary.md
:::

### Version: 2.5.0 and 2.5.1

Landsat 9 was incorporated into this product starting in October 2021. Version 2.5.0 includes data from Landsat 5 and Landsat 7, while version 2.5.1 contains data for both Landsat 8 and Landsat 9. The same set of coefficients is applied to the input ARD bands of Landsat 8 and 9 to make their input range comparable to that of Landsat 5 and 7 ARD data.

