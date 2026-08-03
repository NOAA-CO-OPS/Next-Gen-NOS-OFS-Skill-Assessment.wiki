This page describes every output produced by a [1D skill assessment run](Running-the-1D-Skill-Assessment): control files, plots, time series file formats, skill metrics, maps, forecast-horizon outputs, logging, and the water level datum report.

During a run, the skill assessment creates a 'data' directory to save all skill-related outputs. Within the data directory, outputs are saved in separate sub-directories depending on output type, including 'observations', 'model', 'skill', and 'visual'.

A 'control_files' directory is also created by the skill assessment in your `working directory`. Here, text files list available observation stations for each oceanographic variable (e.g., temperature, salinity, current velocity, and water level), as well as the spatially matched OFS output locations for each variable. **Typically, you do not need to interact with these files,** but they are useful if, for example, you want to know the latitude and longitude of each observation station, or what OFS grid cell spatially corresponds to each observation station.

## Table of contents

- [Inventory and control files](#inventory-and-control-files)
- [Plots](#plots)
- [Station observations time series](#station-observations-time-series)
- [OFS model time series](#ofs-model-time-series)
- [Skill assessment metrics](#skill-assessment-metrics)
- [Skill maps](#skill-maps)
- [Forecast horizon skill outputs](#forecast-horizon-skill-outputs)
- [Logging](#logging)
- [Datum report for water levels](#datum-report-for-water-levels)

## Inventory and control files

`/working_directory/control_files`

During a skill assessment run, the first action taken is to create an inventory of the observation stations, including IDs, names, coordinates, and station providers, that will be used to assess model skill. The inventory file for CBOFS, for example, is called `inventory_all_cbofs.csv`. The stations that are included in the inventory file will vary depending on what options are supplied to the `-so` argument, and what stations have data availability for the stated date range.

The control files are used by the software to match observation stations with model output. During a skill assessment run, a control file is created for each oceanographic variable -- temperature (temp), salinity (salt), water level (wl), and/or current velocity (cu) -- for both observations and model output.

Control file types and naming conventions are:

**{OFS}_{variable}_station.ctl**: control file for observation stations, where {OFS} is the user-selected OFS, and {variable} is the oceanographic variable. For example, `cbofs_wl_station.ctl` would be a control file for CBOFS that lists observation stations for water level (wl). Information about each observation station is split into two rows. An example, with the first entry numbered, from the Salish Sea and Columbia River OFS (SSCOFS) is below.

![Example observation ctl file](images/obs_ctl_example.png)

1. __Station ID__
2. __Station info__, including station ID, variable, OFS, and station provider
3. **Station name**
4. **Latitude & longitude**
5. **Datum shift** (meters) for water level only. Column is assigned 0.0 if no datum shift is needed, 'RANGE' if no conversion is possible because the latitude/longitude are outside of the geographic range of the datum conversion package; and 'UNKNOWN' if no conversion is possible because the provided observation station datum is either unknown or not available to the datum conversion package. For the salinity, temperature, and currents control files, where a datum shift does not apply, the datum shift column is assigned zero.
6. **Observation water depth** in meters below surface. This will always be zero for water level.
7. **User-defined vertical datum**. This column will be assigned zero for non-water level control files where the vertical datum does not apply.

**{OFS}_{variable}_model{_station}.ctl**: control file for model output, where {OFS} is the user-selected OFS, {variable} is the oceanographic variable, and {_station} indicates if the control file was generated using the stations output file format. The {_station} option is left blank if the field file format is used in the skill assessment. For example, `cbofs_wl_model_station.ctl` is a CBOFS control file generated from station files that lists water level model output locations. `cbofs_wl_model.ctl` is a CBOFS control file generated from field files that lists water level output locations. Internally, model control files for field and station file formats both contain the same information and are formatted the same way -- the only difference is the file name. An example control file from SSCOFS using station files is below. Each row contains information on the model location that matches the observation location.

![Example model ctl file](images/mod_ctl_example.png)

1. **For station files, this is the array index of the model time series** that matches the observation station location. **For field files, this is the node (within the OFS grid)** that matches the observation locations.
2. **Array index of model sigma depth layer** that best matches the observation station water depth.
3. **Latitude & longitude** of the model output location, which should closely match the coordinates of the observation station.
4. **Observation station ID** that corresponds to model output location.
5. **Model time series water depth** in meters below surface. This will always be zero for the water level variable, as it is measured from the water surface.

## Plots

`/working_directory/data/visual/`

When the software is finished running, interactive plots and maps are saved in '/data/visual/'. Plots of observed and modeled salinity ('salt'), water temperature ('temp'), water levels ('wl'), and current velocity ('cu') are included for each observation station. A file titled

_cbofs_44041_currents_nowcast_forecast_b_stations.html_

is a plot of current velocity for observation station 44041 in the CBOFS OFS that includes both nowcast and forecast model output and uses station files.

The plots are interactive. Clicking or double-clicking on the legend items will hide or show the different time series (forecast, nowcast, observations). Hovering your cursor over the box plots on the right-hand side will reveal statistics, such as mean, max, and min values. And, you can zoom within a plot panel by clicking and dragging.

Plots for scalar variables -- water level, temperature, and salinity -- feature two panels. The top panel shows time series of observational data and model data (nowcast and/or forecast), and tide predictions if plotting water level. The tide predictions are retrieved via API from the nearest CO-OPS station with available data. The distance to the nearest tide station is displayed in the plot's interactive hover info. If no tide prediction is available, then it is not included on the plot.

The bottom panel shows error (model minus observed), along with the target error ranges for a given variable (see [Skill assessment metrics](#skill-assessment-metrics) for target error range details). To the right of each main panel are box-and-whisker plots showing the distribution of each time series, including minimums, maximums, and quartiles.

![Example skill assessment plot](images/visuals_example.png)

Plots for current velocity feature three main panels: a top panel with current speed time series in m/s, a middle panel with current direction time series (0-360&deg;), and a bottom panel with error time series between observed and modeled current speed including target error ranges.

![Example vector skill assessment plot](images/visuals_vector_example.png)

Text files of paired forecast, nowcast, and observational time series used to make the plots are stored in '/working_directory/data/skill/1d_pair/'. You can use these to recreate the plots -- or generate other skill statistics that are not included in this package.

## Station observations time series

`/working_directory/data/observations/1d_station/`

Time series of observed salinity ('salt'), water temperature ('temp'), current velocity ('cu'), and water level ('wl') are stored as text files (.obs) for each observation station in '/working_directory/data/observations/1d_station/'. For scalar variables temperature (degrees C), salinity (practical salinity units, PSU), and water level (meters relative to chosen datum), the column labels are:

| Days elapsed since Jan. 1 | Year | Month | Day | Time (hours) | Time (minutes) | Observation (e.g. salinity) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

For vector variables (current velocity), the observation text file column labels are:

| Days elapsed since Jan. 1 | Year | Month | Day | Time (hours) | Time (minutes) | Current speed (m/s) | Current direction (compass direction, 0-359&deg;) |_u_ (east/west) velocity component|_v_ (north/south) velocity component|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

## OFS model time series

`/working_directory/data/model/1d_node/`
`/working_directory/data/model/1d_node/prd_plots/`

Nowcast and/or forecast model time series of salinity, water temperature, current velocity, and water level are stored as text files (.prd) for each station in '/working_directory/data/model/1d_node/'. The columns in the model output text files are the same as listed above for the observation data text files.

There is a utility script `bin/utils/plot_model_timeseries.py` that will make a model time series plot of each .prd file and save it to `/working_directory/data/model/1d_node/prd_plots/`. The script takes no input arguments, and can be run as:

```
python ./bin/utils/plot_model_timeseries.py
```

## Skill assessment metrics

`/working_directory/data/skill/`

In the '/data/skill' folder, there are two sub-directories: 'stats' and '1d_pair'. Skill assessment metrics are stored in '/working_directory/data/skill/stats/'. There, you will find comma-separated files (.csv) with skill metrics and other information for nowcasts and/or forecasts at each OFS station, for each oceanographic variable, calculated over the entire user-defined skill assessment time period.

Several skill assessment statistics described below, including central frequency and positive/negative outlier frequency, quantify the percentage of errors that fall within or outside of a target error range. Error -- also referred to as bias -- is the difference between model-predicted and observed values such that positive values indicate model over-prediction, and negative values under-prediction. For each oceanographic variable, the target error range is:
* Water level: $\pm \textup{0.15 m}$
* Temperature: $\pm \textup{3&deg;C}$
* Salinity: $\pm \textup{3.5 PSU}$
* Current speed: $\pm \textup{0.26 m/s}$

The target error range defines how much error is acceptable. For model performance to be considered acceptable, $\geq90$% of error values should fall within the target range, and $\leq1$% of error values should fall outside of the target error range multiplied by two. These percent thresholds are called the acceptance criteria.

|Column|Units (if applicable)|Explanation|
|:---|:---|:---|
|__ID__|NA|Observation station ID number|
|__Node__|NA|Model node closest to the observation station where model time series was extracted.|
|__obs_water_depth__|meters|Water depth below surface of observation time series|
|__mod_water_depth__|meters|Water depth below surface of model time series|
|__RMSE__|Same as data being analyzed|Root mean square error (RMSE) is the average difference between model predictions and observations.|
|__R__|Dimensionless|The Pearson correlation coefficient (R) measures the linear correlation between model predictions and observations.|
|__Bias__|Same as data being analyzed|Bias, or error, is the mean difference between model predictions and observations. Positive (negative) values indicate model overprediction (underprediction). For currents, which are a vector quantity with both speed and direction, bias is calculated only for speed.|
|__Bias percent__|Percent|Bias percent is the bias divided by the mean of the observations at a given station, multiplied by 100.|
|__Bias direction__|Compass direction, -359-359&deg;|Bias direction is only applicable to current velocity. It is the average difference between model predictions and observations of current direction. Smaller (larger) values indicate higher (lower) model skill in predicting current direction.|
|__Central frequency__|Percent|Central frequency (CF) is the percent of bias/error values that fall within each variable's target error range.|
|__Central frequency pass/fail__|Pass or fail|For a model performance to be considered acceptable, $\geq90$% of errors must fall within the target error range. A 'pass' indicates CF is $\geq90$%, a 'fail' indicates CF is <90%.|
|__Positive outlier frequency__|Percent|Positive outlier frequency (POF) is the percent of bias/error values that is above each variable's target error range multiplied by 2.|
|__Positive outlier frequency pass/fail__|Pass or fail|For a model performance to be considered acceptable, $\leq1$% of errors must fall above the target error range multiplied by two. A 'pass' indicates POF is $\leq1$%, a 'fail' indicates POF is >1%.|
|__Negative outlier frequency__|Percent|Negative outlier frequency (NOF) is the percent of bias/error values that is below each variable's target error range multiplied by 2.|
|__Negative outlier frequency pass/fail__|Pass or fail|For a model performance to be considered acceptable, $\leq1$% of errors must fall below the target error range multiplied by two. A 'pass' indicates NOF is $\leq1$%, a 'fail' indicates NOF is >1%.|
|__Bias standard deviation__|Same as data being analyzed|Bias standard deviation is the standard deviation of all bias/error values.|
|__target_error__|Same as data being analyzed|The variable's target error range|
|__datum__|NA|User-inputted vertical datum (e.g., MLLW, NAVD88), only applicable to water levels. Column is left blank for salinity, temperature, and current velocity.|
|__Y__|degrees|Latitude of station location.|
|__X__|degrees|Longitude of station location.|
|__start_date__|NA|Start date of skill assessment run.|
|__end_date__|NA|End date of skill assessment run.|

In the 'skill/1d_pair' folder, there are text files (.int) with paired observation-model time series data. These text files were used to create the time series plots in /data/visual/. For scalar variables (salinity, water level, and water temperature), the text file columns represent:

| Days elapsed since Jan. 1 | Year | Month | Day | Time (hours) | Time (minutes) | Observation<br>(e.g. salinity) |Model prediction<br>(e.g. salinity)|Bias<br>(predicted minus observed)|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

For vector variables (current velocity), the columns represent:

| Days elapsed since Jan. 1 | Year | Month | Day | Time (hours) | Time (minutes) | Observed current speed (m/s) |Model-predicted current speed (m/s)|Current speed bias (predicted minus observed, m/s)|Observed current compass direction, 0-359&deg;|Model-predicted current compass direction, 0-359&deg;|Current direction bias (predicted minus observed, -359-359&deg;)|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

## Skill maps

`/working_directory/data/visual/`

[Plotly express](https://plotly.com/python/tile-scatter-maps/) maps for each oceanographic variable -- salinity, water level, current velocity, and water temperature -- are produced by the skill assessment. They show the locations of each observation station within an OFS color-mapped by RMSE between model output and observations. The maps are interactive, so hovering the cursor on a station will show other statistics, too, including central frequency, positive/negative outlier frequency, and mean bias/error.

![plotly_express_map](images/plotly_express_map_example.png)

## Forecast horizon skill outputs

The following outputs are generated only if the forecast horizon skill add-on is enabled using the *-hs* argument (see [the horizon skill add-on](OFS-Background-and-Concepts#forecast-horizon-skill-add-on) and [Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment)).

The forecast horizon skill add-on produces 4 additional plot types that are saved in `/working_directory/data/visual/horizon_visual`:
1) Bar plots of RMSE and mean error across all model cycles and forecast horizons, aggregated in 6-hour bins, for each station and each variable.

![RMSE_bar_plots](images/rmse_bar_plot_example.png)

2) Bar plots of central frequency across all model cycles and forecast horizons, aggregated in 6-hour bins, for each station and each variable.

![CF_bar_plots](images/cf_bar_plot_example.png)

3) Time series of observations and all model cycles, with a subplot of model-observation error time series, for each station and each variable.

![cycle_series_plots](images/model_cycle_series_plot_example.png)

4) Central frequency scorecard plots summarizing all OFS stations and model cycles for each variable.

![scorecard_plots](images/scorecard_plot_example.png)

All four plots are generated when running the skill assessment locally, however only plots (1) and (2) are shown on the web application.

In `/working_directory/data/model/1d_node/horizon_model/`, CSV files with time series for all model cycles and observations between the user-defined start and end dates are saved. These can be used to reproduce skill statistics shown in the plots or the plots themselves, or to calculate additional skill statistics for a specific model cycle.

Finally, CSV files of central frequency for all OFS stations and all model cycles are saved in `/working_directory/data/skill/1d_pair/1d_horizon_pair/`. There is one file each for temperature, salinity, current velocity, and water level.

## Logging

`/working_directory/log/`

Logging, which contains errors, warnings, and other run-time info, is either printed to screen or saved in a text file in /working_directory/log/. See the [Configuration File Reference](Configuration-File-Reference#loggingconf) to configure logging options. The log is useful for
* debugging and troubleshooting,
* following along or checking in on run progress,
* understanding the structure of the skill assessment,
* and knowing how long it takes different parts of the software to run.

In the log, you will see 'info' entries and 'error' entries. 'Info' provides general updates during a run, such as when files are saved, data is concatenated, or when the software is downloading observational data. 'Error' entries are largely minor road bumps that the skill assessment encounters. You will see error messages when, for example, observational data from a given station is not available for download, or when the skill assessment cannot match an observation station with a model output location. These more minor errors are handled internally and are not problematic. Some errors, however, do cause the program to crash unexpectedly or exit purposefully -- if this happens, the error may not be logged but will be printed to the screen. See [Troubleshooting](Troubleshooting) for common errors.

## Datum report for water levels

`/working_directory/control_files/`

The skill assessment generates a water level datum report/summary that includes the following information for each observation station:
1) the user-specified target datum that the observed and modeled data is converted to;
2) the source datum that the data was converted from;
3) all datum conversion factors in meters for observed and modeled data;
4) if the conversion between source and target datum was successful ('pass') or unsuccessful ('fail');
5) the reason for failure, if applicable.

In addition, when the datum conversion fails for a given station, a warning label is placed on the station's water level plot indicating that there is a datum offset and the skill results should be interpreted with caution.
