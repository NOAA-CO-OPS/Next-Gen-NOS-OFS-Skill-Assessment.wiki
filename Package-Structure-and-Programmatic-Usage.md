This repository is structured as a modern Python package, making it suitable for both command-line usage and programmatic integration into other projects. This page describes the repository layout and how to use the package from your own Python code. For installation, see [Setup and Installation](Setup-and-Installation).

## Table of contents

- [Repository layout](#repository-layout)
- [Package organization](#package-organization)
- [Programmatic usage](#programmatic-usage)
- [Benefits of the package structure](#benefits-of-the-package-structure)

## Repository layout

After cloning or downloading, you will see a directory structure like this:

![Directory structure](images/main_directory_structure.png)

The main, top-level directory that contains 'bin', 'conf', etc. is referred to throughout this wiki as your `working directory` (although output can also be written elsewhere -- see the [Configuration File Reference](Configuration-File-Reference)). The table below summarizes the directories and files inside it. _(Note --> there is a directory and a file named '.git*' in the main directory, and they're not needed to run the skill assessment, so you can ignore those.)_

|Directory or file|Purpose|
|:---|:---|
|bin|directory that holds the entry-point python scripts, grouped in sub-directories that correspond to the four skill assessment modules: observation retrieval, model post-processing, calculation of skill statistics, and visualization.|
|src/ofs_skill|the importable Python package with all reusable library code (see below).|
|conf|directory that holds software configuration and data files. You will need to create 'ofs_dps.conf' before running the software (see the [Configuration File Reference](Configuration-File-Reference)).|
|log|directory that holds logging output in a text file.|
|ofs_extents|directory that holds shapefiles used for defining the spatial extent of each OFS.|
|environment.yml|file used to create your conda environment (see [Setup and Installation](Setup-and-Installation)).|
|Makefile|one-command developer setup -- `make setup` (see [Setup and Installation](Setup-and-Installation)).|
|LICENSE.TXT|text file with software license information.|
|README.md|repository landing page with a quick start and links to this wiki.|

## Package organization

The codebase is organized into two main sections:

**📁 `bin/` - Command-Line Interface (CLI) Scripts**
- Contains user-facing scripts for running skill assessments
- `bin/visualization/create_1dplot.py` - 1D station skill assessment
- `bin/visualization/create_2dplot.py` - 2D field skill assessment
- `bin/visualization/gui_launcher.py` - Launcher menu for all graphical interfaces
- `bin/skill_assessment/do_iceskill.py` - Great Lakes ice skill assessment
- `bin/obs_retrieval/get_station_observations_cli.py` - Observation retrieval
- `bin/model_processing/get_node_cli.py` - Model time series extraction
- These scripts can be called from the command line with arguments, or without required arguments to open a GUI (see [Graphical User Interfaces](Graphical-User-Interfaces))

**📦 `src/ofs_skill/` - Importable Python Package**
- Contains all reusable library code organized into modules:
  - `model_processing/` - OFS model data processing and configuration
  - `obs_retrieval/` - Observation data retrieval from CO-OPS, NDBC, USGS, CHS
  - `skill_assessment/` - Statistical skill metric calculations
  - `visualization/` - Plotting and visualization functions
  - `utils/` - Shared utilities

## Programmatic usage

The package can be imported and used programmatically in your own Python scripts:

```python
from ofs_skill.model_processing import ModelProperties, get_model_source
from ofs_skill.obs_retrieval import get_station_observations
from ofs_skill.skill_assessment import get_skill

# Configure and run skill assessment
props = ModelProperties()
props.ofs = 'cbofs'
props.datum = 'MLLW'
props.start_date_full = '2025-01-15T00:00:00Z'
props.end_date_full = '2025-01-16T00:00:00Z'

# Retrieve observations and run skill assessment
get_station_observations(props, logger)
get_skill(props, logger)
```

For detailed API documentation and usage examples, see these documents in the repository:
- **[API_REFERENCE.md](../blob/main/API_REFERENCE.md)** - Complete API documentation with examples
- **[MIGRATION_GUIDE.md](../blob/main/MIGRATION_GUIDE.md)** - Guide for programmatic usage patterns

## Benefits of the package structure

✅ **Backward Compatible** - All CLI scripts work as before the package restructuring
✅ **Installable Package** - Can be installed via pip for system-wide availability
✅ **Reusable Components** - Import specific functions into your own projects
✅ **Better IDE Support** - Auto-completion and type checking work properly
✅ **Modern Python Practices** - Follows standard package structure conventions
