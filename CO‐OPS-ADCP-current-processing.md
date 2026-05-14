# CO-OPS ADCP per-bin currents pipeline

## Summary

CO-OPS operates Acoustic Doppler Current Profilers (ADCPs) at PORTS
sites across the US coastline. Each instrument reports water velocity
at several discrete depths in the water column — those depths are
called **bins**. To validate an OFS model's current predictions
against these observations, the skill-assessment pipeline has to
download every bin's time series, decide what depth each one
actually corresponds to, then pair each bin against the right
vertical layer in the model.

This is more involved than it sounds because CO-OPS ADCPs come in
three different physical configurations and the depth-resolution
recipe is different for each:

| Mounting | How it samples | Depth source |
|----------|----------------|--------------|
| **Up-looking** (bottom-mounted, beam aimed at the surface) | Each bin samples a different depth in the water column. | MDAPI reports a depth per bin directly. Use it. |
| **Down-looking** (surface-mounted, beam aimed at the bottom) | Same — each bin is a different depth. | MDAPI reports a depth per bin directly. Use it. |
| **Side-looking** / PICS (sensor mounted on a pier, beam aimed horizontally across a channel) | All bins are at roughly the **same** depth — they sample different horizontal positions, not different depths. | MDAPI reports `depth: null` for every bin. Depth has to be derived from the deployment record (`sensor_depth` or `measured_depth − height_from_bottom`), or as a last resort from the model bathymetry at the nearest node. |

The pipeline classifies each station as `up` / `down` / `side` /
`unknown` from its MDAPI deployment metadata, then takes one of two
retrieval paths:

* **`up` and `down`** stations fan out to one virtual station per bin
  — e.g. an upward-looking ADCP with 20 bins emits 20 virtual stations
  named `{parent}_b01` through `{parent}_b20`, each paired against
  its own model layer.
* **`side`** stations collapse to **one virtual station** at the
  MDAPI-designated dissemination bin (`real_time_bin`). Issue #114
  added this collapse — a side-looking ADCP physically samples a
  single depth, so emitting 48 redundant virtual stations all at the
  same depth was just visual clutter.

The mounting classification is persisted as the 7th token on the obs
control file's coord line (issue #141), so every downstream consumer
— pairing, plotting, the skill table — can read it without
re-deriving it from numeric fields.

### High-level flow

```
MDAPI inventory          →   retrieve_t_and_c_station    →   write_obs_ctlfile
(stations + their            (one datagetter call per          (one CTL row per
 mounting types)              bin, 30-day chunks,                emitted virtual station,
                              concurrency=2, retries)            with mounting symbol)

                         →   write_ofs_ctlfile           →   get_skill (pair)
                              (model layer nearest               (per-bin .int file
                               each obs depth;                    matching obs ↔ model)
                               back-patch side-looking
                               depths from model
                               bathymetry if needed)

                         →   plotting_functions
                              (timeseries + wind-rose
                               HTML per virtual station;
                               depth + mounting in titles)
```

### What's new since issue #87 landed the pipeline

- **Issue #114** — side-looking ADCPs now collapse to one virtual
  station instead of N. Plot count drops ~48× per side-looking site
  with no information loss.
- **Issues #140 / #141** — mounting type explicitly resolved from
  `/stations/{id}/deployments.json` (not the inlined `deployments`
  pointer on `/stations/{id}.json`, which only contains a URL). The
  canonical `side` / `up` / `down` / `unknown` symbol is persisted on
  the obs CTL.
- **PR #143** — two end-to-end blockers fixed: (1) the inventory
  dedup no longer collapses co-located CO-OPS tide-gauges and ADCPs
  at PORTS sites (Old Port Tampa was the smoking-gun case); (2) the
  model-side depth indexer no longer assumes uniform-width coord
  rows, which would otherwise crash on any CTL that mixes CO-OPS
  ADCP rows (7 fields) with NDBC rows (6 fields).

