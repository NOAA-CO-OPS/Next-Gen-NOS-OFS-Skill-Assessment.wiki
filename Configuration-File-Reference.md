# Configuration File Reference

The skill assessment reads its settings from a single INI-style configuration file, `conf/ofs_dps.conf`. This page explains where that file lives, what every setting does, and walks through common configuration scenarios — including writing output to an external directory or disk.

## How the configuration file is found

1. **`-c <path>` / `--config <path>`** — every pipeline script accepts an explicit config file path. Use this to keep several configurations side by side (for example, one per OFS or one per output disk) and select one per run.
2. **`conf/ofs_dps.conf`** — when `-c` is not given, the file is read from the `conf/` folder of the installation.
3. **`conf/ofs_dps.conf.example`** — if `conf/ofs_dps.conf` does not exist, the shipped example is used as a fallback and a warning is logged. Copy the example to get started:

```bash
cp conf/ofs_dps.conf.example conf/ofs_dps.conf
```

File format notes: parameters are `key=value`, grouped under `[section]` headers. Keys are case-insensitive and stored lowercase. Comments start with `#` on their own line. Values in a section can reference other keys with `%(key)s` interpolation (e.g. `%(home)s/example_data`).

## Working directory vs. installation directory

Two locations matter for every run, and they do **not** have to be the same place:

- **Installation directory** — where the repository is cloned. Input assets ship here: `ofs_extents/` (OFS boundary shapefiles), `conf/` (this config, `logging.conf`, `error_ranges.csv`), and `src/wcofs_msl.nc`. These are found automatically no matter where output goes — they never need to be copied or symlinked.
- **Working directory** — where output is written. Set by the `-p` command line argument, or by `home=` in this config when `-p` is not given. It can be anywhere, including an external disk.

Directory settings under `[directories]` may be either:

- **relative** (the default, e.g. `data_dir=data`) — created as a subdirectory of the working directory;
- **absolute** (e.g. `data_dir=/mnt/bigdisk/ofs_data`) — used exactly as given, ignoring the working directory. A leading `~` is expanded to your home directory.

If a copy of an input asset *is* present under the working directory (for example a customized `ofs_extents/` folder or `conf/error_ranges.csv`), that copy takes precedence over the installed one, so per-project overrides still work.

## `[directories]`

| Key | Default | Purpose |
|---|---|---|
| `home` | *(set by user)* | Default working directory, used when `-p` is not passed on the command line. All relative directory settings below hang off the working directory. |
| `data_dir` | `data` | Root of the bulk output: downloaded/extracted model data, observations, paired series, skill statistics, and plots. This is by far the largest output tree — point it at a big disk if space is tight (see use case below). |
| `ofs_extents_dir` | `ofs_extents` | Folder name of the OFS boundary shapefiles. Resolved from the working directory if present there, otherwise from the installation. |
| `control_files_dir` | `control_files` | Station control files (`*.ctl`), station inventories, ledgers, and datum reports. Small files, but written every run. Relative or absolute, same rules as `data_dir`. |
| `observations_dir` | `observations` | Subfolder of `data_dir` for observational data. |
| `1d_station_dir` | `1d_station` | Subfolder of `data_dir/observations` for station time series (`.obs` files). |
| `2d_satellite_dir` | `2d_satellite` | Subfolder for satellite SST observations (2D pipeline). |
| `2d_satellite_ice_dir` | `2d_satellite_ice` | Subfolder for satellite ice-cover observations. |
| `model_dir` | `model` | Subfolder of `data_dir` for model output. |
| `netcdf_dir` | `netcdf` | Subfolder of `data_dir/model` where downloaded model NetCDF files are stored. Leave at the default. |
| `1d_node_dir` | `1d_node` | Subfolder for model time series extracted at station-matched nodes. |
| `horizon_model_dir` | `horizon_model` | Subfolder for forecast-horizon model series (horizon skill add-on). |
| `model_icesave_dir` | `2D_ice_cover` | Subfolder for model ice-cover fields. |
| `skill_dir` | `skill` | Subfolder of `data_dir` for skill assessment products. |
| `1d_pair_dir` | `1d_pair` | Paired observation–model series (`.int` files). |
| `1d_ice_pair_dir` | `1d_ice_pair` | Paired series for the ice skill pipeline. |
| `1d_horizon_pair_dir` | `1d_horizon_pair` | Paired series for the horizon skill add-on. |
| `stats_dir` | `stats` | Skill statistics tables (CSV). |
| `stats_ice_dir` | `ice_stats` | Ice skill statistics tables. |
| `visual_dir` | `visual` | Plots: interactive HTML time series, summary barplots, maps. |
| `visual_ice_dir` | `ice_visual` | Ice plots root. |
| `visual_ice_time_series` / `visual_ice_static_maps` / `visual_ice_json_maps` / `visual_ice_stats` | `time_series` / `static_maps` / `json_maps` / `stats` | Ice plot subfolders. |
| `visual_horizon_dir` | `horizon_visual` | Horizon skill plots. |
| `visual_maps` | `plotly_maps` | Interactive station maps. |
| `om_dir` / `om_dir_ice` | `om_files` / `om_files_ice` | JSON files for the Ocean Modeling (OM) viewer. |
| `tidal_analysis_dir` | `tidal_analysis` | Harmonic analysis output. |
| `model_historical_dir` | `%(home)s/example_data` | Where to look for locally stored (historical) model files before falling back to the NODD S3 bucket. Point this at your archive when assessing periods no longer on NODD. |
| `model_historical_dir_backup` | *(placeholder)* | Optional second location searched for local model files. |
| `model_obc_dir` | `%(home)s/example_data` | Local model files for the open-boundary-condition pipeline. |
| `local_vdatum` | *(placeholder)* | Full path to a local copy of `{ofs}_vdatums.nc`, used only when the vdatum file cannot be read from the NODD S3 bucket. |
| `s3_cache_dir` | `~/.ofs_cache/s3` | Cache directory for model files *streamed* from the NODD S3 buckets (as opposed to downloaded into `netcdf_dir`). Streamed files can accumulate several GB here. If your home directory has a size quota, point this at a large disk. Safe to delete between runs. |

