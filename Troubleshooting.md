The most common cause of skill assessment run-time errors and failures is having relict 'data' or 'control_files' directories from a previous skill assessment run. If the program crashes or exits, first try deleting the 'data' and 'control_files' directories from your working directory, and then re-run. If the error persists,
1) check the log file for any 'ERROR' entries (see [Logging](1D-Output-Reference#logging)). If there is appropriate internal handling of the error, then a log entry will be created for it with a message explaining what went wrong;
2) check if the program is fetching model output files from the correct directory with the correct path;
3) make sure you are calling the program to run from your `working directory`, and that the `working directory` is set correctly in the `ofs_dps.conf` file ([Configuration File Reference](Configuration-File-Reference)).

If it is an unexpected error and is not logged, save the error message that was printed to screen and create a [new issue](https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment/issues) in the GitHub repository that includes the error and the call used to run the skill assessment.

For installation and environment problems, see the troubleshooting section of [Setup and Installation](Setup-and-Installation#troubleshooting). For performance problems and parallelization tuning, see the [Parallelization and Performance Optimization Guide](Parallelization-and-Performance-Optimization-Guide#troubleshooting).

## Common errors

|Error|Probable explanation|How to fix it|
|:---|:---|:---|
|ValueError: time data '20241031-23:59:00' does not match format '%Y-%m-%dT%H:%M:%SZ'|Start and end dates are sometimes reformatted as the skill assessment runs. If a necessary file is missing, or the program is trying to use an outdated control file, for example, the program can sometimes step backwards to try and correct the problem without properly reformatting the date.|Delete 'control_files' and 'data' directories and restart the run.|
|mask = (timeseries['DateTime'] >= Start_dt_full) & (timeseries['DateTime'] <= End_dt_full), TypeError: 'NoneType' object is not subscriptable|The program is using an old control file.|Delete the 'control_files' directory and run again.|
|ERROR - Model data path Add_model_historical_dir_alternative\cbofs\netcdf/202311 not found. Abort!|The working directory path in `ofs_dps.conf` is incorrect.|Update `ofs_dps.conf` with the correct working directory path ([Configuration File Reference](Configuration-File-Reference))|
|'2025-07-21 14:16:27' - INFO - --- Unexpected time error: requested time = 2025-06-01 22:00:00 2025-06-01 22:00:00, model_time = 2025-06-01 22:00:00  ---|Dates between satellite and model data are mismatched in the 2D skill assessment.|Delete the `data` directory, and re-run. If error persists, re-download the satellite and model data, and re-run again.|
|Oops, you are missing model files! The missing files are:...|Model output files needed to run the skill assessment are not found.|Run `get_model_data.py` to download missing model data ([Downloading OFS Model Data](Downloading-OFS-Model-Data)), delete the data and control files directories, and re-run.|
