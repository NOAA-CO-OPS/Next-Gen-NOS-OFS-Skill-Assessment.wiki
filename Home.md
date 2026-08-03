Welcome to the dev-Next-Gen-NOS-OFS-Skill-Assessment wiki! This fork of [Next-Gen-OFS-Skill-Assessment](https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment) is the hub of all code development for the packages. You can create branches of this fork and submit pull requests. We will test and merge the pull requests, and on a regular release schedule sync with the main branch at [Next-Gen-NOS-OFS-Skill-Assessment](https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment). This wiki is synced to the public repository's wiki on the same release schedule.

## Setup / Installation

- **[Setup and Installation](1.-Setup-and-Installation)** — getting the code, one-command developer setup with `make setup`, manual pip + venv and conda routes, USGS API key configuration, Windows notes, and installation troubleshooting.
- **[Configuration File Reference](2.-Configuration-File-Reference)** — every setting in `conf/ofs_dps.conf` explained: directories, data source URLs, parallelization, and runtime settings, with example use cases such as writing output to an external directory or disk. Also covers `logging.conf`.
- **[Package Structure and Programmatic Usage](3.-Package-Structure-and-Programmatic-Usage)** — repository layout, the `ofs_skill` Python package, and how to use it from your own code.

## User Guide

- **[OFS Background and Concepts](4.-OFS-Background-and-Concepts)** — the Operational Forecast Systems, nowcasts vs. forecasts, run modes (nowcast, forecast_a, forecast_b), the horizon skill add-on, field vs. station files, data retention, vertical datums, and observation data sources.
- **[Downloading OFS Model Data](Downloading-OFS-Model-Data)** — retrieving model output from the NODD S3 bucket with `get_model_data.py`.
- **[Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment)** — the station-based skill assessment: full argument reference, example calls, custom station lists, and standalone CLI tools.
- **[1D Output Reference](1D-Output-Reference)** — every 1D output explained: control files, plots, time series file formats, skill metrics, maps, horizon-skill outputs, and the datum report.
- **[2D Skill Assessment](2D-Skill-Assessment)** — satellite SST vs. model fields: running the 2D pipeline and all of its outputs.
- **[Great Lakes Ice Skill Assessment](Great-Lakes-Ice-Skill-Assessment)** — ice concentration and extent skill for the GLOFS models.
- **[Graphical User Interfaces](Graphical-User-Interfaces)** — the GUI launcher and the five tool GUIs, including 1D Quick Run Mode.
- **[Troubleshooting](Troubleshooting)** — common errors and how to fix them.

## Development

- [Code Development Tips](Code-Development-Tips)
- [Contributing Code: Pull Request Template](Contributing-Code:-Pull-Request-Template)
- [Parallelization and Performance Optimization Guide](Parallelization-and-Performance-Optimization-Guide)

## Data Processing and Analysis

- [Harmonic Analysis](Harmonic-Analysis)
- [CO‐OPS ADCP Current Processing](CO‐OPS-ADCP-current-processing)