## `[urls]`

Endpoints for every remote data source: the CO-OPS API and metadata API, USGS NWIS, NDBC, GLERL (Great Lakes ice), the NODD S3 buckets (`nodd_s3`, `nodd_s3_stofs3d`, `nodd_s3_stofs2d`), and the NESDIS/SPoRT satellite SST servers. You should rarely need to change these — they exist so that a moved endpoint is a one-line config fix rather than a code change.

## `[datums]`

`datum_list` — the vertical datums the package can convert between (`MHHW MHW MLLW MLW NAVD88 IGLD85 LWD XGEOID20B`). Only edit this when adding support for a new datum to the package itself; it is not a per-run selector (use the `-d` command line argument for that).

## `[station_IDs]`

`station_id_list` — an optional space-separated list of observation station IDs. It is only consulted when you pass `-so list` (`--Station_Owner list`) on the command line; the run is then limited to these stations. With `-so list` and a blank list, all stations found in the OFS are assessed. Useful for quick demo runs and debugging a single station.

## `[user_xy_inputs]`

`user_xy_path` — path to a text file of coordinates for extracting model time series at arbitrary locations (one `location_name latitude longitude waterdepth` line per site). Used by `get_model_data.py` when you want model output at points that are not observation stations.

## `[parallelization]`

Worker counts for each parallel stage. Every `*_workers` key accepts a positive integer or `auto` (scales with your CPU count: I/O-bound pools up to ~2× cores, CPU-bound harmonic analysis to cores−1 capped at 8).

| Key | Controls |
|---|---|
| `parallel_enabled` | Master switch. `False` forces every worker count to 1 (fully serial). |
| `obs_coops_workers`, `obs_usgs_workers`, `obs_ndbc_workers`, `obs_chs_workers` | Concurrent observation downloads per provider. USGS and CHS are rate-limited — keep these low. |
| `model_download_workers` | Concurrent NODD model file downloads. |
| `skill_workers` | Concurrent station pairing + metrics. |
| `ha_workers` | Harmonic analysis processes (CPU-bound). |
| `plot_workers` | Concurrent station plot generation. |
| `parallel_variables` | Experimental: process wl/temp/salt/cu concurrently within a stage. Needs ample memory. |
| `parallel_extract_slots` | Max concurrent model-data extractions when `parallel_variables=True` and files are NetCDF-4/HDF5. Each slot holds one variable's data in memory (roughly 4–5 GB for a multi-month large-OFS run). |
| `parallel_workflow`, `parallel_stations`, `parallel_plotting`, `parallel_forecast_cycles`, `parallel_obs_variables`, `parallel_2d_interp` | Finer-grained experimental switches; leave `False` unless you know you need them. |

