# Parallelization and Performance Optimization Guide

This guide documents the parallelization features added to the NOS OFS Skill Assessment pipeline, including configuration options, tuning guidance, and benchmark results.

## Overview

The skill assessment pipeline processes data through several stages: model data download, observation retrieval, model extraction, skill pairing/metrics, harmonic analysis, and plotting. Many of these stages involve independent per-station work that can be parallelized.

The parallelization implementation uses Python's `concurrent.futures` module:
- **`ThreadPoolExecutor`** for I/O-bound tasks (API calls, file reads, plotting)
- **`ProcessPoolExecutor`** for CPU-bound tasks (harmonic analysis with utide)

All parallelization settings are centralized in the `[parallelization]` section of `conf/ofs_dps.conf`.

## Configuration Reference

### Worker Count Settings

All worker count settings accept either a positive integer or `auto`. Setting `parallel_enabled=False` forces all workers to 1.

| Setting | Type | Default | Pipeline Stage |
|---|---|---|---|
| `parallel_enabled` | bool | `True` | Global switch; `False` forces all workers to 1 |
| `obs_coops_workers` | int/auto | `auto` | CO-OPS API observation retrieval |
| `obs_usgs_workers` | int/auto | `auto` | USGS API observation retrieval |
| `obs_ndbc_workers` | int/auto | `auto` | NDBC observation retrieval |
| `obs_chs_workers` | int/auto | `auto` | CHS (Canadian) observation retrieval |
| `model_download_workers` | int/auto | `auto` | Model file downloads from NODD S3 |
| `skill_workers` | int/auto | `auto` | Skill assessment station pairing + metrics |
| `ha_workers` | int/auto | `auto` | Harmonic analysis (utide, runs as separate processes) |
| `plot_workers` | int/auto | `auto` | Station plot generation |

### How `auto` Scales

The `auto` setting computes worker counts based on the system's CPU count:

| Task Type | Formula | Example (16-core) | Rationale |
|---|---|---|---|
| **I/O-bound** (obs, downloads, plots) | `min(cpu_count * 2, 8-12)` | 8-12 | Threads mostly wait on network/disk |
| **CPU-bound** (harmonic analysis) | `min(cpu_count - 1, 8)` | 8 | Each utide process uses a full core |
| **Rate-limited** (USGS, CHS) | `min(cpu_count / 2, 4-6)` | 4-6 | APIs throttle high concurrency |

All worker counts are capped at 64 when set manually to prevent resource exhaustion.

### Experimental Boolean Flags

These flags enable additional parallelism at different pipeline stages. All default to `False`.

| Flag | Effect | Status |
|---|---|---|
| `parallel_variables` | Process wl, temp, salt, cu concurrently within a pipeline stage | Experimental |
| `parallel_workflow` | Run obs download + model extraction concurrently | Experimental |
| `parallel_stations` | Process stations in parallel during model extraction | Experimental |
| `parallel_plotting` | Generate station plots in parallel | Experimental |
| `parallel_forecast_cycles` | Process forecast_a cycles concurrently | Experimental |
| `parallel_obs_variables` | Download obs for all variables concurrently | Experimental |
| `parallel_2d_interp` | Parallelize 2D interpolation | Experimental |

Enable these one at a time and verify output matches sequential results before using in production.

## Architecture

### What Gets Parallelized

| Pipeline Stage | File | Executor Type | What Runs in Parallel |
|---|---|---|---|
| Obs retrieval | `get_station_observations.py` | ThreadPool | Per-station API calls, grouped by source |
| Model download | `get_model_data.py` | ThreadPool | Individual file downloads with retry |
| Model extraction | `get_node_ofs.py` | ThreadPool | Variable processing (when enabled) |
| Skill assessment | `get_skill.py` | ThreadPool | Per-station pairing + metrics |
| Harmonic analysis | `run_harmonic_analysis.py` | ProcessPool | Per-station utide computation |
| Plotting | `create_1dplot.py` | ThreadPool | Per-station plot generation |
| 2D metrics | `metrics_two_d.py` | Vectorized NumPy | Grid-level computation (no threads) |

### Thread Safety Design

- **`prop` object isolation**: Each worker receives a `copy.deepcopy(prop)` to avoid mutation races on the shared properties object.
- **Per-worker state**: Observation retrieval workers create their own `RetrieveProperties` instances (the original code shared one instance, causing race conditions).
- **File output**: Each station writes to uniquely-named files, so no file locking is needed.
- **Result ordering**: Skill assessment iterates futures in submission order (not `as_completed`) to produce deterministic CSV output.
- **ProcessPoolExecutor**: Harmonic analysis uses processes (not threads) because utide is CPU-bound. Work items are serialized as plain dicts + DataFrames. A module-level worker function ensures picklability.