If you're new to the pipeline, the [Mounting-type
classification](#mounting-type-classification) and
[Depth-resolution decision tree](#depth-resolution-decision-tree)
sections are the two key concepts; everything else hangs off them.
The [Worked examples](#worked-examples-2026-03-27-nowcast-run)
section is the fastest way to see the resolver in action against
real CBOFS stations.

## Contents

1. [Data sources (CO-OPS APIs)](#data-sources-co-ops-apis)
2. [Mounting-type classification](#mounting-type-classification)
3. [Depth-resolution decision tree](#depth-resolution-decision-tree)
4. [Stage-by-stage pipeline](#stage-by-stage-pipeline)
5. [Worked examples (2026-03-27 nowcast run)](#worked-examples-2026-03-27-nowcast-run)
6. [User override: currents-bins CSV](#user-override-currents-bins-csv)
7. [Co-located ADCP + tide gauge at PORTS sites](#co-located-adcp--tide-gauge-at-ports-sites)
8. [File inventory](#file-inventory)
9. [Operational notes](#operational-notes)

---

## Data sources (CO-OPS APIs)

| Call | Endpoint | Purpose |
|------|----------|---------|
| **Datagetter** (per bin) | `GET /api/prod/datagetter?product=currents&station={id}&bin={N}&…` | Pulls the time series for a single bin. Chunked in 30-day windows. Required — without `&bin=N`, only the station's `real_time_bin` is returned. |
| **Bins metadata** | `GET /mdapi/prod/webapi/stations/{id}/bins.json?units=metric` | Lists every bin: `num`, `depth`, `distance`, `is_pics`, `qc_flag`. Also the top-level `real_time_bin` — the dissemination bin chosen for side-looking ADCPs (see [Mounting-type classification](#mounting-type-classification)). Authoritative source of bin depth when non-null. |
| **Station metadata** | `GET /mdapi/prod/webapi/stations/{id}.json?units=metric` | Provides `height_from_bottom` (hfb), `center_bin_1_dist`, and a pointer to the deployments endpoint. **The deployments are NOT inlined** — `stations/{id}.json` only returns `{"deployments": {"self": "<url>"}}`. |
| **Deployments metadata** | `GET /mdapi/prod/webapi/stations/{id}/deployments.json?units=metric` | The single source of truth for `orientation` (`up` / `down` / `side`) and the authoritative `sensor_depth` for side-looking units. Issue #141 added this lookup; without it the orientation token came back empty and every downward-looking station was mislabeled "up" in plot titles. |

All four are cached in-process (`_depth_cache`, `_station_info_cache`,
`_deployment_cache`) so each station is hit at most once. Every
CO-OPS GET routes through `_rate_limited_get` + `_get_with_retry`
(semaphore=2, full-jitter exponential backoff, retry on 403/408/429/5xx).

---

## Mounting-type classification

The pipeline canonicalises every CO-OPS currents station to one of
four symbols — emitted as the **7th token** on the obs CTL coord
line and read back by every downstream consumer:

| Symbol | Meaning | Retrieval shape |
|--------|---------|-----------------|
| `up`     | Bottom-mounted ADCP looking up. Bin 1 is deepest, bin N nearest surface. | **Per-bin fan-out** — one virtual `{parent}_b{NN}` station per bin reported by `bins.json`. |
| `down`   | Surface-mounted ADCP looking down. Bin 1 nearest surface, bin N deepest. | Same per-bin fan-out as `up`. |
| `side`   | Side-looking / PICS ADCP. All bins lie at roughly the same depth across a channel. | **Single virtual station** at the dissemination bin (`bins.json.real_time_bin`); issue #114. |
| `unknown` | Deployment endpoint unreachable AND no fallback signature available. | Per-bin fan-out (defensive — same behaviour as `up`/`down`). |

Classification order (`resolve_mounting_type` in
`retrieve_t_and_c_station.py`):

1. Read `orientation` from `stations/{id}/deployments.json`. Pass it
   through `canonicalize_mounting_symbol` — accepts both the
   currently-deployed vocabulary (`side`/`up`/`down`) and historical
   synonyms (`horizontal`, `upward`, `downward`, single letters).
2. If the deployments endpoint is unreachable AND every per-bin
   `depth` from `bins.json` is null, classify as `side`. The
   null-depth signature is unambiguous across all 88 production
   currents stations surveyed in the audit snapshot
   (`tests/fixtures/coops_adcp_audit_snapshot.csv`).
3. Otherwise `unknown` — emits a WARNING and falls through to the
   per-bin fan-out path so the run still produces output.

The classification is validated nightly in CI by
`tests/coops_adcp_inventory_regression_test.py` against every
inventory CSV currently in the tree.

---

## Depth-resolution decision tree

```
mounting_type = resolve_mounting_type(deployments_payload)

if mounting_type == 'side':
    # One virtual station at the dissemination bin (issue #114).
    bin_num  = bins_payload.real_time_bin       # or user-pinned bin via CSV
    obs_depth = deployments.sensor_depth        # authoritative if present
                  or  deployments.measured_depth - deployments.height_from_bottom
                  or  model_h_at_nearest_node  - hfb    # final fallback at model-CTL time
    obs_depth = max(0.0, obs_depth)             # clamp when hfb > model bathy

else:    # 'up' / 'down' / 'unknown' — per-bin fan-out
    for each bin in bins_payload.bins:
        obs_depth = float(bin.depth)            # always populated on up/down
```

**Never fall back to `bin.distance` as a depth proxy.** `distance` is the
horizontal range from a side-looking sensor to the bin centre (along the
acoustic beam); treating it as a vertical depth labels a bin 90 m deep in
10 m of water and mis-pairs every sample with the wrong model layer.

**Why side-looking went from N bins to one** (issue #114): a side-looking
ADCP measures a single depth, sampled horizontally across a channel.
Pre-#114, the pipeline emitted one virtual station per bin (e.g. 48 bins
for `cb1401`), all at the same resolved depth, producing 48 redundant
comparisons against the same model surface layer. The single-bin
collapse cuts plot count by ~48× per station with no information loss.
Users who specifically want to inspect a non-default bin can still pin
one (or several) via the [currents-bins CSV](#user-override-currents-bins-csv).

---

## Stage-by-stage pipeline

```text
retrieve_t_and_c_station            →  write_obs_ctlfile          →  write_ofs_ctlfile                    →  get_skill (pair)           →  plotting_*
(per-bin time series +                 (obs station.ctl                (model_station.ctl                      (per-bin .int                 (per-bin HTML
 bin/station metadata)                  with 6 fields)                  + back-patched obs depths)              paired files)                 plots)
```

### 1. Retrieval — `src/ofs_skill/obs_retrieval/retrieve_t_and_c_station.py`

* `get_station_depth(id)` — fetches `/bins.json`; returns the full payload (per-bin `num`, `depth`, `distance`, `is_pics`, `qc_flag` plus top-level `real_time_bin`, `bin_size`, `center_bin_1_dist`).
* `get_station_info(id)` — fetches `/stations/{id}.json`; returns `height_from_bottom` (hfb), `center_bin_1_dist`. **Does not include deployments** — that endpoint must be hit separately.
* `get_station_deployment(id)` — fetches `/stations/{id}/deployments.json` and returns the canonical `orientation`, `sensor_depth`, `measured_depth`, and the per-deployment array. The latent bug at `retrieve_t_and_c_station.py:688-692` (pre-issue-#141) was reading `orientation` from `/stations/{id}.json`'s inlined `deployments` pointer — that endpoint only returns the URL, not the metadata, so every station classified as empty / `unknown` and got bumped into the per-bin fallback.
* `resolve_mounting_type(deployment_info)` — see [Mounting-type classification](#mounting-type-classification).
* `_retrieve_side_looking_currents(...)` — issue #140 happy path: one virtual station at the MDAPI `real_time_bin`, depth pulled from `deployments.sensor_depth` (or `measured_depth - hfb` as fallback). Honours user-pinned bins from the currents CSV, with a WARNING if the user choice diverges from the dissemination bin.
* `_retrieve_per_bin_currents(...)` — `up` / `down` / `unknown` path: iterate every bin reported by `bins.json`, one chunked datagetter call per bin (`&bin=N`), returns `dict[int, DataFrame]`. Each DataFrame carries `df.attrs['bin']`, `df.attrs['depth']`, `df.attrs['orientation']`, `df.attrs['mounting_type']`, `df.attrs['height_from_bottom']`.
* `_get_with_retry` — full-jitter exponential backoff (10 attempts, 10 s base, 120 s cap; retry statuses 403/408/429/500/502/503/504). The audit-test fetch helper at `tests/manual/coops_adcp_orientation_audit_test.py` gets a lighter 4-attempt linear backoff so a single transient blip in ~176 MDAPI calls doesn't fail a CI run.
* Concurrency: 2 CO-OPS workers at the station level during the currents branch (from `_COOPS_CURRENTS_MAX_WORKERS` in `write_obs_ctlfile.py` and the capped `obs_coops_workers` in `get_station_observations.py`). Lower than other variables because an `up`/`down` ADCP fans out to N HTTP calls.

### 2. Obs CTL writer — `src/ofs_skill/obs_retrieval/write_obs_ctlfile.py`

One two-line block per emitted virtual station, with virtual ID
`{parent}_b{NN}`:

```
cb1401_b15 cb1401_b15_cu_cbofs_CO-OPS "Newport News Shipbuilding (bin 15)"
  <lat> <lon> <zdiff> <obs_depth> <shift> <hfb> <mounting_type>
```

Columns on the coord line (CO-OPS currents rows emit **all 7**; other
sources still emit the legacy 6):

| # | Field | Meaning |
|---|-------|---------|
| 1 | lat | Station latitude |
| 2 | lon | Station longitude |
| 3 | zdiff | Datum shift (unused for currents — 0.0) |
| 4 | **obs_depth** | Bin depth (m, positive down). Set from `bin.depth` for `up`/`down`, from `deployments.sensor_depth` for `side`, or 0.0 as a placeholder when the side-looking resolver needs to back-patch from model bathymetry. |
| 5 | shift | Bias shift (unused for currents — 0.0) |
| 6 | **hfb** | `height_from_bottom` (m). Non-zero only for CO-OPS side-looking ADCPs whose MDAPI per-bin depth was null. The side-looking resolver's fallback trigger. |
| 7 | **mounting_type** | Canonical mounting symbol (`side`/`up`/`down`/`unknown`). New as of issue #141 — persists the deployment-endpoint classification so downstream readers don't need to re-derive it. Legacy CTL files written before this field exists are forward-compatible: every consumer treats a missing 7th token as empty string. |

NDBC / USGS / CHS currents rows still emit 6 fields (no `mounting_type`).
The model-side depth indexer (`indexing.py`) reads
`station_ctl_file_extract[idx][3]` positionally — it does **not**
wrap the coord rows in `np.array(...)`, so mixed-width rows in the
same CTL are tolerated. PR #143 replaced the legacy
`np.array(coord_rows)[:, 3][idx]` pattern at five sites after NumPy
2.x started rejecting ragged inputs with "inhomogeneous shape".

### 3. Model CTL writer — `src/ofs_skill/model_processing/write_ofs_ctlfile.py`

Order of operations when `name_var == 'cu'`:

```
extract                  = station_ctl_file_extract(obs_ctl)
list_of_nearest_node     = index_nearest_node(extract[-1], …)
_resolve_side_looking_depths(prop, extract, list_of_nearest_node, model, ctl, …)
list_of_nearest_layer,
list_of_depths           = index_nearest_depth(prop, list_of_nearest_node, model, extract[-1], …)
```

`_resolve_side_looking_depths` is the depth-correction pass for
side-looking ADCPs that didn't carry a deployment-derived
`sensor_depth` at obs-CTL write time (the depth column landed as 0.0
and the side-looking resolver has to back-patch from model bathymetry).
Trigger order:

1. For each coord row: **prefer the 7th token (mounting_type)** — if it
   reads `side`, the row is side-looking regardless of the numeric
   fields. If the 7th token is missing (legacy CTL written before issue
   #141), fall back to `hfb > 0` AND `obs_depth ≤ 0.01`. Skip the row
   if either gate fails.
2. Look up model bathymetry at the nearest node via `_model_bathymetry_at_node`:
   * ROMS: `|h[node]|` (flat index into `h_rho`).
   * FVCOM: `|h[node]|` if present, else deepest `z[:,node,0]`.
   * SCHISM: `|depth[node]|` or bottom of `zcoords`.
3. `obs_depth = max(0.0, water_depth - hfb)`.
4. Mutate field 4 in `extract[-1]` **in place**, so the subsequent `index_nearest_depth` call sees the corrected obs depth and chooses the right vertical model layer.
5. Back-write the updated station.ctl so all downstream readers (pairing, plotting) see the resolved depth.
6. Invalidate the parser cache for that CTL — plotting reads from
   `_OBS_CTL_CACHE` and would otherwise serve the pre-backpatch
   (`depth=0`) row, producing a misleading title.

Each resolution is logged:

```
Side-looking ADCP cb1401_b01: water_depth=13.01 m, hfb=10.30 m -> obs_depth=2.71 m
…
Updated 106 side-looking ADCP obs depths in ./control_files/cbofs_cu_station.ctl
```

### 4. `index_nearest_depth` — `src/ofs_skill/model_processing/indexing.py`

Reads each station's obs depth as `station_ctl_file_extract[idx][3]`
— positional list indexing, **never** wrapping the coord rows in
`np.array(...)`. That guard exists because the CO-OPS currents
rows carry a 7th orientation token while NDBC / USGS / CHS rows do
not, so a CTL file can hold both 7- and 6-field coord rows. NumPy
2.x rejects ragged inputs to `np.array` with "inhomogeneous shape",
which would otherwise crash the whole pipeline on the first
mixed-source currents run.

Because the depth is now correctly populated before this call
(per-bin values for `up`/`down`, sensor_depth or back-patched
bathymetry for `side`), nearest-layer selection is meaningful for
every mounting type.

### 5. Plot-title annotation — `src/ofs_skill/visualization/plotting_functions.py`

`_build_depth_line` composes:

```
<br>Bin NN — Obs depth -X.X m — Model depth -Y.Y m
```

Obs depth lookup (`_lookup_obs_depth`) order:

1. Virtual-ID + CO-OPS + MDAPI `bins[num]` has explicit `depth` → use it.
2. Otherwise fall through to the obs `{ofs}_cu_station.ctl` (now back-patched for PICS bins).
3. If neither has a value, the Obs-depth span is omitted (Model depth still shown).

Model depth is read from the last column of `{ofs}_cu_model_station.ctl` (`list_of_depths[i]` written by stage 3). Both files are cached
in-process (`_MODEL_CTL_CACHE`, `_OBS_CTL_CACHE`).

For non-virtual stations (NDBC / USGS / CHS) the line drops the `Bin NN`
prefix and shows only `Obs depth — Model depth`.

---

## Worked examples (2026-03-27 nowcast run)

### cb0402 Naval Station Norfolk (downward ADCP)

* `deployments.orientation = 'down'`. Per-bin fan-out applies.
* MDAPI `bins[4].depth = 6.26` — used directly.
* CTL coord line for bin 4: `... 0.0  6.26  0.0  0.00  down`.
* Title: `Bin 04 — Obs depth -6.3 m — Model depth -6.1 m`.

### cb1401 Newport News (side-looking — issue #114 single-bin collapse)

* MDAPI bins all have `depth: null`; `distance` ranges 5–193 m along the beam.
* `deployments.orientation = 'side'`, `sensor_depth = 2.71 m`, `real_time_bin = 15`.
* **Emitted: one virtual station `cb1401_b15`** at depth 2.71 m. Pre-#114 this fanned out to 48 virtual stations all at the same resolved depth.
* If the deployment endpoint had returned no `sensor_depth`, the model-side resolver would back-patch from `water_depth − hfb` (`13.01 − 10.30 = 2.71 m`) and reach the same answer.
* Title: `Bin 15 — Obs depth -2.7 m — Model depth -2.9 m`.

### cb1301 Chesapeake City (side-looking, near-bottom)

* `orientation = 'side'`, `sensor_depth = 10.52 m`, `real_time_bin = 10`, `hfb = 0.18 m`.
* Emitted: one virtual station `cb1301_b10` at depth 10.52 m.
* Title: `Bin 10 — Obs depth -10.5 m — Model depth -10.4 m`.

### cb1001 Cove Point LNG Pier (side-looking, hfb > model bathy)

* `orientation = 'side'`, `hfb = 11.91 m`. CBOFS `h = 9.67 m` at the
  nearest rho node — the model doesn't resolve the dredged LNG berth.
* If `deployments.sensor_depth` is populated for this station (it
  was, in the 2026-03-27 snapshot, at 9.49 m), the obs CTL writes
  that value directly and no model-side back-patch is needed.
* If the deployments endpoint were unreachable, the model-side
  resolver would clamp `max(0, 9.67 − 11.91) = 0.0`, pairing the
  station against the surface model layer and logging a WARNING that
  skill metrics for the station may be meaningless. Future
  improvement: swap model bathy for external high-resolution
  bathymetry (NCEI CUDEM) or search a local max-depth neighbourhood
  around the nearest node instead of the point value.

### sfbofs NDBC 46237

* Not a CO-OPS virtual ID → skips the bins-endpoint path.
* Obs depth comes from the `_NDBC` line in `sfbofs_cu_station.ctl`
  (`data_station["DEP01"].mean() = 1.00 m`).
* Title: `Obs depth -1.0 m — Model depth -0.9 m`.

---

## User override: currents-bins CSV

The default pipeline retrieves every bin reported by the MDAPI bins
endpoint for each CO-OPS ADCP station. For a 48-bin station (e.g.
`cb1401`) that's 96 plots (timeseries + rose) per OFS per run. Often
you only want a representative subset, or you need to correct a depth
the model can't resolve (e.g. `cb1001` where `height_from_bottom`
exceeds the model bathymetry at the nearest node).

The `--Currents_Bins_Csv` / `-cb` CLI flag takes a path to a user CSV
that does two things at once:

1. **Filter** — only bins listed in the CSV for a given parent station
   are processed; all other bins are dropped.
2. **Override** — any non-empty `depth` / `orientation` / `name` cell
   replaces the MDAPI-derived value for that bin.

Stations **not** listed in the CSV keep their default "emit all bins"
behaviour.

### CSV schema

Header row is required. Column order is flexible; extra columns are
ignored. Blank lines and `#` comment lines are skipped.

| Column        | Required | Description                                                                                 |
|---------------|----------|---------------------------------------------------------------------------------------------|
| `station_id`  | yes      | Parent CO-OPS station ID (e.g. `cb1001`), **not** the `{parent}_b{NN}` virtual ID.          |
| `bin`         | yes      | Integer bin number as reported by the MDAPI bins endpoint.                                  |
| `depth`       | no       | Obs depth in metres (positive, below surface). Overrides MDAPI `depth` **and** bypasses the side-looking `water_depth - height_from_bottom` resolver. |
| `orientation` | no       | Free-text label (`up`, `down`, `side`, …). Purely advisory — shown in the plot title.       |
| `name`        | no       | Free-text tag appended to the plot's station display label (e.g. `mid-column`).             |

A malformed row is logged as a WARNING and skipped; the rest of the
file continues. Rows for the same `(station_id, bin)` replace each
other — **last one wins**.

### Example

`conf/currents+bins.csv.example` in this repo:

```csv
station_id,bin,depth,orientation,name
# Keep 3 bins at Cove Point, with a hand-picked depth for the middle
# one (model bathymetry mis-resolves the LNG berth here).
cb1001,1,3.5,up,
cb1001,15,9.0,up,mid-column
cb1001,30,13.5,up,near-surface

# Keep 1 representative bin at Chesapeake City (all 23 bins are at
# roughly the same depth anyway — it's side-looking).
cb1301,10,,,near-bottom
```

### Usage

```bash
# Works on both the obs-retrieval CLI...
python bin/obs_retrieval/get_station_observations_cli.py \
    -o cbofs -p ./ -s '2026-03-27T00:00:00Z' -e '2026-03-28T00:00:00Z' \
    -d MLLW -so co-ops -vs currents \
    -cb conf/currents+bins.csv.example

# ...and the full 1D pipeline:
python bin/visualization/create_1dplot.py \
    -o cbofs -p ./ -s '2026-03-27T00:00:00Z' -e '2026-03-28T00:00:00Z' \
    -d MLLW -ws nowcast -t stations -vs currents -so co-ops \
    -cb conf/currents+bins.csv.example
```

### What changes in the output

Given the CSV above (which would also reuse `cb1001`'s side-looking
classification rather than override to `up` in real-world use), the
4-entry `cbofs_cu_station.ctl` looks like this with the 7-field coord
line introduced by issue #141:

```
cb1001_b01 cb1001_b01_cu_cbofs_CO-OPS "Cove Point LNG Pier (SL-ADP) (bin 01)"
  38.403 -76.384 0.0  3.50  0.0  0.00  up
cb1001_b15 cb1001_b15_cu_cbofs_CO-OPS "Cove Point LNG Pier (SL-ADP) (bin 15 / mid-column)"
  38.403 -76.384 0.0  9.00  0.0  0.00  up
cb1001_b30 cb1001_b30_cu_cbofs_CO-OPS "Cove Point LNG Pier (SL-ADP) (bin 30 / near-surface)"
  38.403 -76.384 0.0  13.50  0.0  0.00  up
cb1301_b10 cb1301_b10_cu_cbofs_CO-OPS "Chesapeake City (bin 10 / near-bottom)"
  39.531 -75.828 0.0  0.00  0.0  0.18  side
```

Notes on what the depth column reflects:

- `cb1001_b01` → `3.50` (user-supplied; `hfb` column reset to `0.00`
  because an explicit depth bypasses the side-looking resolver).
- `cb1001_b15` → `9.00` (user-supplied, same handling).
- `cb1301_b10` → `0.00` with `hfb = 0.18` — no depth was supplied in
  the CSV, so the normal side-looking resolver runs at model-CTL time
  and back-patches the depth to `water_depth - 0.18 m`.
- Mounting tokens come from the user's `orientation` column when set
  (passed through `canonicalize_mounting_symbol` so values like
  `Side-Looking` still emit a clean `side`), otherwise from MDAPI's
  `deployments.orientation` for the parent station.

### Behaviour matrix

| CSV row for this bin   | Depth source               | Side-looking resolver (`hfb`) |
|------------------------|----------------------------|-------------------------------|
| absent                 | MDAPI `bin.depth` if present; else `_resolve_side_looking_depths(model_h - hfb)` at model-CTL time | runs |
| present, `depth` empty | same as default (MDAPI / resolver) | runs |
| present, `depth` set   | **user value** (4th column of `station.ctl` verbatim) | skipped (`hfb` written as `0.00` so the resolver early-exits) |

Plots inherit the new annotation automatically — the title reads
`Bin NN / mid-column — Obs depth -X.X m — Model depth -Y.Y m` for
rows with a `name` override, or the standard `Bin NN — …` line for
rows without.

### Caveats

- The CSV is **not** evaluated against the obs inventory before
  retrieval runs. If you name a bin the datagetter doesn't return
  (e.g. because the ADCP was offline during the window), a WARNING is
  logged and that row is skipped — no CTL entry is emitted.
- The filter only applies to CO-OPS ADCP (virtual-ID) stations.
  NDBC / USGS / CHS currents stations ignore the CSV.
- A user-supplied `depth` short-circuits the side-looking resolver. If
  your goal is to *correct* only specific bins while letting the
  resolver handle the rest of a station, leave the `depth` column
  empty on those rows and only fill it on the bins you want to pin.

### Clean-start verification

Cached `.int` paired files, `.obs` files, and pre-existing `cu` CTLs
from a previous run are reused transparently on a default re-run, which
masks regressions when the resolver produces a different depth or when
the bin list changes. Delete the per-bin artefacts before a verification
pass so the pipeline rebuilds from scratch:

```bash
rm -f control_files/{cbofs,sfbofs}_cu_station.ctl \
      control_files/{cbofs,sfbofs}_cu_model_station.ctl \
      data/observations/1d_station/*_cu_station.obs \
      data/model/1d_node/*cu*nowcast* \
      data/skill/1d_pair/*cu*nowcast* \
      data/visual/*_b*_currents_*.html
```

---

## Co-located ADCP + tide gauge at PORTS sites

PORTS sites routinely have a CO-OPS tide gauge and a CO-OPS currents
ADCP within a few hundred metres of each other — close enough that
rounding lat/lon to 2 decimals (≈ 1.1 km grid) collapses them. The
inventory dedup in `get_inventory_datasets`
(`src/ofs_skill/obs_retrieval/ofs_inventory_stations.py`) used to
group by `(Source, round(X,2), round(Y,2))` and aggregate with
`agg('first')` for `ID` and `agg('max')` (boolean OR) for the
capability flags. At Old Port Tampa:

| ID       | Type            | Lat     | Lng      | Rounded         |
|----------|-----------------|---------|----------|-----------------|
| `8726607` | Tide gauge     | 27.8578 | -82.5528 | (27.86, -82.55) |
| `t02010`  | Currents ADCP  | 27.8629 | -82.5537 | (27.86, -82.55) |

Both rounded to the same grid cell. `agg('first')` kept the
tide-gauge ID (it was inserted earlier in the per-source dict
because the water-level inventory pass runs before the currents
pass). `agg('max')` OR'd `has_cu=True` onto the kept row.
Downstream currents retrieval then fired against `station=8726607`
and got 404 on `/deployments.json` and 400 on the datagetter — the
real ADCP was silently dropped from the inventory.

PR #143 (commit `700b2da`) switched the groupby key to
`(Source, ID)`. Every per-source inventory module already emits one
row per unique station ID, so this is a defensive no-op for healthy
inputs and never merges two distinct IDs. Cross-source dedup
remains intentionally disabled by keeping `Source` in the key.

Regression coverage: `tests/inventory_dedup_test.py` exercises the
Old Port Tampa case, within-source ID-dup OR behaviour, and the
cross-source preservation guarantee.

---

## File inventory

```
src/ofs_skill/obs_retrieval/retrieve_t_and_c_station.py
    get_station_depth, get_station_info, get_station_deployment
    resolve_mounting_type, canonicalize_mounting_symbol,
        emit_adcp_mounting_summary
    _resolve_side_real_time_bin, _resolve_side_sensor_depth
    _retrieve_side_looking_currents  (issue #114 / #140 happy path)
    _retrieve_per_bin_currents       (up / down / unknown)
    _retrieve_currents_legacy_fallback
    _rate_limited_get, _get_with_retry, _fetch_currents_chunked

src/ofs_skill/obs_retrieval/write_obs_ctlfile.py
    _process_coops_station_currents (7-field coord line, bin_overrides)
    _process_usgs / _ndbc / _chs station (6-field coord line for cu)
    _COOPS_CURRENTS_MAX_WORKERS = 2
    write_obs_ctlfile(..., currents_bins_csv=None)
    emit_adcp_mounting_summary called at end of currents branch

src/ofs_skill/obs_retrieval/ofs_inventory_stations.py
    get_inventory_datasets — dedup by (Source, ID); see "Co-located
        ADCP + tide gauge at PORTS sites"

src/ofs_skill/obs_retrieval/currents_bins_override.py
    BinSpec, load_currents_bins_csv, bin_spec_lookup

src/ofs_skill/obs_retrieval/get_station_observations.py
    _split_virtual_currents_id (parses {parent}_b{NN})
    obs_coops_workers capped at 2 when variable == 'currents'
    forwards prop.currents_bins_csv into write_obs_ctlfile

src/ofs_skill/model_processing/write_ofs_ctlfile.py
    _model_bathymetry_at_node, _resolve_side_looking_depths
        (trigger on 7th token == 'side' first, fall back to hfb > 0
         for legacy CTLs)

src/ofs_skill/model_processing/indexing.py
    Positional indexing: station_ctl_file_extract[idx][3]
        (NO np.array(...) wrap — tolerates ragged rows from
         CO-OPS 7-field + NDBC 6-field mixes)

src/ofs_skill/visualization/plotting_functions.py
    _build_depth_line, _lookup_obs_depth,
    _load_obs_station_depths, _load_model_station_depths
    ADCP-type line shown in plot titles (HTML + static PNG)

bin/obs_retrieval/get_station_observations_cli.py
bin/visualization/create_1dplot.py
    `-cb / --Currents_Bins_Csv` CLI flag → prop.currents_bins_csv

conf/currents+bins.csv.example
    reference CSV with commented examples

tests/coops_currents_bins_test.py          # currents-bins CSV parsing + apply
tests/currents_bins_override_test.py       # BinSpec + lookup behaviour
tests/coops_adcp_mounting_test.py          # mounting-symbol canonicaliser
tests/coops_adcp_inventory_regression_test.py
    Asserts every CO-OPS currents station in every checked-in
    inventory CSV resolves to {side, up, down} (never unknown).
    Driven by tests/fixtures/coops_adcp_audit_snapshot.csv.
tests/manual/coops_adcp_orientation_audit_test.py
    Live MDAPI audit of every CO-OPS currents station (~88).
    Pytest -m manual; not in default CI. Has retry/backoff so a
    single transient blip in ~176 calls doesn't kill the run.
tests/inventory_dedup_test.py
    Old Port Tampa preservation + within-source ID-dup OR +
    cross-source preservation.
tests/indexing_ragged_ctl_test.py
    Static + positive guard against re-introducing
    np.array(station_ctl_file_extract)[:, 3] which fails on
    NumPy 2.x with ragged CO-OPS + NDBC rows.
```

---

## Operational notes

* Every new or missing bin on an `up`/`down` ADCP triggers a datagetter
  call. Side-looking stations only ever issue one datagetter call
  (the dissemination bin) regardless of how many physical bins are
  reported — issue #114's single-virtual-station collapse. A warm run
  through all of cbofs currents takes ~3–5 min; the time is
  dominated by `up`/`down` stations.
* Rate-limiting + retry: all CO-OPS GETs route through
  `_rate_limited_get` (semaphore=2, 0.5 s minimum gap) →
  `_get_with_retry` (10 attempts, 10 s base, 120 s cap, retry on
  403/408/429/5xx). End-of-run summary log at WARNING when any chunk
  dropped or backup used; grep via `'CO-OPS retrieval summary'`.
* Mounting-type tally at the end of every currents run:
  `emit_adcp_mounting_summary` prints a one-line breakdown of how
  many `side`/`up`/`down`/`unknown` stations were processed. Useful
  for spotting an MDAPI vocabulary drift or a station whose
  deployment-endpoint outage flipped it to `unknown`.
* The obs station.ctl is **rewritten** by `_resolve_side_looking_depths`
  when any side-looking row needs back-patching. Pre- and
  post-resolution state can be diffed by snapshotting the file before
  the model CTL step.
* Pre-existing `{ofs}_cu_station.ctl` files written before issue
  #141 will have 6 coord fields (no `mounting_type` 7th token). The
  side-looking resolver still triggers correctly on them via the
  `hfb > 0` legacy gate. New runs regenerate the 7-field format
  automatically; no manual cleanup needed.
* `height_from_bottom > model_bathy` is a genuine model-vs-observation
  mismatch, not a bug. The clamp to 0.0 produces a near-surface pair
  rather than a negative depth; an out-of-band note on the plot may be
  worth adding later.
* **CO-OPS observed-data vs predicted-data**: the pipeline queries
  `product=currents` (observed ADCP). Some PORTS stations have an
  active MDAPI deployment record but no observed currents data
  flowing — the PORTS DataPlot page falls back to
  `product=currents_predictions` (harmonic predictions) in that
  case. The skill pipeline's "no bins with data" message reports
  the observed state honestly; cross-check with
  `datagetter?product=currents&station={id}&date=latest` before
  treating it as a pipeline bug. Verified Tampa Bay example: t02010
  live, t01010 / t03010 / t04010 observed-currents-empty for months
  or years despite MDAPI claiming they're deployed.
* **`obs_water_depth` in skill CSVs (known issue)**: the
  per-bin `obs_water_depth` column in
  `skill_{ofs}_currents_*.csv` currently reads the `hfb`
  (column 6) value rather than the per-bin `obs_depth` (column 4)
  for CO-OPS ADCPs, so all bins at a station show the same value.
  `mod_water_depth` is correct per bin. Not blocking; downstream
  consumers should prefer the model-side column or read depths
  from the obs CTL directly.
