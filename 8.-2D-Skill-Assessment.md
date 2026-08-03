The 2D skill assessment fetches hourly remote sensing observations of sea surface temperature (SST) for a specified OFS, and then compares them to hourly 2D field model output. Interpolation is required to match the satellite and model output resolutions, and the two grids are then superimposed to calculate 2D skill statistics such as RMSE, error, and central frequency. See [2D observation data sources](OFS-Background-and-Concepts#2d-observation-data-sources) for background on the satellite products used.

The extent of 2D satellite coverage is often limited by cloud cover. As such, 2D skill output may also be limited across an OFS and include only areas where there are enough cloud-free data points to calculate skill statistics.

## Table of contents

- [Running the 2D skill assessment](#running-the-2d-skill-assessment)
- [2D outputs](#2d-outputs)
  - [SST satellite netCDF files](#sst-satellite-netcdf-files)
  - [Hourly and daily-averaged SST satellite JSON maps](#hourly-and-daily-averaged-sst-satellite-json-maps)
  - [Hourly and daily-averaged model JSON maps](#hourly-and-daily-averaged-model-json-maps)
  - [2D skill statistics](#2d-skill-statistics)
  - [Maps](#maps)
  - [Static 2D maps](#static-2d-maps)
  - [Logging](#logging)

## Running the 2D skill assessment

🚨🚨🚨 It is recommended to delete, rename, or relocate the 'data' and 'control_files' directories from previous skill assessment runs before starting a new skill assessment run. Otherwise you may encounter errors, and the skill assessment may crash (see [Troubleshooting](Troubleshooting)).

While the 1D skill assessment can use model station files or field files, the 2D skill assessment **requires field files**. So, first download the necessary field files using `get_model_data.py` ([Downloading OFS Model Data](Downloading-OFS-Model-Data)). For this example run, we'll use the San Francisco Bay OFS (SFBOFS), a date range of 06/01/25 - 06/02/25, and both nowcast and forecast_b 'casts'. The corresponding calls to retrieve the nowcast and forecast field model output are:

```
python ./bin/utils/get_model_data.py -p ./ -o sfbofs -s 2025-06-01T00:00:00Z -e 2025-06-02T00:00:00Z -ws nowcast -t fields
```
```
python ./bin/utils/get_model_data.py -p ./ -o sfbofs -s 2025-06-01T00:00:00Z -e 2025-06-02T00:00:00Z -ws forecast_b -t fields
```

When the downloads are complete, make sure your conda environment is activated and you have navigated to your `working directory`.

🚨 Then, to ensure all output is created, open the file `src/ofs_skill/visualization/plotting_2d.py`, and search for the variable `make_plotly_maps`. Set `make_plotly_maps = True`, and save the file. This tells the skill assessment to create plotly maps of all 2D skill statistics and outputs ([Maps](#maps) below). (This is currently a source-level toggle; making it a configuration file setting is planned.) 🚨

Optionally, to also generate static PNG maps of model output (SST, SSH, SSS, and current vectors), set `static_plots=True` in the `[settings]` section of `conf/ofs_dps.conf`:
```ini
[settings]
static_plots=True
```
When enabled, static maps are automatically generated at the end of each 2D skill assessment run and saved to `/working_directory/data/visual/2d/` ([Static 2D maps](#static-2d-maps)).

Next, download the SST satellite data for SFBOFS:

```
python ./bin/obs_retrieval/get_satellite_observations.py -s 2025-06-01T00:00:00Z -e 2025-06-02T00:00:00Z -p ./ -o sfbofs
```

The options for start (_-s_) and end (_-e_) dates, OFS (_-o_), and path to working directory (_-p_) are the same as described in [Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment). The hourly satellite data will be concatenated, clipped to the geographic area of SFBOFS, and then saved as a netCDF file called `{OFS}.nc`, where {OFS} is the name of the specified OFS -- in this case, the file will be called `sfbofs.nc`.

When the satellite data download is complete, run the 2D skill assessment **using the same OFS, start date, and end date**:

```
python ./bin/visualization/create_2dplot.py -o sfbofs -p ./ -s 2025-06-01T00:00:00Z -e 2025-06-02T00:00:00Z -ws nowcast,forecast_b
```

Alternatively, open the [2D skill assessment GUI](Graphical-User-Interfaces#2d-skill-assessment-field) by running `python ./bin/visualization/create_2dplot.py` without the `-o` argument.

As with the 1D skill assessment, you can run nowcast and forecast_b together or separately. Note that forecast_a mode does not work with the 2D skill assessment. Both `get_satellite_observations.py` and `create_2dplot.py` also support the `-c`/`--config` flag for specifying a custom configuration file.

## 2D outputs

During a run, the skill assessment creates a 'data' directory to save all skill-related outputs. Within the data directory, outputs are saved in separate sub-directories depending on output type, including 'observations', 'model', 'skill', and 'visual'.

### SST satellite netCDF files

`/working_directory/data/observations/2d_satellite/`

Here you will find the concatenated and clipped netCDF file storing satellite data (e.g., sfbofs.nc), and a concatenated and unclipped netCDF file of all satellite data. A subdirectory holds all raw downloaded satellite data, and the subdirectory is named after the satellite from which it came: `G16` for GOES-16, `G18` for GOES-18/West, and `G19` for GOES-19/East.

### Hourly and daily-averaged SST satellite JSON maps

`/working_directory/data/observations/2d/`

All hourly SST satellite JSON files are stored here. If the 2D skill assessment is run for 24 hours, then a daily-averaged JSON file will also be generated. The JSON files contain latitude, longitude, and SST values (degrees C), and can be used to make static PNG maps of the satellite data with the script `bin/utils/plot_leafletJSON.py` ([Static 2D maps](#static-2d-maps)), or a JSON visualizer of your choice. The file names contain all relevant information, including the OFS, date, and hour of the satellite data. For example `cbofs_20250701-00z_sst_satellite.json` is a JSON file of satellite data for CBOFS at 00Z on 07/01/2025, and `cbofs_20250701-daily_sst_satellite.json` is a daily-averaged satellite JSON file, as shown below.

![daily_averaged_l3c](images/daily_l3c_example.png)

### Hourly and daily-averaged model JSON maps

`/working_directory/data/model/2d/`

All hourly model JSON files are stored here for SST, SSH (sea surface height), SSS (sea surface salinity), SSU (eastward velocity), and SSV (northward velocity). If the 2D skill assessment is run for at least 24 hours, then daily-averaged model JSON files will also be generated. The JSON files contain latitude, longitude, and data values, and can be used to make static PNG maps with the script `bin/utils/plot_leafletJSON.py` ([Static 2D maps](#static-2d-maps)), or a JSON visualizer of your choice. The file name convention is the same as described above for satellite JSONs, with the variable name embedded in the filename (e.g., `cbofs_20250701-00z_ssh_model.nowcast.json`).

### 2D skill statistics

`/working_directory/data/skill/stats/`

Here, you will find skill statistics for SST nowcasts and/or forecasts.

The skill statistics are saved as comma-separated (.csv) files, with separate outputs for nowcast and forecast. Within each file, you will find skill statistics for each hourly time step -- unless it is too cloudy, in which case the entry will be blank. For each hourly time step, the stats are calculated by spatially aggregating across the 2D domain for both satellite and model data. All skill stats are the same as described in the [1D Output Reference](1D-Output-Reference#skill-assessment-metrics).

### Maps

JSON files/maps of skill statistics that are shown on the skill assessment web application are saved in `/working_directory/data/skill/2d/`. Interactive plotly maps of skill statistics, plus model and satellite data, are saved in `/working_directory/data/skill/2d/plotly_maps/`.

Descriptions of file name abbreviations are below. Some plotly maps also have custom color bars, which are colored and categorized by target error or acceptance criteria (see the [1D Output Reference](1D-Output-Reference#skill-assessment-metrics) for an explanation of target error and acceptance criteria). The target error for SST is $\pm \textup{3&deg;C}$, the acceptance criteria is 90% for central frequency and 1% for positive and negative outlier frequency.

|Map type|Description|Time slider?|
|:---|:---|:---|
|__obs__|satellite observations at each time step|Yes|
|__mod__|2D model output at each time step|Yes|
|__diffall__|bias/error at each time step|Yes|
|__diffmean__|mean bias/error|No|
|__diffmin__|minimum bias/error|No|
|__diffmax__|maximum bias/error|No|
|__diffstd__|standard deviation of bias/error|No|
|__rmse__|root mean square error|No|
|__cf__|central frequency|No|
|__nof__|negative outlier frequency|No|
|__pof__|positive outlier frequency|No|

Two examples of plotly maps are shown below. In the first, central frequency is color-coded by acceptance criteria: green indicates where the central frequency is $\geq90$% -- where model performance is acceptable -- and red indicates where the threshold has not been met. Plotly maps are interactive, so they support zooming, panning, and clicking individual data points, as shown by the inset.

![plotly_2d_skill_map](images/2d_skill_example.png)

In the second map, the mean error is color-coded by target error range in segments of 3&deg;C. Warm colors are model overprediction, and cool colors are model underprediction.

![plotly_2d_target_map](images/2d_skill_target_example.png)

### Static 2D maps

`/working_directory/data/visual/2d/`

When `static_plots=True` is set in the `[settings]` section of `conf/ofs_dps.conf`, the 2D skill assessment automatically generates static PNG maps of model output at the end of each run. These are georeferenced cartopy maps with coastlines, land masking, state boundaries, and a colorbar.

The following map types are generated for each hourly time step (and daily averages when available):

|Variable|Description|Colormap|Units|
|:---|:---|:---|:---|
|**SST**|Sea surface temperature|coolwarm|°C|
|**SSH**|Sea surface height|viridis|m|
|**SSS**|Sea surface salinity|YlGnBu|psu|
|**Currents**|Current speed (magnitude) with quiver arrows showing flow direction|cividis|m/s|

Current vector maps combine paired SSU and SSV model output: the background shows current magnitude as a color fill, and subsampled quiver arrows overlay the flow direction and speed. A reference arrow (0.5 m/s) is included in the legend.

Output filenames follow the pattern `{ofs}_{date}_{variable}.png`, for example:
* `sfbofs_20250601-00z_sst.png`
* `sfbofs_20250601-00z_currents.png`

#### Standalone usage with `plot_leafletJSON.py`

The script `bin/utils/plot_leafletJSON.py` can also be run as a standalone command-line tool to generate static maps from any JSON grid file in `data/model/2d/` or `data/observations/2d/` _after_ the 2D pipeline has been run. This is useful for generating maps of individual time steps or variables without re-running the full skill assessment.

**Scalar map** (single variable — SST, SSH, SSS, SSU, or SSV):
```
python ./bin/utils/plot_leafletJSON.py -f data/model/2d/cbofs_20250701-00z_sst_model.nowcast.json
```

The variable is auto-detected from the filename. To override the variable or specify a custom output path:
```
python ./bin/utils/plot_leafletJSON.py -f data/model/2d/cbofs_20250701-00z_sss_model.nowcast.json -v sss -o ./output/cbofs_sss.png
```

**Current quiver map** (paired SSU + SSV velocity components):
```
python ./bin/utils/plot_leafletJSON.py \
    -fu data/model/2d/cbofs_20250701-00z_ssu_model.nowcast.json \
    -fv data/model/2d/cbofs_20250701-00z_ssv_model.nowcast.json
```

Arguments:

|Flag|Description|
|:---|:---|
|`-f`, `--filename`|Path to a single JSON file (scalar map mode)|
|`-fu`, `--filename_u`|Path to SSU (eastward velocity) JSON file (quiver mode)|
|`-fv`, `--filename_v`|Path to SSV (northward velocity) JSON file (quiver mode)|
|`-v`, `--variable`|Variable name override: sst, ssh, sss, ssu, ssv|
|`-o`, `--output`|Output PNG file path (default: input filename + .png)|

### Logging

`/working_directory/log/`

As in the 1D skill assessment, run-time information, warnings, and errors are recorded in a log file (see [Logging in the 1D Output Reference](1D-Output-Reference#logging)).