### Batch Precomputation

For stations files, `_precompute_stations_data()` in `get_node_ofs.py` extracts all station data in a single operation across the time dimension, then slices per-station. This avoids N separate `.compute()` calls on Dask lazy arrays, significantly reducing overhead for large station counts.

Supported model sources: ROMS, FVCOM, SCHISM (including STOFS variants).

### S3 Streaming Optimization

When model files are read from S3 (via the fallback mechanism), `intake_scisa.py` configures fsspec with:
- `anon=True` (public NODD bucket)
- `default_block_size=64MB` (larger blocks reduce round-trips)
- `default_fill_cache=False` (avoids caching full files in memory)

### Vectorized 2D Metrics

The 2D grid metrics (central frequency, positive/negative outlier frequency) were replaced from a double-nested Python loop over grid cells with vectorized NumPy operations (`np.nansum`, `np.where`). This provides orders-of-magnitude speedup for large grids.

## Benchmark Results

### Test Setup

- **System:** 16-core Linux (WSL2)
- **Pipeline:** Full 1D skill assessment (`create_1dplot.py`)
- **Method:** Clean run each time (all intermediate files deleted), wall-clock timing

### Results

| OFS | Model Source | Variables | Date Range | Sequential | Auto | Aggressive | Speedup (Auto) |
|---|---|---|---|---|---|---|---|
| CBOFS | ROMS | wl, temp | Feb 28 - Mar 2 | 142.4s | 70.4s | 84.7s | **2.0x** |
| LOOFS2 | SCHISM | wl, temp | Feb 1 - Feb 5 | 88.0s | 68.8s | 73.9s | **1.28x** |
| SFBOFS | FVCOM | wl, temp, salt | Feb 28 - Mar 2 | 32.2s | 25.8s | 26.7s | **1.25x** |

### Stage-Level Breakdown (LOOFS2)

| Stage | Sequential | Auto | Improvement |
|---|---|---|---|
| Inventory retrieval | 23s | 24s | None (sequential API) |
| Station ctl creation | 36s | 34s | Minor |
| Obs data retrieval | 27s | 8s | **3.4x** |
| Model extraction + pairing | ~2s | ~2s | N/A (disk-bound) |

### Key Findings

1. **`auto` is always the best configuration.** Aggressive worker counts hurt performance in all tests due to API rate limiting and thread contention.

2. **Speedup scales with station count.** CBOFS (30+ stations) saw 2.0x improvement; SFBOFS (fewer stations) saw 1.25x.

3. **Obs retrieval benefits most.** The I/O-bound API calls see the largest gains from parallelization. Stages like inventory retrieval and model loading are inherently sequential and dilute overall speedup.

4. **No correctness impact.** All configurations produced identical output artifacts.

## Tuning Recommendations

| System | Recommended Config |
|---|---|
| **Laptop (2-4 cores)** | `auto` for everything; lower `obs_coops_workers=4` if system is sluggish |
| **Workstation (8-16 cores)** | `auto` is optimal; no changes needed |
| **HPC node (32+ cores)** | `auto` with `ha_workers=16` for large tidal analysis; I/O workers beyond 12 rarely help |
| **CI / shared systems** | `parallel_enabled=False` for minimal resource usage and deterministic ordering |
| **Debugging** | `parallel_enabled=False` to get sequential log output |
| **Out-of-memory** | Reduce `ha_workers` to 2-4 (each process copies station data) |

## Troubleshooting

**Interleaved log output:** This is expected with parallelization. Each worker logs with the shared logger. Use `parallel_enabled=False` for readable logs during debugging.

**API rate limiting (HTTP 429/503):** Reduce the relevant `*_workers` setting. The model download stage has automatic retry with exponential backoff for HTTP 503 errors.

**Batch precomputation fallback:** If you see "Batch precomputation failed, falling back to per-station extraction" in the log, this means the optimized extraction path encountered an issue (e.g., dimension mismatch). The pipeline automatically falls back to the original per-station method with no loss of correctness. This warning can be safely ignored.

**Config not found:** If `conf/ofs_dps.conf` is missing, the code falls back to `conf/ofs_dps.conf.example` with a warning. Copy the example file and set your paths:
```bash
cp conf/ofs_dps.conf.example conf/ofs_dps.conf
```
