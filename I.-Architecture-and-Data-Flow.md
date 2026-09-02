# Architecture and Data Flow

This page is the orientation for someone about to change the code. It describes how a run actually moves through the package: which module owns which stage, what each stage writes to disk, and which cross-cutting mechanisms every stage has to respect. For how to *use* the tools, see the numbered user-guide pages; for generated function and class signatures, see the [API documentation site](#api-documentation).

## Table of contents

- [Two layers: bin and src](#two-layers-bin-and-src)
- [Package map](#package-map)
- [The 1D pipeline](#the-1d-pipeline)
- [Artifacts are the interface](#artifacts-are-the-interface)
- [Loops: casts, variables, and stations](#loops-casts-variables-and-stations)
- [The other pipelines](#the-other-pipelines)
- [Cross-cutting mechanisms](#cross-cutting-mechanisms)
- [Where model differences live](#where-model-differences-live)
- [API documentation](#api-documentation)

## Two layers: bin and src

The repository is split into a thin CLI layer and the importable package:

* **`bin/`** — command-line entry points grouped by role (`obs_retrieval/`, `model_processing/`, `skill_assessment/`, `visualization/`, `tidal_analysis/`, `utils/`). These parse arguments, load `conf/ofs_dps.conf` and `conf/logging.conf`, build a properties object, and call into the package. They should stay thin.
* **`src/ofs_skill/`** — all the logic, importable as a library. Anything reusable belongs here, not in `bin/`.

The practical consequence for a change: if you find yourself writing analysis logic inside a `bin/` script, it probably belongs in `src/ofs_skill/`, where it can be imported by the GUI, by tests, and by the other entry points. See [Package Structure and Programmatic Usage](03.-Package-Structure-and-Programmatic-Usage) for the importable API.

## Package map

```text
src/ofs_skill/
├── obs_retrieval/      # Station inventories and observation time series
│                       #   (CO-OPS, NDBC, USGS, CHS), obs ctl files, datum
│                       #   resilience, ADCP bin handling
├── model_processing/   # Model file discovery and download, NetCDF intake,
│                       #   nearest-node/depth indexing, model ctl files,
│                       #   datum offsets, forecast cycles, horizon skill
├── skill_assessment/   # Pairing observed and modeled series, NOS metrics,
│                       #   1D and 2D skill tables, skill maps, ice skill
├── visualization/      # Plot construction (scalar, vector, 2D, ice, static,
│                       #   summary bar plots) and the GUI modules
├── tidal_analysis/     # Harmonic analysis, prediction, filtering, extremes
├── open_boundary/      # Open-boundary transect processing and plots
└── utils/              # Cross-cutting: cache manifest, artifact coverage
                        #   checks, file headers
```

## The 1D pipeline

`bin/visualization/create_1dplot.py` is the orchestrator for a full 1D run, even though its name suggests only plotting. It runs the whole chain and plots at the end. `bin/skill_assessment/get_skill_cli.py` and `bin/obs_retrieval/get_station_observations_cli.py` enter the same chain further down for stage-by-stage work.

**Stage 1 — Station inventory.** `obs_retrieval/ofs_inventory_stations.py` builds `control_files/inventory_all_{ofs}.csv`: every CO-OPS, NDBC, USGS, and CHS station inside the OFS extent shapefile, filtered by the `-so` providers. Per-provider inventory modules (`inventory_t_c_station.py`, `inventory_ndbc_station.py`, `inventory_usgs_station.py`, `inventory_chs_station.py`) each know their own API; `filter_inventory.py` and `ofs_geometry.py` do the spatial filtering.

**Stage 2 — Observation retrieval and the obs ctl file.** `obs_retrieval/get_station_observations.py` fetches each station's time series through the `retrieve_*_station.py` modules and writes one `.obs` text file per station and variable. `write_obs_ctlfile.py` writes `{ofs}_{var}_station.ctl`, the list of stations that actually have data, with their coordinates, observation depth, and datum shift. For CO-OPS ADCPs, this stage expands each sensor into one virtual station per bin — see [CO-OPS ADCP current processing](E.-CO‐OPS-ADCP-current-processing).

**Stage 3 — Model file discovery.** `model_processing/list_of_files.py` decides which model files a window needs and where they come from: locally under `model_historical_dir`, downloaded to `netcdf_dir`, or streamed from the NODD S3 buckets. `check_model_files.py` runs the pre-flight availability check that `-df` skips. `get_fcst_cycle.py` owns cycle hours and forecast horizons per OFS.

**Stage 4 — Model extraction and the model ctl file.** `model_processing/get_node_ofs.py` is the heart of the model side. If a model ctl file exists it is reused; otherwise `indexing.py` and `station_distance.py` find the nearest model node or station index and the best-matching sigma layer for each observation station, and `write_ofs_ctlfile.py` writes `{ofs}_{var}_model[_station].ctl`. `intake_scisa.py` opens the NetCDF files, `get_datum_offset.py` applies the vertical datum shift, and one `.prd` text file per station and variable is written.

**Stage 5 — Pairing and metrics.** `skill_assessment/get_skill.py` ensures the `.obs` and `.prd` products exist (fetching or extracting when they are missing or stale), pairs them onto a common time base into `*_pair.int` files, and calls `metrics_paired_one_d.py` and `nos_metrics.py` to produce the skill tables under `data/skill/`. `format_paired_one_d.py` owns the paired-file format.

**Stage 6 — Plots and maps.** Back in `create_1dplot.py`, `visualization/plotting_scalar.py` and `plotting_vector.py` build the interactive Plotly HTML per station, `make_static_plots.py` adds PNGs when `static_plots=True`, `summary_barplots.py` produces the run-level summaries, and `skill_assessment/make_skill_maps.py` produces the skill maps.

**Optional — Horizon skill.** With `-hs`, `model_processing/do_horizon_skill.py` re-runs the model side across every overlapping forecast cycle and compares them all to the same observations, adding its own outputs and plots.

## Artifacts are the interface

Stages communicate through files on disk, not through in-memory objects. `.ctl` defines who is compared, `.obs` and `.prd` hold the two series, `.int` holds them paired, and the skill CSVs hold the metrics. Any stage can be re-entered as long as its inputs exist.

That design is what makes partial re-runs cheap, and it is also the source of the package's most persistent class of bug: **artifact filenames encode the OFS and variable but not the run window or the station-selection options.** A persistent working directory will therefore happily serve an earlier run's files to a new run with different parameters.

Two mechanisms in `utils/` exist specifically to contain this, and any new reuse gate must use them:

* **`timeseries_coverage.py`** — for the timestamped artifacts (`.obs`, `.prd`, `.int`), checks whether the cached file actually covers the current run window before it is reused, and removes it if not. Without this, a stale file that overlaps the new window renders as a one-point or blank plot.
* **`cache_manifest.py`** — for artifacts with no timestamps to inspect (`.ctl`, the inventory CSV), records a per-directory "run signature" in `.ofs_cache_manifest.json` describing the parameters each file was built under. `artifact_is_fresh(path, signature)` is the gate; a file with a different or absent signature is regenerated once.

**If you add a cached artifact, add its freshness gate at the same time.** An "exists, therefore reuse" check is the bug, not the optimization.

## Loops: casts, variables, and stations

Three nested dimensions run through the whole pipeline, and knowing which one you are in matters when you change anything:

* **Cast** (`-ws`): `nowcast`, `forecast_a`, `forecast_b`. These are independent passes that produce separate model series and are compared against the same observations. `forecast_a` additionally rewrites the run's start and end dates from the chosen cycle, which affects the other casts in the same invocation.
* **Variable** (`-vs`): `water_level`, `water_temperature`, `salinity`, `currents`. Each has its own ctl files, artifacts, and skill tables. Water level is the only one that carries a datum; currents are vector-valued and carry direction as well as speed.
* **Station**: the innermost loop, and the one that is most often parallelized.

Parallelism is applied at several of these levels and is configurable per stage — see the [Parallelization and Performance Optimization Guide](C.-Parallelization-and-Performance-Optimization-Guide) before adding a new pool. A recurring hazard is that the properties object is mutable and shared: dispatching work without copying it lets one worker's dates or paths be overwritten by another's.

## The other pipelines

| Pipeline | Entry point | Notes |
|---|---|---|
| 2D SST | `bin/obs_retrieval/get_satellite_observations.py` then `bin/visualization/create_2dplot.py` | Satellite granules and model fields are interpolated to a common grid; metrics in `skill_assessment/metrics_two_d.py`, maps in `make_2d_skill_maps.py`. See [2D Skill Assessment](08.-2D-Skill-Assessment). |
| Great Lakes ice | `bin/skill_assessment/do_iceskill.py` | GLSEA ice concentration versus model ice fields, with its own metrics and climatology. See [Great Lakes Ice Skill Assessment](09.-Great-Lakes-Ice-Skill-Assessment). |
| Harmonic analysis | `bin/tidal_analysis/run_harmonic_analysis.py` | Constituent solving via UTide, independent of the skill pipeline. See [Harmonic Analysis](D.-Harmonic-Analysis). |
| HF radar | `bin/obs_retrieval/get_hf_radar.py` | Gridded surface current observations; retrieval only, no skill metrics. See [HF Radar Surface Currents](12.-HF-Radar-Surface-Currents). |
| Open boundary | `bin/open_boundary/make_open_boundary_transect.py` | Transect extraction and plots from `open_boundary/`. |

## Cross-cutting mechanisms

**Configuration.** `obs_retrieval/utils.py` (`Utils`) is the single reader for `conf/ofs_dps.conf`. Read config through it rather than parsing the file again, and pass the optional config path through so `-c` keeps working. Directory settings may be relative or absolute — resolve paths through the helpers rather than joining strings.

**Logging.** Every entry point loads `conf/logging.conf` and gets the `root` logger, then threads that logger down through the call chain. Functions take a `logger` argument rather than creating their own.

**The station ledger.** `model_processing/station_ledger.py` records, per station, the stage at which it was dropped and why (`obs_inventory`, `obs_data_available`, `node_match`, and so on) so a shrinking station count is explainable instead of mysterious. **If you add a code path that removes a station, record the drop in the ledger.** A station that silently vanishes is the single most common way this package produces a wrong answer that looks like a right one.

**Vertical datums.** Model-side conversion uses the `{ofs}_vdatums.nc` grids via `get_datum_offset.py`. Observation-side conversion goes through `obs_retrieval/vdatum_resilient.py`, a wrapper around `coastalmodeling_vdatum.vdatum.convert` that adds a priming lock (PROJ's SQLite grid cache is not safe for concurrent first-time fetches of the same grid), retry with backoff, and an online/offline fallback. Call the wrapper, never `vdatum.convert` directly.

**NetCDF engine selection.** `model_processing/netcdf_engine.py` picks the read engine per batch from the files' magic bytes. NetCDF-4/HDF5 files can be read with the thread-safe `h5netcdf` engine and extracted concurrently; NetCDF-3 files cannot and are extracted serially. Do not assume a file's format from its OFS or its extension.

**Model framework differences.** `model_processing/model_source.py` maps an OFS to its framework (ROMS, FVCOM, SCHISM, ADCIRC), and `model_properties.py` / `model_format_properties.py` carry the per-model variable names, dimension layouts, and grid conventions.

**File headers.** `utils/file_headers.py` owns the header lines written into `.obs`, `.prd`, and ctl files. Tests assert on these, so header changes ripple; use the helpers (`series_header`, `strip_model_ctl_header`) rather than formatting headers inline.

## Where model differences live

When a change behaves differently across OFS, these are the files that encode the differences — check them before adding a special case anywhere else:

| Difference | Owner |
|---|---|
| Which numerical framework an OFS uses | `model_processing/model_source.py` |
| Variable names, dimensions, grid conventions per framework | `model_processing/model_properties.py`, `model_format_properties.py` |
| Cycle hours and forecast horizons per OFS | `model_processing/get_fcst_cycle.py` |
| NODD bucket, prefix, and filename patterns | `model_processing/list_of_files.py` |
| Nearest node/station and depth-layer selection | `model_processing/indexing.py`, `station_distance.py` |
| Domain extent polygons | `ofs_extents/{ofs}.shp` |

## API documentation

Generated API documentation for every module, built from the source docstrings with MkDocs and mkdocstrings, is published from `main` to GitHub Pages and can be built locally:

```bash
pip install -e ".[docs]"
mkdocs serve      # http://127.0.0.1:8000
mkdocs build --strict
```

`mkdocs build --strict` is a required CI check, so a malformed or incomplete Google-style docstring fails the build rather than rendering incorrectly. The source pages live in `docs/` and the API pages are generated from `src/` — see [Continuous Integration](K.-Continuous-Integration#docs-mkdocs).
