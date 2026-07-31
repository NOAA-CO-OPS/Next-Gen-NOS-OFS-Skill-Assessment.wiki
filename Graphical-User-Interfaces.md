Most pipeline scripts in this package can be run through a graphical interface instead of typing command-line arguments. A central **launcher** opens any of the five available tools, or you can open a specific GUI directly from its entry-point script.

## Table of contents

- [Launching the GUI](#launching-the-gui)
- [Shared GUI behavior](#shared-gui-behavior)
- [1D Skill Assessment (Station)](#1d-skill-assessment-station)
- [2D Skill Assessment (Field)](#2d-skill-assessment-field)
- [GLOFS Ice Skill Assessment](#glofs-ice-skill-assessment)
- [Observation Retrieval](#observation-retrieval)
- [Model Time Series Extraction](#model-time-series-extraction)

## Launching the GUI

After installing the package (`pip install -e .`, see [Setup and Installation](Setup-and-Installation)), use any of the following:

```bash
# Open the launcher menu (recommended starting point)
ofs-skill-gui

# Or run the launcher script directly
python ./bin/visualization/gui_launcher.py
```

The launcher presents a menu of all available tools:

![NOS OFS Skill Assessment GUI launcher](images/gui_launcher.png)

Each tool can also be opened on its own by calling its entry-point script **without** the required OFS argument:

| Tool | GUI launch command |
|:---|:---|
| 1D Skill Assessment (Station) | `python ./bin/visualization/create_1dplot.py` |
| 2D Skill Assessment (Field) | `python ./bin/visualization/create_2dplot.py` |
| GLOFS Ice Skill Assessment | `python ./bin/skill_assessment/do_iceskill.py` |
| Observation Retrieval | `python ./bin/obs_retrieval/get_station_observations_cli.py` |
| Model Time Series Extraction | `python ./bin/model_processing/get_node_cli.py` |

The same commands are available as console scripts after `pip install -e .`: `create-1dplot`, `create-2dplot`, `do-iceskill`, `get-station-observations`, and `get-node-ofs` (run without `-o` / `-OFS` to open the GUI).

## Shared GUI behavior

All GUIs share the same layout and workflow:

1. **Fill in the form** — home directory, config file, OFS, date range, and tool-specific options. Hover the **ⓘ** icons next to labels for short help text.
2. **Submit** — the GUI validates required fields and date ranges, then shows a **review dialog** summarizing your run parameters.
3. **Launch** — confirm in the review dialog to start the pipeline. A progress overlay appears while the run executes in the background; keep the window open until it finishes.

Common settings (home directory, config path, OFS, dates, hours, and datum where applicable) are **remembered across GUIs** and restored the next time you open any tool, so you do not need to re-enter them for every run.

Use **Reset to defaults** at the bottom of any form to clear fields back to their starting values.

## 1D Skill Assessment (Station)

The 1D GUI is the full station-based skill assessment form. It collects general paths, time range, whichcasts, datum, station providers, variables, and advanced options such as forecast-horizon skill and currents-bins CSV.

**Quick Run Mode** (1D only): after selecting a home directory and OFS, click **⚡ Quick Run Mode** to start a one-click assessment of the most recent available model cycle without filling every field manually. Quick Run uses a 24-hour window ending one day after the chosen cycle, runs nowcast and forecast_a, all default station providers and variables, station file type, and a per-OFS default datum (IGLD85 for Great Lakes, NAVD88 for STOFS, MLLW for tidal coastal OFSes).

![1D skill assessment GUI — general settings and time range](images/1d_part1.png)

![1D skill assessment GUI — datum, providers, variables, and advanced options](images/1d_part2.png)

Click **Run skill assessment!** after reviewing your inputs. The pipeline is the same as running `create_1dplot.py` from the command line ([Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment)).

## 2D Skill Assessment (Field)

The 2D GUI collects home directory, config, OFS, date range, and whichcasts (nowcast and/or forecast_b). It runs the same pipeline as `create_2dplot.py` ([2D Skill Assessment](2D-Skill-Assessment)).

![2D skill assessment GUI](images/2d.png)

## GLOFS Ice Skill Assessment

The ice GUI is limited to Great Lakes OFSes. In addition to paths, dates, and whichcasts, it exposes **Daily average** and **Time step** (hourly or daily) options used by `do_iceskill.py` ([Great Lakes Ice Skill Assessment](Great-Lakes-Ice-Skill-Assessment)).

![GLOFS ice skill assessment GUI](images/ice_skill.png)

## Observation Retrieval

The observation retrieval GUI fetches station observations without running the full skill assessment. It includes datum selection, station providers, variables, and an expandable **Advanced** section for optional currents-bins CSV input.

![Observation retrieval GUI](images/obs_retrieval.png)

## Model Time Series Extraction

The model time series GUI wraps `get_node_cli.py`. It supports datum, file type (stations or fields), whichcasts, forecast hour, variables, and advanced options including forecast-horizon assessment.

![Model time series extraction GUI](images/model_time_Series.png)
