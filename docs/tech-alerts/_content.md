% See the DEA Tech Alerts documentation:
% https://docs.dev.dea.ga.gov.au/public_services/dea_knowledge_hub/tech_alerts_changelog.html

(dec-2026-holiday-support-arrangements)=

## 17 December 2026: Planned service interruptions and support arrangements over the holiday period 

Some Digital Earth Australia (DEA) services will be temporarily unavailable over the holiday period as a precautionary security measure. These planned interruptions will help reduce security risks during a period of limited technical support and system monitoring. 

### Latest updates

| Date  | Update  |
|---|---|
| 17 December 2026  | Australian National Spectral Database and Daily SatPaths are now offline. These services will be back online on the 18 January 2027. |
| 18 December 2026  | DEA Sandbox is now offline. It will be back online on the 7 January 2027.  |
| 24 December 2026  | DEA Explorer is now offline. It will be back online on the 5 January 2027. |

### Affected services

The following services will be temporarily unavailable: 

| Service  | Unavailable  |
|---|---|
| [Australian National Spectral Database](/data/product/australian-national-spectral-database/)  | 17 Dec 2026 – 18 January 2027 |
| [Daily SatPaths](/data/product/daily-satpaths-beta/)  | 17 Dec 2026 – 18 January 2027 |
| [DEA Explorer (including STAC API)](/guides/setup/explorer_guide/) | 23 Dec 2026 – 5 January 2027  |
| [DEA Sandbox](/guides/setup/Sandbox/sandbox/) | 18 Dec 2026 – 7 January 2027 |

All dates are inclusive. 

Users will be unable to access these services during the specified periods. Services are expected to be restored following their respective shutdown periods, subject to technical checks. 

Most DEA products, data and online services will remain available throughout the holiday period, although some data updates may be delayed. 

For reliable access to the latest available satellite imagery, use: 

