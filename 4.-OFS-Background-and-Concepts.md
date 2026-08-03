This page covers the background concepts you need to run and interpret the skill assessment: what the Operational Forecast Systems (OFS) are, how nowcasts and forecasts work, the skill assessment run modes, model file formats and retention schedules, vertical datums, and observation data sources.

## Table of contents

- [The four skill assessment modules](#the-four-skill-assessment-modules)
- [Nowcasts, forecasts, and skill assessment modes](#nowcasts-forecasts-and-skill-assessment-modes)
  - [Supported OFS](#supported-ofs)
  - [Run modes](#run-modes)
  - [Forecast horizon skill add-on](#forecast-horizon-skill-add-on)
- [OFS data formats and data retention schedules](#ofs-data-formats-and-data-retention-schedules)
- [Water level vertical datums](#water-level-vertical-datums)
- [1D observation data sources](#1d-observation-data-sources)
- [2D observation data sources](#2d-observation-data-sources)

## The four skill assessment modules

The skill assessment consists of four main modules, each built on modular Python scripts that operate in a pipeline:

👉 __Retrieve observations__, including water level, water temperature, salinity, current velocity, and sea ice concentration from NOAA, USGS, and NDBC stations;

👉 __Process OFS model output__, including nowcasts and forecasts of the oceanographic variables listed above, to match user inputs for time span and location;

👉 __Assess OFS model skill__ against observational data, using skill statistics such as root mean square error, bias, and correlation coefficients;

👉 __Visualize results__ in interactive plots, with time series of model output compared to observations, as well as boxplots of each time series and maps of 2D statistics.

The general skill assessment workflow is illustrated below, with inputs to and outputs from each module.

![general_flow](images/generalized_flowchart.png)

## Nowcasts, forecasts, and skill assessment modes

Each OFS provides guidance over two distinct time periods: a **nowcast** and a **forecast**. Nowcasts and forecasts are predictions about the past, present, and future states of water levels, currents, salinity, temperature, and ice concentration. A nowcast incorporates recent (and often near real-time) observed meteorological and oceanographic data, and covers the period of time from the recent past (e.g., the past few days) to the present. It can also make predictions for locations where observational data are not available. A forecast, on the other hand, incorporates meteorological and oceanographic forecasts to make predictions into the future for times where observational data will not be available. A forecast is usually initiated by the results of a nowcast.

Each OFS runs at specific times each day. For example, the Chesapeake Bay OFS (CBOFS) runs four times each day, at 00Z, 06Z, 12Z, and 18Z. For each of these four model cycles, CBOFS produces nowcast guidance from 6 hours prior to the cycle hour up to the cycle hour, and forecast guidance from the cycle hour to a maximum forecast horizon 48 hours after the cycle hour. For a CBOFS 12Z model cycle, for instance:

![Model cycles](images/model_cycles_color.png)

### Supported OFS

Different OFSs can have different model cycle times for each day, and different forecast guidance lengths. For example, the West Coast OFS (WCOFS) has only one model cycle each day at 03Z, and provides forecast guidance out to +72 hours. The Lake Erie OFS (LEOFS) has four cycles each day at 00Z, 06Z, 12Z, and 18Z, and provides forecast guidance out to +120 hours. All OFS supported by the skill assessment package are listed in the table below, along with model cycles and maximum forecast horizons.

|OFS|Region|Daily model cycle hours (UTC)|Max forecast horizon (hours)|
|:---|:---|:---|:---|
|CBOFS|Chesapeake Bay|00, 06, 12, 18|48|
|CIOFS|Cook Inlet|00, 06, 12, 18|48|
|DBOFS|Delaware Bay|00, 06, 12, 18|48|
|GoMOFS|Gulf of Maine|00, 06, 12, 18|72|
|LEOFS|Lake Erie|00, 06, 12, 18|120|
|LMHOFS|Lake Michigan & Huron|00, 06, 12, 18|120|
|LOOFS|Lake Ontario|00, 06, 12, 18|120|
|LOOFS2|Lake Ontario (next-gen)|00, 06, 12, 18|120|
|LSOFS|Lake Superior|00, 06, 12, 18|120|
|NECOFS|Northeast Coastal|00, 06, 12, 18|72|
|NGOFS2|Northern Gulf of America|03, 09, 15, 21|48|
|SECOFS|Southeast Coastal|00, 06, 12, 18|48|
|SFBOFS|San Francisco Bay|03, 09, 15, 21|48|
|SSCOFS|Salish Sea & Columbia River|03, 09, 15, 21|72|
|STOFS-2D-Global|Global|00, 06, 12, 18|180|
|STOFS-3D-ATL|Atlantic Basin|12|96|
|TBOFS|Tampa Bay|00, 06, 12, 18|48|
|WCOFS|West Coast|03|72|

The skill assessment was recently extended to cover several newer systems: the 3D Surge and Tide OFS for the Atlantic Basin (STOFS-3D-ATL), the 2D global Surge and Tide OFS (STOFS-2D-Global), the Northeast Coastal OFS (NECOFS), the Southeast Coastal OFS (SECOFS), and the next-generation Lake Ontario OFS (LOOFS2).

### Run modes

The skill assessment can run within or across model cycles in three different modes: forecast_a, forecast_b, and nowcast. All modes can be run individually or together (i.e., you can specify more than one mode when starting a skill assessment run), but at least one mode input is required (see [Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment)).

|Mode|Explanation|
|:---|:---|
|forecast_a|uses OFS forecast output for one complete user-selected forecast cycle. The start and end dates correspond to the start and end of a model forecast cycle.|
|forecast_b|uses OFS forecast output between user-selected start and end dates. The forecast output is stitched together from successive forecast cycles to make a time series of arbitrary lengths, and the start and end dates do not need to correspond to model cycles.|
|nowcast|uses OFS nowcast output between user-selected start and end dates. The nowcast output is stitched together from successive nowcast cycles to make a time series of arbitrary lengths, and the start and end dates do not need to correspond to model cycles.|

The most commonly used skill assessment modes are nowcast and forecast_b. Nowcast and forecast_b modes can easily be run together, and no information regarding forecast cycles is needed to run them -- you only need to input the OFS, a start date, and an end date. Between the start and end date, nowcast time series are built by concatenating all available nowcast output from successive model cycles. Forecast time series -- using forecast_b mode -- are built by concatenating the first 6 hours of successive model forecast cycles, until the end date is reached. CBOFS, for example, has a model forecast cycle every 6 hours at 00, 06, 12, and 18Z with a maximum forecast horizon of 48 hours. A CBOFS forecast time series, starting at 00:00Z, would therefore be the first 6 hours of the 00Z cycle, then the first 6 hours of the 06Z cycle, then the first 6 hours of the 12Z cycle – and so on.

For forecast_a, you input the OFS, start date, and model cycle to run the skill assessment. The end date is an optional user input and is determined by the OFS forecast horizon. For example, CBOFS has a forecast horizon of 48 hours. A CBOFS skill assessment run for the 06Z cycle on 01/01/2025 would have an automatic end date of 06Z 01/03/2025, as that is the end of the model forecast cycle.

Forecast_a, therefore, has a hard, pre-defined end date, while forecast_b and nowcast have flexible, user-selected end dates. When running forecast_b and/or nowcast together with forecast_a, this causes a conflict. **The conflict is resolved by defaulting to the forecast_a end date for all run modes.**

### Forecast horizon skill add-on

As mentioned above, forecast_b mode builds model time series by concatenating successive model forecast cycles between a start and end date. As a result, the maximum forecast horizon that is assessed for any OFS is equal to the time difference between successive model cycles, and forecast horizons beyond that are not assessed.

An optional add-on to forecast_b mode, called horizon skill, allows the assessment of *all* model forecast cycles and horizons that temporally overlap with a single set of observations, in addition to the standard forecast_b mode. During a given day, for example, there can be up to 20 overlapping model forecast cycles available to compare to a single set of station observations. The horizon skill option retrieves all of them, and compares the different overlapping model cycles (and overlapping forecast horizons) to the same set of observations. Then, it generates additional skill statistics plots, including RMSE and mean error for each model cycle, that are summarized in the [1D Output Reference](1D-Output-Reference#forecast-horizon-skill-outputs). This overlap approach can more broadly assess how each OFS model is performing on any given day across different cycles and horizons, rather than focusing on a particular model cycle or horizon. It is important to note, however, that forecast horizons are collected and binned from multiple different model forecast cycles.

There are a few limitations to using the forecast horizon skill option:
1) A temporal range of 2 days or less between the skill assessment's start and end date must be used to minimize run-time and resource usage. If the range is longer, the horizon skill option is automatically disabled (with an error logged) and the run continues without it. Future updates are aimed at increasing this time window to weeks and months.
2) It works with forecast_b mode only.
3) Model station files are supported, but not field files, as field files are too large and do not provide sufficient temporal resolution (see [OFS data formats](#ofs-data-formats-and-data-retention-schedules) for an explanation of field versus station files).

The horizon skill option can be enabled by using the `-hs` input argument when calling the skill assessment. For syntax details, see [Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment).

## OFS data formats and data retention schedules

Nowcast and forecast OFS output is available in multiple data formats. The two primary formats -- and the ones used by the skill assessment -- are 'field' files and 'station' files. Field files contain two- or three-dimensional arrays containing spatially distributed model output, with hourly time resolution. Station files contain one-dimensional time series of model output _at selected locations within an OFS_, with 6-minute time resolution.

In terms of the skill assessment software, the functional differences between field and station file formats are:
* **Field files** have 3D model output (latitude x longitude x depth) in a grid across the entire OFS domain, and can be matched with any observation station locations. But they are generally larger in file size and more cumbersome to work with -- the skill assessment runs more slowly with field files than with station files. Field files are required for 2D analysis in the skill assessment.
* **Station files** have 1D time series output only at selected locations within an OFS, which cannot always be matched with all available observation station locations. However, station files are much smaller in size, more nimble to work with, and have a higher 6-minute time resolution. The 1D skill assessment can be run up to 10x faster with station files compared to field files. Station files cannot be used for 2D skill assessment.

When using the skill assessment software, the user can choose which file format and which 'cast' (nowcast or forecast) to use. Note that field and station files are supported for all OFS except STOFS-3D-ATL, which currently only runs with field files, and STOFS-2D-Global, which currently only runs with station files.

Note that OFS model data, depending on file type and 'cast', has specific data retention time periods, after which the data will no longer be available. Data retention times are listed below. The time periods are relative to today's date.

||Nowcast|Forecast|
|:---|:---|:---|
|__Field files__|2 years|60 days|
|__Station files__|>5 years|>5 years|

## Water level vertical datums

When running the skill assessment, a vertical datum for water levels is a required input (see [Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment)). The same vertical datum is applied to both observed and modeled water levels to ensure an apples-to-apples comparison.

For observed water levels, whenever possible, data is downloaded using an API that supports datum conversions. CO-OPS water level stations, for example, can reference water levels to many different tidal and geodetic datums prior to download, and thus no local conversion within the skill assessment is needed. Other water level data, such as from USGS stations, is often available in a single pre-defined datum. In that case, if the station-provided datum is different from the datum input by the user, the water level data is converted in the skill assessment. Conversions between datums are made using the [coastalmodeling-vdatum](https://github.com/oceanmodeling/coastalmodeling-vdatum) package.

For modeled water levels, datum conversions are made on-the-fly using netCDF files that contain a 2D grid of conversion factors for a variety of datums including MLLW, MLW, MHW, NAVD88, and xgeoid20b. These netCDF files are available for every OFS (titled `{OFS}_vdatums.nc`) on the [NOAA Open Data Dissemination Amazon S3 bucket](https://noaa-nos-ofs-pds.s3.amazonaws.com/index.html#OFS_Grid_Datum/). If the S3 file cannot be read (e.g., due to network issues or bucket unavailability), the software will attempt to fall back to a local copy of the vdatum file if one is configured (see `local_vdatum` in the [Configuration File Reference](Configuration-File-Reference)). If neither the S3 nor the local file can be loaded, no datum shift is applied and a warning is logged indicating that water level results may be invalid.

The skill assessment also writes a per-station datum conversion report for every run -- see [Datum report for water levels](1D-Output-Reference#datum-report-for-water-levels) in the 1D Output Reference.

## 1D observation data sources

The 1D skill assessment automatically downloads time series of water level, temperature, salinity, and current velocity from NOAA CO-OPS, USGS, NDBC, and CHS (Canadian Hydrographic Service) observation stations that are within the geographic bounds of the user-defined OFS. The user can specify which station providers to use when running the software (see [Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment)), and the default is to include all four. NDBC station retrieval is completed using the [searvey package](https://github.com/oceanmodeling/searvey).

CO-OPS ADCP currents stations report many vertical bins per sensor. The software retrieves every bin's time series, resolves an accurate depth for each (including side-looking / PICS ADCPs via the CO-OPS MDAPI `height_from_bottom` + model bathymetry), and emits one virtual station (`{parent}_b{NN}`) per bin through the entire pipeline (obs → model CTL → paired → plots). See the [CO-OPS ADCP current processing](CO‐OPS-ADCP-current-processing) page for the full workflow and the optional `-cb` flag that lets you pin specific bins and override depths from a CSV.

## 2D observation data sources

Currently, the 2D skill assessment can handle sea surface temperature (SST) only. It automatically downloads hourly L3C SST satellite products for the user-defined OFS, including from GOES-16, GOES-18/West, and/or GOES-19/East. GOES-16 was replaced by GOES-19/East in April 2025, and is only used for skill assessment runs prior to that date. Future updates will include analysis using additional remote sensing products, such as L4 NASA SPoRT, as well as support for current velocity, sea surface height, and salinity.

See [2D Skill Assessment](2D-Skill-Assessment) for how to run the 2D pipeline and what it produces.