## `[settings]`

| Key | Values | Purpose |
|---|---|---|
| `static_plots` | `True`/`False` | `True` also writes static `.png` plots next to the interactive Plotly HTML plots. |
| `use_s3_fallback` | `True`/`False`/`force` | `True` (recommended): prefer local model files, read from NODD S3 when local files are missing. `False`: local files only, error if missing. `force`: always read from NODD even when local files exist (validate against the canonical copy). |
| `use_custom_filenames` + `filename_path` | `True`/`False` + path | Load the model file list from your own text file instead of discovering files locally or on S3. |
| `station_match_max_dist_km` | km, default `4.0` | Maximum distance between an observation station and its nearest model output location for the pair to be assessed. |
| `engine_strategy` | `auto`/`netcdf4`/`h5netcdf` | NetCDF read engine. `auto` (recommended) detects each batch's on-disk format and uses the thread-safe h5netcdf engine for NetCDF-4/HDF5 files (enables concurrent variable extraction); NetCDF-3 files are read serially. |

## Example use cases

### 1. Standard run inside the installation

Copy the example, set `home=` to the repository folder, and run with `-p ./` from the repository root:

```ini
[directories]
home=/home/me/Next-Gen-NOS-OFS-Skill-Assessment/
data_dir=data
control_files_dir=control_files
```

```bash
python ./bin/visualization/create_1dplot.py -o cbofs -p ./ \
    -s 2026-07-10T00:00:00Z -e 2026-07-11T00:00:00Z \
    -d MLLW -ws nowcast -t stations
```

Output appears under `./data/` and `./control_files/`.

### 2. Writing output to an external directory or disk

A multi-month run of a large OFS can produce tens of GB — more than fits in a size-limited home directory. Point the output directories at a larger disk; no files need to be copied or linked to the external location, and the installation stays where it is:

```ini
[directories]
home=/home/me/Next-Gen-NOS-OFS-Skill-Assessment/
data_dir=/mnt/bigdisk/ofs_skill/data
control_files_dir=/mnt/bigdisk/ofs_skill/control_files
s3_cache_dir=/mnt/bigdisk/ofs_skill/model_cache
```

Then run exactly as before (`-p ./` from the installation). All three trees — bulk data, control files, and the streamed-model-file cache — are written to `/mnt/bigdisk`, and the input assets (`ofs_extents/`, `conf/`) are read from the installation automatically.

Alternatively, move the *entire* working tree by pointing the working directory itself elsewhere and leaving the directory settings relative:

```bash
python ./bin/visualization/create_1dplot.py -o cbofs -p /mnt/bigdisk/ofs_skill/ ...
```

Both approaches are equivalent for disk usage; the config-file approach keeps command lines short, the `-p` approach needs no config edits.

### 3. One configuration per OFS

Keep several config files and select one per run with `-c`:

```bash
cp conf/ofs_dps.conf conf/ofs_dps.cbofs.conf
# edit conf/ofs_dps.cbofs.conf ...
python ./bin/visualization/create_1dplot.py -o cbofs -c conf/ofs_dps.cbofs.conf ...
```

### 4. Assessing a fixed station list

```ini
[station_IDs]
station_id_list=8551910 8571421
```

```bash
python ./bin/visualization/create_1dplot.py -o cbofs -so list ...
```

### 5. Assessing archived model output

For periods that have aged off the NODD buckets, point the historical directory at your archive and keep the S3 fallback on for anything still available remotely:

```ini
[directories]
model_historical_dir=/mnt/archive/cbofs_2024
[settings]
use_s3_fallback=True
```

## logging.conf

Alongside `ofs_dps.conf`, the `conf/` directory contains a second configuration file, `logging.conf`, which determines how the skill assessment collects logging entries -- used mainly for debugging -- as the software runs.

Here, you can choose whether to save logging entries to a text file or print them to screen as the software runs. The default is print to screen. If instead you want to save logging entries to a text file, use a hash (#) to comment out `handlers=screen` in the 'logger_root' section (pink #1 arrow), and `keys=screen` in the 'handlers' section (blue #2 arrow). Then, in the same sections, uncomment the lines that say `handlers=fileHandler` and `keys=fileHandler`. If saving logging entries to a text file, `logging.conf` should look like this:

![logging_conf](images/logging_conf.png)

When saving to a file, the log is written to `/working_directory/log/`. See [Logging in the 1D Output Reference](1D-Output-Reference#logging) for what the log contains and how to use it.
