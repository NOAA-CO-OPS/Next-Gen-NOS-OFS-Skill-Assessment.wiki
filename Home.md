Welcome to the documentation for the **NOS OFS Skill Assessment** package, a Python toolkit for assessing NOAA Operational Forecast System (OFS) model output against observations.

All code development happens on the [development fork](https://github.com/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment). Create a branch there and open a pull request against it; pull requests are tested and merged on the fork, and the fork is merged into the [public repository](https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment) `main` branch on a regular release schedule.

This wiki is maintained on the [dev fork's wiki](https://github.com/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment/wiki) and mirrored to the [public repository's wiki](https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment/wiki) on that same release schedule, so the two match between releases. Make wiki edits on the dev fork — see [Syncing the Wiki to the Public Repository](G.-Syncing-the-Wiki-to-the-Public-Repository).

## Setup / Installation

- **[Setup and Installation](01.-Setup-and-Installation)** — getting the code, one-command developer setup with `make setup`, manual pip + venv and conda routes, USGS API key configuration, Windows notes, and installation troubleshooting.
- **[Configuration File Reference](02.-Configuration-File-Reference)** — every setting in `conf/ofs_dps.conf` explained: directories, data source URLs, parallelization, and runtime settings, with example use cases such as writing output to an external directory or disk. Also covers `logging.conf`.
- **[Package Structure and Programmatic Usage](03.-Package-Structure-and-Programmatic-Usage)** — repository layout, the `ofs_skill` Python package, and how to use it from your own code.

## User Guide

- **[OFS Background and Concepts](04.-OFS-Background-and-Concepts)** — the Operational Forecast Systems, nowcasts vs. forecasts, run modes (nowcast, forecast_a, forecast_b), the horizon skill add-on, field vs. station files, data retention, vertical datums, and observation data sources.
- **[Downloading OFS Model Data](05.-Downloading-OFS-Model-Data)** — retrieving model output from the NODD S3 bucket with `get_model_data.py`.
- **[Running the 1D Skill Assessment](06.-Running-the-1D-Skill-Assessment)** — the station-based skill assessment: full argument reference, example calls, custom station lists, and standalone CLI tools.
- **[1D Output Reference](07.-1D-Output-Reference)** — every 1D output explained: control files, plots, time series file formats, skill metrics, maps, horizon-skill outputs, and the datum report.
- **[2D Skill Assessment](08.-2D-Skill-Assessment)** — satellite SST vs. model fields: running the 2D pipeline and all of its outputs.
- **[Great Lakes Ice Skill Assessment](09.-Great-Lakes-Ice-Skill-Assessment)** — ice concentration and extent skill for the GLOFS models.
- **[Graphical User Interfaces](10.-Graphical-User-Interfaces-%28GUI%29)** — the GUI launcher and the five tool GUIs, including 1D Quick Run Mode.
- **[Troubleshooting](11.-Troubleshooting)** — common errors and how to fix them.

## Development

- [Code Development Tips](A.-Code-Development-Tips)
- [Contributing Code: Pull Request Template](B.-Contributing-Code%3A-Pull-Request-Template)
- [Reviewing and Testing Pull Requests](F.-Reviewing-and-Testing-Pull-Requests)
- [Parallelization and Performance Optimization Guide](C.-Parallelization-and-Performance-Optimization-Guide)
- [Publishing a Release](H.-Publishing-a-Release)
- [Syncing the Wiki to the Public Repository](G.-Syncing-the-Wiki-to-the-Public-Repository)

## Data Processing and Analysis

- [Harmonic Analysis](D.-Harmonic-Analysis)
- [CO‐OPS ADCP Current Processing](E.-CO‐OPS-ADCP-current-processing)
