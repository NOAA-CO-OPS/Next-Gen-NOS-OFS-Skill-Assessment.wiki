Before running the skill assessment, the OFS model output for your date range must be on disk. The `get_model_data.py` utility retrieves it from the [NOAA Open Data Dissemination (NODD) Amazon S3 bucket](https://noaa-ofs-pds.s3.amazonaws.com/index.html) for any available time period, file type (fields or stations), and 'cast' (nowcast or forecast).

## Table of contents

- [Running get_model_data.py](#running-get_model_datapy)
- [Input arguments](#input-arguments)
- [Additional model data access options](#additional-model-data-access-options)
- [Manually downloading model data](#manually-downloading-model-data)

## Running get_model_data.py

The script downloads all OFS model files needed to run the skill assessment, and automatically organizes them into a folder called `example_data` under your `working directory`. __After OFS model data is downloaded, do not move or re-organize the files -- otherwise the skill assessment will not be able to find them.__

Model output can be retrieved for all OFS listed in [Supported OFS](OFS-Background-and-Concepts#supported-ofs), including STOFS-3D-ATL, STOFS-2D-Global, NECOFS, SECOFS, and LOOFS2.

🚨 Any date range can be used, as long as the model output files are retained in the NODD bucket for the input dates (see [data retention schedules](OFS-Background-and-Concepts#ofs-data-formats-and-data-retention-schedules)). If model output files are not available for the input dates, `get_model_data.py` will prompt you to change your input dates so that they are in agreement with data retention policies.

To run, first make sure 1) your conda environment is activated, and 2) the `ofs_dps.conf` file is configured with the correct working directory path (see [Setup and Installation](Setup-and-Installation) and the [Configuration File Reference](Configuration-File-Reference)). Then, from your `working directory`:

```
python ./bin/utils/get_model_data.py -p ./ -o cbofs -s 2025-07-01T00:00:00Z -e 2025-07-02T00:00:00Z -ws nowcast -t stations
```

where
* _-o_ is the name of the OFS (in this case, CBOFS)
* _-p_ is the path to `working directory` (which you are currently in, thus it is followed by './')
* _-s_ and _-e_ are the start and end dates, respectively
* _-ws_ is the mode (nowcast, forecast_a, or forecast_b)
* _-t_ is the file format/type (stations or fields).

This retrieves all CBOFS nowcast station files between 07/01/2025 and 07/02/2025. To also retrieve the corresponding forecast station files (needed for a nowcast + forecast_b skill assessment run), call it a second time with `-ws forecast_b`:

```
python ./bin/utils/get_model_data.py -p ./ -o cbofs -s 2025-07-01T00:00:00Z -e 2025-07-02T00:00:00Z -ws forecast_b -t stations
```

After the program successfully completes, it will display a brief congratulatory message. Now you are ready to [run the skill assessment](Running-the-1D-Skill-Assessment).

## Input arguments

| Option explanation | Option syntax | Verbose syntax | Arguments | Required/optional |
|:---:|:---:|:---:|:---:|:---:|
|OFS location<br><sub>([map of OFS locations](https://tidesandcurrents.noaa.gov/models.html))</sub> |-o|--ofs|cbofs, ciofs, dbofs, gomofs, leofs, lmhofs, loofs, loofs2, lsofs, necofs, ngofs2, secofs, sfbofs, sscofs, stofs_2d_glo, stofs_3d_atl, tbofs, wcofs|required|
|Path to `working directory`|-p|--path|e.g., C:/path/to/working_directory|required|
|Start date for assessment|-s|--StartDate|YYYY-MM-DDTHH:MM:SSZ<br>(e.g. 2025-07-01T00:00:00Z)|required|
|End date for assessment|-e|--EndDate|YYYY-MM-DDTHH:MM:SSZ<br>(e.g. 2025-07-02T00:00:00Z)|required|
|Mode, or 'cast'|-ws|--WhichCast|nowcast, forecast_a, OR forecast_b|required<br><sub>use only one whichcast at a time</sub>|
|OFS file format|-t|--FileType|stations OR fields|required<br><sub>use only one file type at a time</sub>|
|Configuration file|-c|--config|path/to/config.conf|optional<br><sub>(default is conf/ofs_dps.conf)</sub>|

## Additional model data access options

For more information on OFS data, including file naming conventions and data structure on the [NODD Amazon S3 bucket](https://noaa-ofs-pds.s3.amazonaws.com/index.html), see:

https://github.com/awslabs/open-data-docs/tree/main/docs/noaa/noaa-ofs-pds

In addition to the Amazon S3 bucket, there are several other options for accessing OFS model output:
1) [NOAA CO-OPS Thredds](https://opendap.co-ops.nos.noaa.gov/thredds/catalog/catalog.html)
2) [NCEI Thredds](https://www.ncei.noaa.gov/thredds/catalog/model/model.html)
3) [NOMADS Data at NCEP](https://nomads.ncep.noaa.gov/pub/data/nccf/com/nosofs/prod/)

## Manually downloading model data

If you would like to manually download your own model data, the table below lists the files you will need to run the skill assessment between a given start and end date.

||Nowcast|Forecast|
|:---|:---|:---|
|__Field files__|all hourly nowcast files for each model cycle|All OFS except WCOFS: the first 6 hours of data for each model cycle. WCOFS: the first 24 hours of data for each model cycle.|
|__Station files__|all nowcast files for each model cycle|all forecast files for each model cycle|
