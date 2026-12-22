The Alchemist software stack for generating daily Water Observation and Fractional Cover data was upgraded on the 10th of December 2026.  Internal testing has shown:

* Fractional Cover data is pixel-identical.  No change in data output has been observed.
* Minor changes have been observed in the “high slope” bit of output Water Observation data. This is due to the effect of upgrading Geospatial Data Abstraction Library (GDAL) across several major versions on the reprojection of input digital elevation model (DEM) data and affects approximately 0.002% of pixels (i.e. roughly one pixel in 50,000). Pixels close to edge of high slope regions may be classified differently in datasets processed after the upgrade date.
* Minor formatting changes to metadata documents, most notably the precision of geometry coordinates is now consistent with analysis ready data (ARD) and more appropriate for the resolution of the data.

This upgrade will only affect Water Observation and Fractional Cover data generated after the upgrade date.  Historical data is not being back-processed.  

We anticipate no significant impact on end users from this upgrade. If you do observe any sharp changes in downstream results associated with the upgrade date, please report them to Earth.Observation@ga.gov.au so we can investigate further.
