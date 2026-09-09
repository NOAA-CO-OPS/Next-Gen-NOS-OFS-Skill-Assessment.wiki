## The `-b` (Build-Ctl-Only) Flag in `get_node_cli.py`

The `-b` (or `--Build_Ctl_Only`) flag activates a specialized preview mode that maps observation stations to model nodes but intentionally halts the program before executing the computationally heavy time-series extraction. This mode writes control files -- along with an interactive map and a CSV report -- and gives you a fast, lightweight way to inspect and hand-edit the observation-model station matches within the `.ctl` files *before* committing to a full extraction run. If a station maps to an undesirable or dry node, you can fix it manually in the control file, and proceed with the full skill assessment pipeline using your corrected matches. 

### Target Scripts

The `-b` flag is passed as an argument to the **`get_node_cli.py`** command-line script. This script parses the input and activates the "build-ctl-only" logic within the core **`get_node_ofs.py`** processing script.

### Key Features

* **Stops Early:** Halts processing in `get_node_ofs.py` immediately after building the model control (`.ctl`) files, bypassing the multi-hour batch extraction steps.
* **Forces a Rebuild:** Deletes any existing control files for your selected variables to ensure the newly generated files reflect your current run's specific date window and configuration.
* **Generates Match Reports:** Produces a detailed distance report comparing matched observation and model stations, outputting both a CSV file and an interactive mapping visualization.
* **Tracks Unmatched Stations:** Utilizes a `StationLedger` to record exactly why an observation station failed to match, such as falling outside the maximum acceptable distance cutoff.
* **Auto-Fetches Observations:** If observation control files are missing from your directory, `get_node_cli.py` triggers an automatic data retrieval step via `_ensure_obs_ctl` so the build process has the empirical data it needs to perform the matching.

### Complementary Flags

* **`--No_Map`**: Skips generating the interactive station-pair map during the build process, outputting only the CSV distance report to save processing time[cite: 2].
* **`-so` / `--Station_Owner`**: Specifies a comma-separated list of station owners (e.g., `co-ops`, `ndbc`, `usgs`, `chs`) to retrieve when the script auto-fetches missing observations[cite: 2].

### Outputs

1) Model control files in `./control_files`
2) Observation control files, if absent prior to run, in `./control_files`
3) Interactive map of observation-model pairs in `./data/visual/plotly_maps/`
4) CSV report of matches and non-matches in `./control_files`

### Usage Examples

**Basic Build-Only Run:**
```bash
python get_node_cli.py -o cbofs -s 2023-01-01T00:00:00Z -e 2023-01-02T00:00:00Z -b
```

**Build without Interactive Maps:**
```bash
python get_node_cli.py -o cbofs -s 2023-01-01T00:00:00Z -e 2023-01-02T00:00:00Z -b --No_Map
```

**Fetch Specific Station Owners During a Build:**
```bash
python get_node_cli.py -o cbofs -s 2023-01-01T00:00:00Z -e 2023-01-02T00:00:00Z -b -so co-ops,ndbc
```