This page explains how to run the station-based (1D) skill assessment with `create_1dplot.py`: the full argument reference, example calls, custom station lists, and the standalone command-line tools that run individual pipeline stages.

Before running, you need a configured installation ([Setup and Installation](Setup-and-Installation), [Configuration File Reference](Configuration-File-Reference)) and model data on disk for your date range ([Downloading OFS Model Data](Downloading-OFS-Model-Data)).

## Table of contents

- [Before you start](#before-you-start)
- [Starting a run](#starting-a-run)
- [Input arguments](#input-arguments)
- [Example calls](#example-calls)
- [Custom configuration files](#custom-configuration-files)
- [Inputting a custom list of station IDs](#inputting-a-custom-list-of-station-ids)
- [Standalone command-line tools](#standalone-command-line-tools)

## Before you start

🚨🚨🚨 It is recommended to delete, rename, or relocate the 'data' and 'control_files' directories from previous skill assessment runs before starting a new skill assessment run. Otherwise you may encounter errors, and the skill assessment may crash (see [Troubleshooting](Troubleshooting)).

Make sure your conda environment is activated and you have navigated to your `working directory`.

## Starting a run

There are two ways to run the skill assessment: using the [graphical user interface (GUI)](Graphical-User-Interfaces) or the command line. To use the GUI, call `create_1dplot.py` without the `-o` argument:

```
python ./bin/visualization/create_1dplot.py
```

Fill in the form, review the summary dialog, and click **Run skill assessment!**

Using the command line, you can more quickly start a skill assessment run by calling `create_1dplot.py` with input arguments. For example (using the same dates as the model data downloaded in [Downloading OFS Model Data](Downloading-OFS-Model-Data)):

```
python ./bin/visualization/create_1dplot.py -p ./ -o cbofs -s 2025-07-01T00:00:00Z -e 2025-07-02T00:00:00Z -d MLLW -ws nowcast,forecast_b -t stations -so NDBC,USGS,CO-OPS,CHS -vs water_level,water_temperature,salinity,currents
```

where
* _-o_ is the name of the OFS (in this case, CBOFS)
* _-p_ is the path to `working directory` (which you are currently in, thus it is followed by './')
* _-s_ and _-e_ are the start and end dates, respectively
* _-d_ is the vertical datum used to retrieve water level observations
* _-ws_ is the mode (nowcast, forecast_a, and/or forecast_b)
* _-t_ is the file format/type (stations or fields)
* _-so_ is the observation station owner/provider (NDBC, USGS, CO-OPS, and/or CHS, OR a custom `list` of station IDs)
* _-vs_ is variable selection (water_level, water_temperature, salinity, and/or currents)

So, this run is for CBOFS, from 07/01/2025 to 07/02/2025, using both nowcast and forecast OFS output with station files (and 6-minute time resolution), with a vertical water level datum of mean lower low water, observation retrieval from CO-OPS, NDBC, USGS, and CHS stations, and all oceanographic variables selected.

The defaults for the optional flags `-vs`, `-so`, and `-t` are `water_level,water_temperature,salinity,currents`, `co-ops,ndbc,usgs,chs`, and `stations` respectively -- so the same run can be achieved with a shorter call:

```
python ./bin/visualization/create_1dplot.py -p ./ -o cbofs -s 2025-07-01T00:00:00Z -e 2025-07-02T00:00:00Z -d MLLW -ws nowcast,forecast_b
```

Input flags that support multiple arguments, like `-ws` or `-vs`, should be formatted so that the different entries are separated by a comma, but no space. For example:

`-ws nowcast,forecast_b`

`-vs water_level,salinity`

`-so co-ops,ndbc`

The skill assessment can be run for time spans of a year or longer if using station files. If using field files, the duration is shorter and depends on available processing power and resources (see [OFS data formats](OFS-Background-and-Concepts#ofs-data-formats-and-data-retention-schedules)).

## Input arguments

| Option explanation | Option syntax | Verbose syntax | Arguments | Required/optional |
|:---:|:---:|:---:|:---:|:---:|
|Show help messages and exit |-h|--help|none|optional|
|OFS location<br><sub>([map of OFS locations](https://tidesandcurrents.noaa.gov/models.html))</sub> |-o|--ofs|cbofs, ciofs, dbofs, gomofs, leofs, lmhofs, loofs, loofs2, lsofs, necofs, ngofs2, secofs, sfbofs, sscofs, stofs_2d_glo, stofs_3d_atl, tbofs, wcofs|required|
|Path to `working directory`|-p|--path|C:/path/to/working_directory, or type `./` if you are in your working directory|required|
|Start date for assessment|-s|--StartDate|YYYY-MM-DDTHH:MM:SSZ<br>(e.g. 2025-07-01T00:00:00Z)|required|
|End date for assessment|-e|--EndDate|YYYY-MM-DDTHH:MM:SSZ<br>(e.g. 2025-07-02T00:00:00Z)|optional if using forecast_a,<br>required otherwise|
|Reference tidal datum for water level<br><sub>([List of tidal datums](https://tidesandcurrents.noaa.gov/datum_options.html))</sub>|-d|--datum|MLLW, MLW, MHW, NAVD88, IGLD85, LWD, xgeoid20b|required|
|Mode, or 'cast'|-ws|--WhichCast|nowcast, forecast_a, and/or forecast_b|required<br><sub>(can use one or all)</sub>|
|OFS file format|-t|--FileType|stations OR fields|optional<br><sub>(Choose only one -- default is stations)</sub>|
|Forecast cycle hour<br><sub>(for use only with forecast_a mode)</sub>|-f|--Forecast_Hr|e.g. '06hr', '12hr'|optional<br><sub>(default is '00hr', or closest cycle to '00hr')</sub>|
|Observation station owner selection|-so|--Station_Owner|USGS, NDBC, CO-OPS, CHS, or 'list'|optional<br><sub>(Choose one or multiple -- default is CO-OPS, NDBC, USGS, CHS)</sub>|
|Enable forecast horizon & model cycle skill|-hs|--Horizon_Skill|None, just include -hs|optional<br><sub>(default is False)</sub>|
|Variable selection|-vs|--Var_Selection|water_level, water_temperature, salinity, currents|optional<br><sub>(default is all variables)</sub>|
|Currents-bins override CSV<br><sub>([details](CO‐OPS-ADCP-current-processing))</sub>|-cb|--Currents_Bins_Csv|path to a CSV with columns `station_id,bin,depth,orientation,name`|optional<br><sub>(currents only; default processes all bins per ADCP)</sub>|
|Configuration file|-c|--config|path/to/config.conf|optional<br><sub>(default is conf/ofs_dps.conf)</sub>|

## Example calls

```
python ./bin/visualization/create_1dplot.py -p ./ -o sscofs -s 2025-10-01T00:00:00Z -e 2025-10-02T00:00:00Z -d NAVD88 -ws nowcast -t fields -so co-ops -vs water_level
```
> _This run is for SSCOFS, from 10/01/2025 to 10/02/2025, using nowcast field output and a vertical datum of NAVD88,
> with skill assessment at CO-OPS water level stations._

```
python ./bin/visualization/create_1dplot.py -p ./ -o leofs -s 2024-08-01T00:00:00Z -e 2025-08-01T00:00:00Z -d IGLD85 -ws nowcast,forecast_b
```
> _This run is for LEOFS, from 08/01/2024 to 08/01/2025, using nowcast and forecast station output and a vertical datum of IGLD85, with skill assessment for all variables and at all available observation stations._

```
python ./bin/visualization/create_1dplot.py -p ./ -o gomofs -s 2025-11-01T00:00:00Z -e 2025-11-02T00:00:00Z -d MHW -ws nowcast,forecast_b -so list -vs water_level,currents -hs
```
> _This run is for GOMOFS, from 11/01/2025 to 11/02/2025, using nowcast and forecast station output and a vertical datum of MHW,
> with skill assessment for water level and currents at listed station IDs, and the forecast horizon option enabled._

## Custom configuration files

All entry point scripts support an optional `-c` (or `--config`) flag to specify a custom configuration file. This allows you to maintain multiple configuration files for different run profiles (e.g., monthly vs. daily assessments, different output directories) and switch between them without editing the default `conf/ofs_dps.conf` file. For example:

```
python ./bin/visualization/create_1dplot.py -c conf/monthly.conf -p ./ -o cbofs -s 2025-07-01T00:00:00Z -e 2025-07-02T00:00:00Z -d MLLW -ws nowcast,forecast_b
```

When `-c` is omitted, the default `conf/ofs_dps.conf` is used. See the [Configuration File Reference](Configuration-File-Reference) for all settings.

## Inputting a custom list of station IDs

By default, the skill assessment will gather ALL observation stations in an OFS for the providers chosen using the `-so` argument. If instead you would like the skill assessment to run only at specific stations (or a single station) you can input a list of station IDs to the configuration file (`ofs_dps.conf`). The IDs can be a mixture of station providers. In the configuration file, there is a section called `[station_IDs]`. There, you can list IDs separated by a space, and an example is provided in the file. Then, when running the skill assessment, enable the station list option using `-so list`.

## Standalone command-line tools

While `create_1dplot.py` is the entry point for the full skill assessment, other scripts within the code base can be run individually to produce specific outputs -- model and/or observation time series and observation station inventories -- without running the entire skill assessment routine.

|Script|Explanation|File input|File output|
|:---|:---|:---|:---|
|ofs_inventory_stations.py|Creates an inventory of all observation stations in an OFS.|None|[Inventory .csv file in `/working_directory/control_files/`](1D-Output-Reference#inventory-and-control-files)|
|get_station_observations_cli.py|CLI/GUI entry point for observation retrieval; calls `get_station_observations` in the package.|None|[.obs text files in `working_directory/data/observations/1d_station/`](1D-Output-Reference#station-observations-time-series)|
|get_node_cli.py|CLI/GUI entry point for model time series extraction; calls `get_node_ofs` in the package.|OFS output (field or station files) and either a list of geographic coordinates, or observation control files|[.prd text files in `working_directory/data/model/1d_node/`](1D-Output-Reference#ofs-model-time-series)|
|get_skill.py|Writes paired model + observation time series for each station in the OFS and date range of your choice.|.obs and .prd files|[.int text files in `working_directory/data/skill/1d_pair/`](1D-Output-Reference#skill-assessment-metrics)|

To open the observation retrieval or model time series GUIs, run `python ./bin/obs_retrieval/get_station_observations_cli.py` or `python ./bin/model_processing/get_node_cli.py` without the required `-o` argument, or select the tool from the [GUI launcher](Graphical-User-Interfaces). The console-script equivalents are `get-station-observations` and `get-node-ofs`.

There are two ways to make model time series using `get_node_cli.py`: by either running with an existing [observation control file](1D-Output-Reference#inventory-and-control-files), or by specifying in a text file the geographic coordinates where model time series should be extracted. For the latter option, in the configuration file `ofs_dps.conf` there is a section called `[user_xy_inputs]` with instructions on how to format the text file. There is a variable called `user_xy_path` to assign the file's path to. Then, you can run `get_node_cli.py` with the optional argument `-ui` to make model time series at the inputted coordinates, for example:

```
python ./bin/model_processing/get_node_cli.py -p ./ -o cbofs -s 11-01-2025T00:00:00Z -e 11-10-2025T00:00:00Z -ws nowcast -d MLLW -ui
```
