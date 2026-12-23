
## Accessing this data

This product is available through the [DEA Public Data Repository](https://data.dea.ga.gov.au/?prefix=baseline/). Use the collection that matches the polarisation required for your analysis. 

* [ga_s1_nrb_iw_vv_1/](https://data.dea.ga.gov.au/?prefix=baseline/ga_s1_nrb_iw_vv_1/) 
* [ga_s1_nrb_iw_vv_vh_1/](https://data.dea.ga.gov.au/?prefix=baseline/ga_s1_nrb_iw_vv_vh_1/) 
* [ga_s1_nrb_iw_hh_1/](https://data.dea.ga.gov.au/?prefix=baseline/ga_s1_nrb_iw_hh_1/) 
* [ga_s1_nrb_iw_hh_hv_1/](https://data.dea.ga.gov.au/?prefix=baseline/ga_s1_nrb_iw_hh_hv_1/) 
* [ga_s1_nrb_iw_static_1/](https://data.dea.ga.gov.au/?prefix=baseline/ga_s1_nrb_iw_static_1/) 

## Data coverage

Note that due to data availability there is not complete coverage for every year of this product. 
Please see the figure below and use [Explorer](https://explorer.dea.ga.gov.au/products) to understand the coverage for a given time and location.

:::{figure} /_files/cmi/s1_annual_coverage.* :alt: Coverage map of Sentinel-1 SAR data over Australia

## Using the data 

Backscatter (`gamma0`, or $\gamma^0$) is supplied in linear power. To convert valid positive values to decibels, use $10 \times \log_{10}(\gamma^0)$. Apply the layover/shadow mask before analysis. Static layers can be used to convert `gamma0` to `beta0` ($\gamma^0 \rightarrow \beta^0$) or `sigma0` ($\gamma^0 \rightarrow \sigma^0$). 

All acquisitions of the same burst are placed on the same grid. This allows a time series to be created without additional image-to-image alignment. Regional analyses may require multiple bursts to be selected and mosaicked. 

**Under construction**

We have notebooks [here](https://github.com/eloise-b/de-sar-sample-data).