* [Sentinel-2 Near-Real-Time](https://communication.ga.gov.au/link/id/zzzz6b232e76eef3a555Pzzzz61dd09825c25b304/page.html)
* [Landsat-9 Near-Real-Time](https://communication.ga.gov.au/link/id/zzzz6b232e76f0c35721Pzzzz61dd09825c25b304/page.html) 

### Support arrangements

DEA will have limited support available from **Wednesday 16 December 2026 to Sunday 17 January 2027**. 

| Period  | Support availability  |
|---|---|
| 16–24 December 2026   | Limited technical support |
| 25 December 2026 – 4 January 2027  | No technical support  |
| 5–17 January 2027  | Limited technical support  |

Responses to enquiries may take longer than usual during this period. 

## 11 Dec 2026: Alchemist software stack upgrade

:::{include} ../_components/tech-alert-dec-2026-alchemist-upgrade.md
:::

(oct-2026-sandbox-environment-upgrade)=

## 20 Oct 2026: Sandbox environment upgrade

The [Digital Earth Australia Sandbox](/guides/setup/Sandbox/sandbox/) environment upgrade provides access to updated package functionality, ongoing support and performance improvements that may make some notebooks and workflows run faster and feel more responsive.

### Action required

If you rely on specific package versions, custom notebooks or existing workflows, review the package changes below and assess any impacts to notebooks, scripts or workflows. 

JupyterLab sessions use the environment that was available when the session started. To access the updated packages and new module, start a new JupyterLab session: 

**File** &gt; **Hub Control Panel** &gt; **Stop My Server** &gt; **Start My Server**.

### Key package updates

| Package | Previous version | Upgrade version |
|---|---|---|
| Python | 3.10 | 3.12 |
| odc-stats | 1.9 | 1.9.13 |
| hdstats | 0.1.8.post1 | 0.2.1 |
| dask | 2025.7.0 | 2025.10.0 |
| distributed | 2025.7.0 | 2025.10.0 |
| odc-algo | 1.1.1 | 1.2.2 |
| odc-geo | 0.5.0rc1 | 0.5.3 |

### New module

| Module | Description |
|---|---|
| scikit-fmm | Distance and travel-time analysis across raster datasets |

A complete list of package and version changes is available on GitHub: [Release 2.2.1](https://github.com/GeoscienceAustralia/dea-sandbox/releases/tag/2.2.1)

If you have any questions, contact [Earth.Observation@ga.gov.au](mailto:Earth.Observation@ga.gov.au)

## 3 Sep 2026: Long-term solution for atmospheric water vapour ARD

:::{include} ../_components/tech-alert-sep-2026-ecmwf-long-term-solution.md
:::

## 27 Aug 2026: DEA Explorer "API key required" message on basemap (Resolved)

DEA Explorer is displaying an "API key required" message on the basemaps that it uses on its pages such as this one: [ga_s2am_ard_3](https://explorer.prod.dea.ga.gov.au/products/ga_s2am_ard_3/2026/8/16)

This does **not** affect the functionality of the DEA Explorer and it does **not** affect any data within Digital Earth's data products. It only affects the display of the basemap on the DEA Explorer website. This basemap is provided by an external provider (CARTO).

We are currently working to fix this issue.

## 3 Jul 2026: Minor correction to outdated and conflicting grid references in DEA Maps, summary files

![The DEA Summary Product Grid (Collection 3, expanded) as seen on DEA Maps.](/_files/tech-alerts/2026-07-03-DEA-Maps-grid.jpeg)

On 3 July 2026, the Landsat C3 grid file will be briefly offline to allow minor updates to certain outdated grid references on [DEA Maps](https://maps.dea.ga.gov.au/#share=s-myWqsAEYxmS0WbtpAN2mWdVlcTw) and summary files.

This process will replace the existing Landsat C3 grid file with a corrected version while live outdated and incorrect grids from AWS S3 will be decommissioned.  

DEA will implement a formal patch to correct erroneous grid information across the expanded grid.

These minor updates will take place on 3 July 2026.

Users should not expect major disruptions. The invalid versions will be removed and replaced with correct variants within a window of a few minutes. 
 
Steps have been taken to ensure the Knowledge Hub links remain valid and that existing URLs are pointing to correct and up-to-date files.  
 
The following summary files will be decommissioned and archived: 

* **ga_summary_grid_c2.geojson**  
* **ga_summary_grid_c3.geojson**
* **ga_summary_grid_c3_expanded.geojson**

Most users will not need to take any action. Users with systems / services pointing to the URIs for the following summary files: 

* **ga_summary_grid_c2.geojson**
* **ga_summary_grid_c3.geojson**
* **ga_summary_grid_c3_expanded.geojson**

will need to update to point to **ga_summary_grid_landsat_c3.geojson**

[View the Tech Alert](https://communication.ga.gov.au/landsat-c3-updates)

## 9 Jun 2026: DEA Sandbox environment Python packages and software upgraded

On 9 June 2026, the DEA Sandbox environment was upgraded to include new Python packages and software.

The upgrade provides users with access to new versions of core python packages, as well as Digital Earth-produced tools that support analysis of our archive of satellite data. It will allow users to make use of newly released features, improving the user experience on the DEA Sandbox.

The [Tech Alert](https://communication.ga.gov.au/link/id/zzzz6a1e650093057106Pzzzz6567c8b713b5b826/page.html) contains the details of which packages were updated, which new packages are available, and how to load the new environment.

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz6a1e650093057106Pzzzz6567c8b713b5b826/page.html)

## 2 Jun 2026: (On 9 Jun 2026) DEA Sandbox environment Python packages and software upgrade

**On 9 June 2026**, the DEA Sandbox environment will be upgraded to include new Python packages and software.

The upgrade will provide users with access to new versions of core python packages, as well as Digital Earth-produced tools that support analysis of our archive of satellite data. It will allow users to make use of newly released features, improving the user experience on the DEA Sandbox.

This process will include major updates to the following packages:

* **datacube** (1.8.19 to 1.9.10)
* **numpy** (1.26.4 to 2.2.6)
* **geopandas** (0.14.4 to 1.1.1)
* **xarray** (2024.9.0 to 2025.6.1)
* **odc-stac** (0.3.10 to 0.4.0)
* **odc-geo** (0.4.8 to 0.5.0rc1)
* **dea-tools** (0.3.5 to 0.4.10)

The following new packages will also be available:

* **geomad** (tools for generating geometric median composites, replacing legacy odc-algo implementation)
* **eo-tides** (tools for combining tide modelling with satellite data)
* **LightGBM** (high performance gradient boosting framework)
* **shap** (tools for explaining machine learning models)
* **pyogrio** (high performance vector reading and writing)

Note that Python will remain unchanged at version 3.10.

For a complete list of packages and versions that will be included in the new Sandbox environment, see the [detailed list on Github](https://github.com/GeoscienceAustralia/dea-sandbox/pull/329#issuecomment-4503997539).

The new environment will be available automatically upon login from COB 9 June.

If a Jupyterlab session is still running during the switch it will be unaffected and continue to use the older environment until the next time a session is started.  If you wish to start a new session to ensure the new environment is loaded, this can be done within a Jupyterlab session by clicking:

**File** &gt; **Hub Control Panel** &gt; **Stop My Server** &gt; **Start My Server**

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz6a1e650093057106Pzzzz6567c8b713b5b826/page.html)

## 15 May 2026: Interim ARD processing issue resolved; DEA has integrated ECMWF data into atmospheric correction workflows

![](/_files/tech-alerts/DEA_TA_fractional_cover_Dalby_Qld_630.jpg)

<figure>
    <figcaption>Farmland (red and purple) and forest (green) near Dalby, Queensland, seen through DEA Fractional Cover.</figcaption>
</figure>

Digital Earth Australia (DEA) has successfully integrated [European Centre for Medium-Range Weather Forecasts (ECMWF)](https://www.ecmwf.int/) datasets into our products to fix a critical atmospheric correction dependency in our final‑quality surface reflectance products.

DEA historically relied on NOAA NCEP/NCAR Reanalysis 1 water vapour data as a third-party input for data corrections.

While that dataset has been discontinued, we have now incorporated the ECMWF datasets into DEA analysis ready data (ARD) as we continue to investigate a long-term replacement.

This issue was first flagged in a [DEA Tech Alert issued 2 April](https://communication.ga.gov.au/pub/pubType/EO/pubID/zzzz69cdbd8d27eed619/interface.html), indicating interim data processing would be begin 9 April.

DEA has now successfully integrated ECMWF into our workflows to provide an immediate continuation of final-maturity processing.

Atmospheric water vapour is a key input to radiative transfer models used to produce DEA ARD.

Products that have been restored include:

* [Landsat and Sentinel 2 Analysis Ready Data (ARD)](/data/category/dea-surface-reflectance/)
* [DEA Water Observations (Landsat)](/data/product/dea-water-observations-landsat/)
* [DEA Fractional Cover (Landsat)](/data/product/dea-fractional-cover-landsat/)
* [DEA Waterbodies (Landsat)](/data/product/dea-waterbodies-landsat/)
* [DEA Fuel Moisture Content (Sentinel 2)](/data/product/dea-fuel-moisture-content/)

Affected products will continue to be backfilled to the beginning of the outage period.

When a suitable long-term replacement water vapour dataset has been selected, we will advise DEA users of how we intend to incorporate it into our data collection.

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz6a0685cb39a76258Pzzzz6567c8b713b5b826/page.html)

## 15 May 2026: Digital Atlas DEA Coastlines layer changes and new 2025 data

:::{include} ../_components/tech-alert-may-2026-dea-coastlines.md
:::

## 30 Apr 2026: DEA coastal products &mdash; annual update now available

![](/_files/tech-alerts/DEA_Coastlines_-_1988-2025_-_Cervantes_WA_-_Annual_coastline_data_showing_37_years_of_coastal_change.png)

<figure>
    <figcaption>DEA Coastlines showing Cervantes, WA with annual coastline data of 37 years of coastal change (1988-2025).</figcaption>
</figure>

The latest annual product update is now available for the following DEA coastal products:

* [DEA Coastlines](/data/product/dea-coastlines/) &mdash; 2025 annual data
* [DEA Intertidal](/data/product/dea-intertidal/) &mdash; 2024 annual data
* [DEA Tidal Composites](/data/product/dea-tidal-composites/) &mdash; 2024 annual data

These annual updates support year-to-year comparison of shoreline and coastal change, including in areas with rapid or significant coastal dynamics.

![](/_files/tech-alerts/DEA_Intertidal_-_2024_-_Arnhem_Land_Northern_Territory_-_Intertidal_elevation.png)

<figure>
    <figcaption>DEA Intertidal shows Arnhem Land, Northern Territory in 2024 using Intertidal Elevation layer.</figcaption>
</figure>

DEA users now have access to the latest annual coastal data, with 2025 Coastlines and 2024 Intertidal and Tidal Composites available for analysis and comparison.

The Intertidal and Tidal Composites products continue to be generated using a three-year rolling window (this release draws on 2023–2025 observations) to provide the best view of the median year, 2024. This supports robust year-to-year assessment of Australia’s dynamic coastal environments.

![](/_files/tech-alerts/DEA_Tidal_Composites_-_2024_-_Cambridge_Gulf_Western_Australia_-_False_colour_view_of_high_tide_flooding.png)

<figure>
    <figcaption>DEA Tidal Composites false colour view of the Cambridge Gulf, Western Australia in 2024 showing high tide flooding.</figcaption>
</figure>

Together, these updates provide a nationally consistent view of Australia’s coastlines and align coastal datasets with DEA’s annual terrestrial data cycle, helping users confidently monitor and compare change across land, water and coastal zones.

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz69f2e31c01f73761Pzzzz6567c8b713b5b826/page.html)

## 30 Apr 2026: DEA Terrestrial products &mdash; 2025 annual update now available

![](/_files/tech-alerts/lake_eyre_l4_animation_630x400.gif)

<figure>
    <figcaption>DEA Land Cover classification (level 4) for 2025 showing Lake Eyre filling up with water following record breaking rainfall in the 2024-25 wet season, across Central Australia’s Channel Country.</figcaption>
</figure>

Digital Earth Australia (DEA) delivers refreshed 2025 annual data for a suite of terrestrial and inland water products, ensuring they reflect the most recent full calendar year of observations and remain consistent across the DEA product catalogue.

The terrestrial products included in the 2025 annual product update are:

* [DEA Fractional Cover Percentiles](/data/product/dea-fractional-cover-percentiles-landsat/)
* [DEA Geometric Median and Median Absolute Deviation (GeoMAD)](/data/product/dea-geometric-median-and-median-absolute-deviation-landsat/)
* [DEA Land Cover](/data/product/dea-land-cover-landsat/)
* [DEA Tasseled Cap Percentiles](/data/product/dea-tasseled-cap-percentiles-landsat/)
* [DEA Water Observation (annual and seasonal summary)](/data/product/dea-water-observations-statistics-landsat/)
* [DEA Water Observation Multi-Year Summary](/data/product/dea-water-observations-statistics-landsat/)
* [DEA Mangroves](/data/product/dea-mangroves/)

![](/_files/tech-alerts/DEA_GeoMAD_false_colour_G_S1_NIR.gif)

<figure>
    <figcaption>A DEA GeoMAD false colour (short wave infrared, near infrared, and green band) animation of Central Australia's Channel Country enhancing contrast in vegetation, water, and bare surfaces to highlight greening between 2024 and 2025 after record rainfall.</figcaption>
</figure>

DEA users now have access to 2025 calendar year data across DEA’s core terrestrial and inland water products, reflecting the most recent full year of satellite observations.

These updated datasets support consistent, year‑to‑year analysis of Australia’s land and inland water environments, helping users monitor change, compare trends over time, and apply the latest information with confidence.

By refreshing these products on an annual cycle, DEA continues to provide a nationally consistent foundation for land and water analysis, aligned across the broader DEA product catalogue.

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz69f2bd4eb04f7853Pzzzz6567c8b713b5b826/page.html)

## 29 Apr 2026: Patching of misclassified data for DEA Mangroves and DEA Land Cover

:::{include} ../_components/tech-alert-2026-patching-misclassified-data.md
:::

## 15 April 2026: Upcoming updates to DEA Water Observations Multi-Year, Mangroves and Land Cover summary products

As part of Digital Earth Australia’s (DEA) planned 2025 annual product update in the coming weeks, [DEA Water Observations Multi-Year Summary data](/data/product/dea-water-observations-statistics-landsat/) will be made available to include an additional two years of data. The existing version will be replaced with the expanded time series.

Additionally, the [DEA Mangroves](/data/product/dea-mangroves/) and [Land Cover](/data/product/dea-land-cover-landsat/) products will have an update to **Tile x28y46** on the West Australian coast as a classification error was identified. Some areas of ocean in this tile were misclassified as mangroves and will be corrected in the historical records.

These updates are expected to take place during the **week of 27 April 2026**, alongside DEA’s 2025 annual product update.

No action is required; temporary disruptions could be experienced to the DEA Water Observations Multi-Year Summary, DEA Land Cover and Mangroves products during the data transition period.

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz69deeb5f9e03e642Pzzzz6567c8b713b5b826/page.html)

## 2 Apr 2026: Interim Processing Approach to Digital Earth ARD Dataset

**What’s happening?**

Digital Earth Australia (DEA)’s Landsat and Sentinel 2 [Analysis Ready Data (ARD) products](/data/category/dea-surface-reflectance/) currently use third party datasets to correct the data for Australian conditions. A dataset used in this correction - the National Oceanic and Atmospheric Administration’s NCEP/NCAR Reanalysis 1 water vapour dataset has been discontinued.

To address this the Digital Earth team will be incorporating the European Centre for Medium Weather Forecast (ECMWF) data source into its ARD corrections, which has been assessed and found suitable as an alternative source of water vapour data. This action will provide Digital Earth the time to undertake an assessment of other data sources to identify the long-term solution.

DEA derivative data products will experience an interruption in service while ECMWF is incorporated into our processing pipelines. The products that will be affected include:

* [DEA Water Observations (Landsat)](/data/product/dea-water-observations-landsat/)
* [DEA Fractional Cover (Landsat)](/data/product/dea-fractional-cover-landsat/)
* [DEA Waterbodies (Landsat)](/data/product/dea-waterbodies-landsat/)
* [DEA Fuel Moisture Content (Sentinel 2)](/data/product/dea-fuel-moisture-content/)

**DEA ARD dataset maturity**

DEA ARD data will continue to be produced until a suitable alternative water vapour dataset is available. The ARD correction will continue to be applied to DEA data using a pre-calculated climatology, which is currently used in the “near-real time” (NRT) ARD products.

Data produced using this climatology will be flagged with the “interim” maturity flag to make it easy to identify in metadata. More information about DEA dataset maturity [can be found here](/guides/reference/dataset_maturity_guide/).

Once the ECMWF data is incorporated into our processes, the interim flagged data will be reprocessed, and a “final” maturity product will be produced using this data source.

DEA’s downstream data products will only be processed from “final” quality data and will experience a disruption in production while this activity is underway.

**When’s it happening?**

DEA Landsat and Sentinel 2 ARD products will begin to see production of “interim” data from 9 April 2026.

Once this occurs, the impacted DEA derivative products listed will stop updating.

At this stage, we anticipate that ARD corrections using ECMWF will resume by early May 2026. We will notify DEA users with a Tech Alert when available.

Once a suitable long-term replacement water vapour dataset is available, we will advise DEA users of how we intend to incorporate it into our data collection.

**What action do you need to take?**

No action by users is required.

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz69cdf18461773486Pzzzz6567c8b713b5b826/page.html)

## 3 Mar 2026: Redundant Sentinel-2 Near Real Time data removed

![](/_files/tech-alerts/2026-03-03-nrt-data-removed.jpeg)

<figure>
    <figcaption>The DEA Landsat and Sentinel tile grids showing redundant tiles that have been removed circled in red.</figcaption>
</figure>

Digital Earth Australia (DEA) has removed more than 87,000 redundant Near-Real Time (NRT) data tiles from our Surface Reflectance data to ensure consistency within the definitive DEA tile set.

NRT is the [rapid dataset maturity level](/guides/reference/dataset_maturity_guide/) produced within 48 hours of image capture, but it is considered of lower quality than our final Anaysis Ready Data (ARD) products. These NRT data are later converted to the definitive or ‘final’ maturity level when high quality ancillary data is available.

To better manage our data and improve system processing we have begun cleaning up these redundant packets that have been superseded by the final definitive data.

During this process we have identified NRT that are not available in the final datasets, as well as tiles in the definitive datasets that are not available in NRT.

To address this we have removed redundant Sentinel-2 tiles in the NRT processing only, leaving the definitive tile set in place.

We have also updated the processing tile sets for Landsat and Sentinel-2 and synchronised the [NCI](https://explorer.nci.dea.ga.gov.au/products) and [AWS](https://explorer.dea.ga.gov.au/products) processing so both services now work off the same core tile set.

For the Landsat tile set there will be additional tiles processed to AWS while for Sentinel-2 some tiles will be removed as well as some tiles added. This will result in a net reduction in the number of tiles processed to AWS, and a minor net-gain for NCI. The majority of the NRT tiles are over the ocean and deemed unlikely to include relevant EO data.

By removing the old NRT data and synchronising NCI and AWS tile processing we will provide better overall data management and consistency across these DEA services.

This process has been completed and we will continue to monitor the changes into the near future.

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz69a66543ec0f4562Pzzzz6567c8b713b5b826/page.html)

(s2a-re-enabled-tech-alert)=

## 3 Mar 2026: New Sentinel-2A ARD made available after mission continuation

DEA has reenabled Sentinel-2A (S2A) data following the European Space Agency (ESA) announcing in early 2025 the satellite mission [will continue in a modified orbit adjacent to Sentinel-2B (S2B)](https://dataspace.copernicus.eu/news/2025-1-27-sentinel-2a-exceptional-temporary-extension-campaign-starting-march-2025).

This extended campaign includes a unique tandem acquisition period between January and March 2026. This will allow the two satellites to capture scenes in nearly identical conditions, further enhancing radiometric performance and consistency. You can read more at the [Copernicus Data Space Ecosystem website](https://dataspace.copernicus.eu/news/2025-12-19-sentinel-2a-and-sentinel-2b-tandem-acquisitions) and [here](https://sentiwiki.copernicus.eu/web/s2-mission).

The current estimate of the S2A datasets to be added to the collection as of 09/02/2026 is around 28,000. For comparison, the numbers of Sentinel-2B and Sentinel-2C datasets for the same period are 66,011 and 63,449 respectively.

Sentinel-2A has been collecting data for nearly 12 months. This data will now be added to our ARD collection.

The additional S2A datasets are now available. You can now see the temporary tandem acquisitions of S2A and S2B swaths on [DEA Maps](https://maps.dea.ga.gov.au/#share=s-t7l2lP0FPHEW2eWsC9a6ez4AupT).

Even though Sentinel-2A is now on the modified orbit following Sentinel-2B, the orbital parameters of the satellite remain largely unchanged.

DEA users with existing workflows consuming Sentinel-2B and Sentinel-2C data should not see any impact, and no further action should be required. However, users running automatic workflows that are not filtering out Sentinel-2A data may see an uptick in data volume as we process and publish our Sentinel-2A data backlog.

If you do not want to process these S2A data in your workflows, please make sure to exclude them.

[View the Tech Alert](https://communication.ga.gov.au/link/id/zzzz69a66543ec0f4562Pzzzz6567c8b713b5b826/page.html)

## Summary of DEA Tech Alerts 2025

The following Tech Alerts were posted to this page in the previous year. To read these, [view DEA Tech Alerts 2025](/tech-alerts/2025/).

| Date&nbsp;posted | Title of Tech Alert |
|---|---|
| 18 Dec 2025 | Shutdown period (Resumed) |
| 17 Dec 2025 | New release &mdash; Digital Earth Australia Coastal Ecosystems |
| 19 Nov 2025 | The Landsat 9 satellite outage 17&ndash;23 October 2025 (Resolved) |
| 18 Nov 2025 | Digital Earth access to Landsat 8 and 9 data restored |
| 20 Oct 2025 | Landsat production currently impacted by outage (Resolved) |
| 14 Oct 2025 | New release &mdash; DEA Fuel Moisture Content |
| 14 Oct 2025 | DEA Sandbox access update |
| 2 Oct 2025 | US Government Shutdown Impact: Geoscience Australia’s Digital Earth not currently experiencing any disruption to services |
| 10 Sep 2025 | DEA Land Cover continental mosaics |
| 10 Sep 2025 | Old product versions being deprecated soon |
| 10 Sep 2025 | DEA data in the Digital Atlas of Australia |
| 26 Jun 2025 | Tech Alert |
| 23 May 2025 | NOAA-19-derived DEA Hotspots discontinued from 16 June 2025 |
| 21 May 2025 | DEA Waterbodies 3.0 |
| 15 May 2025 | DEA Intertidal 2.0.0 released incorporating 2023 data |
| 15 May 2025 | DEA Tidal Composites released |
| 1 May 2025 | Missing Sentinel-2C data on AWS datacube is being restored |
| 30 Apr 2025 | DEA Coastlines 3.0 and 2024 data are now available |
| 30 Apr 2025 | DEA Terrestrial products 2024 calendar year updates now available |
| 22 Apr 2025 | DEA Sandbox technical review update |
| 22 Apr 2025 | STAC API/Explorer |
| 4 Apr 2025 | URGENT: The DEA Sandbox is offline until further notice (Resolved) |
| 3 Apr 2025 | URGENT: DEA Sandbox will be offline from 4pm Friday 4 April 2025 until further notice (Resolved) |
| 1 Apr 2025 | NOAA-21 Hotspots will be integrated with other VIIRS Sensors from 8 April |
| 20 Mar 2025 | DEA Sentinel-2C data now operational   |
| 20 Mar 2025 | s2cloudless cloud mask data reprocessed |
| 13 Mar 2025 | Landsat near-real-time (NRT) data outage (Resolved) |
| 12 Mar 2025 | Landsat near-real-time (NRT) data outage (6 March to the present) due to planned USGS maintenance and a subsequent issue |
| 5 Mar 2025 | Shift in origin point of DEA Summary Product Grid |
| 5 Mar 2025 | Version 2.0.0 of DEA Land Cover released |
| 20 Feb 2025 | DEA near-real-time data not up-to-date |
| 20 Feb 2025 | DEA Sandbox unplanned outage (Resolved) |
| 21 Jan 2025 | Sentinel-2A data switching over to Sentinel-2C |
| 8 Jan 2025 | DEA Maps data not up-to-date (Resolved) |

