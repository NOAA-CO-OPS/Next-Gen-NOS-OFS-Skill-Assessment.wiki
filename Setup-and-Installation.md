
This page describes how to get the code and set up the Skill Assessment software. There are three installation routes:

- **[`make setup`](#quick-start-make-setup)** — a single command that creates the conda environment, installs the package, and installs the git pre-commit hooks. Recommended for contributors/developers.
- **[pip + venv](#manual-route-1-pip--venv)** — the standard Python approach; works on all platforms without conda.
- **[Manual conda](#manual-route-2-condaminiconda)** — step-by-step conda commands, including a beginner-friendly walkthrough.

All routes end at the same place: an environment with the package installed. Afterward, continue with [After setup](#after-setup) (configuration + optional USGS API key).

## Table of contents

- [Getting the code](#getting-the-code)
- [Quick start: make setup](#quick-start-make-setup)
  - [Prerequisites](#prerequisites)
  - [Target reference](#target-reference)
  - [What each target does](#what-each-target-does)
  - [Keeping your environment up to date](#keeping-your-environment-up-to-date)
  - [Customizing the environment name](#customizing-the-environment-name)
  - [Windows notes](#windows-notes)
- [Manual route 1: pip + venv](#manual-route-1-pip--venv)
- [Manual route 2: conda/Miniconda](#manual-route-2-condaminiconda)
- [Configuring a USGS API key](#configuring-a-usgs-api-key)
- [Troubleshooting](#troubleshooting)
- [After setup](#after-setup)

## Getting the code

There are two main ways to create a local copy of the GitHub skill assessment repository: cloning and downloading.

**Cloning** retains the repository development (commit) history and a direct connection between the local and remote repositories. It is recommended if you'd like to easily keep your local repository up-to-date with changes to the remote repository, access development branches, or develop the software. To clone, you will first need to install [Git](https://git-scm.com/downloads) (for NOAA users, Git Bash is an approved software package that can be self-installed). Then [use SSH to clone and create a local repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository#cloning-a-repository).

**Downloading** does not retain development history or a connection to the remote repository, and only contains the main code branch. It is better suited for users who are not developing the software, and is easier to set up -- but you will need to re-download the entire package each time it is updated on GitHub. To download, click the green 'Code' dropdown button on the main page of the repository, select Download ZIP, and unzip it to the location where you'd like to run the software.

![How to download repository](images/download_button.png)

The top-level directory that contains 'bin', 'conf', etc. is referred to throughout this wiki as your `working directory`. See [Package Structure and Programmatic Usage](Package-Structure-and-Programmatic-Usage) for a tour of the repository layout.

## Quick start: make setup

From the repository root:

```bash
make setup
conda activate ofs_dps
```

That's it. `make setup` will:

1. **Create (or update) the conda environment** `ofs_dps` from `environment.yml`, automatically using [mamba](https://mamba.readthedocs.io/) as the solver if it is available (much faster), falling back to conda otherwise.
2. **Install the package in development mode** into that environment (`pip install -e ".[dev]"`), including the developer tools (pytest, pytest-cov, black, flake8, mypy, and friends).
3. **Install the pre-commit git hooks** from `.pre-commit-config.yaml`, so linting and formatting checks run automatically on every commit.

The command is idempotent — running it again is safe. If the environment already exists it is updated in place (see [Keeping your environment up to date](#keeping-your-environment-up-to-date)).

### Prerequisites

- **A conda distribution** — any of Miniforge, Miniconda, Anaconda, or Mambaforge works. The Makefile locates the solver via the `CONDA_EXE` environment variable, which every distribution sets when you run `conda init` for your shell. If you have never run `conda init`, do that once and reopen your terminal.
- **GNU Make** — preinstalled on virtually all Linux distributions and on macOS (via the Xcode Command Line Tools). See [Windows notes](#windows-notes) for Windows.
- **mamba (optional but recommended)** — if mamba is on your `PATH` or installed in your conda base environment, the Makefile detects it automatically and uses it for environment solves, which is significantly faster than classic conda. Miniforge and Mambaforge ship with mamba out of the box. No configuration is needed; run `make info` to see which solver was detected.

### Target reference

Running `make` with no arguments (or `make help`) prints this summary:

| Target | What it does |
|---|---|
| `make setup` | Full developer setup: `env` + `install` + `pre-commit` |
| `make env` | Create the `ofs_dps` conda environment, or update it if it already exists |
| `make install` | Install the package in development mode (`pip install -e ".[dev]"`) into the environment |
| `make pre-commit` | Install the pre-commit git hooks into `.git/hooks` |
| `make info` | Show the detected solver (mamba/conda), environment name, and related paths |
| `make clean` | **Remove** the `ofs_dps` conda environment |
| `make help` | Show the target summary (this is the default target) |

### What each target does

#### `make env`

Creates or updates the conda environment from `environment.yml`:

- If the environment does **not** exist yet: `<solver> env create -f environment.yml -n ofs_dps --yes`
- If it **does** exist: `<solver> env update -f environment.yml -n ofs_dps --prune`

The `--prune` flag removes packages that are no longer listed in `environment.yml`, so the environment converges to exactly what the file specifies. `<solver>` is mamba when available, conda otherwise.

> **Note:** the environment is named `ofs_dps` (matching the `name:` field in `environment.yml`), and that name is used throughout this wiki. The [manual conda route](#manual-route-2-condaminiconda) creates the same environment — pick one route and stick with it to avoid maintaining two copies of the environment.

#### `make install`

Runs `pip install -e ".[dev]"` **inside** the `ofs_dps` environment (via `conda run`), so you do not need to activate the environment first. The `-e` (editable) flag means changes you make to the source code take effect immediately without reinstalling. The `[dev]` extra installs the developer toolchain: pytest, pytest-cov, black, flake8, mypy, type stubs, and ipython.

#### `make pre-commit`

Runs `pre-commit install` inside the environment, wiring the hooks from `.pre-commit-config.yaml` into your local `.git/hooks`. After this, formatting and lint checks run automatically on `git commit`.

#### `make info`

Prints the detected solver, the environment name, and the relevant conda/mamba paths (`CONDA_EXE`, `CONDA_PREFIX`, `MAMBA_ROOT_PREFIX`). Useful for diagnosing setup problems before filing an issue — include its output in bug reports about installation.

#### `make clean`

Deletes the `ofs_dps` conda environment entirely (`env remove`). Use this for a fresh start; follow with `make setup` to rebuild.

### Keeping your environment up to date

After pulling changes that modify `environment.yml` or `pyproject.toml`, simply re-run:

```bash
make setup
```

The environment is updated in place (with stale packages pruned), the editable install is refreshed, and the hooks are re-installed. Re-running is always safe.

### Customizing the environment name

The environment name is a Makefile variable and can be overridden on the command line:

```bash
make setup ENV_NAME=my_ofs_env
conda activate my_ofs_env
```

All targets (`env`, `install`, `pre-commit`, `clean`) respect the override — just remember to pass the same `ENV_NAME` every time, including to `make clean`.

### Windows notes

The Makefile is fully cross-platform, with Windows-specific solver detection built in. To use it on Windows you need:

1. **Git for Windows** — provides `sh.exe`, which the Makefile recipes use. If you cloned this repository you almost certainly have it already.
2. **GNU Make** — not included with Git for Windows. The easiest way to get it is through conda itself:

   ```
   conda install -n base make
   ```

   (Alternatives: `winget install GnuWin32.Make`, or `choco install make`.)

3. Run `make` from the **Anaconda/Miniforge Prompt** (or any shell where `conda init` has been run), so that `CONDA_EXE` is set.

Mamba detection works on Windows too — the Makefile checks the conda distribution's `Scripts` and `Library/bin` directories for `mamba.exe`.

## Manual route 1: pip + venv

This is the standard Python approach and works on all platforms without conda:

**Step 1: Create a virtual environment**
```bash
# Create virtual environment
python -m venv .venv

# Activate on Windows (Git Bash)
source .venv/Scripts/activate

# Activate on Windows (CMD)
.venv\Scripts\activate

# Activate on Linux/macOS
source .venv/bin/activate
```

**Step 2: Install the package**
```bash
# Install in development/editable mode (recommended for development)
pip install -e .

# Or install directly from GitHub
pip install git+https://github.com/NOAA-CO-OPS/Next-Gen-NOS-OFS-Skill-Assessment.git
```

**Step 3: Run scripts**
```bash
# After installation, you can run scripts directly
python bin/visualization/create_1dplot.py -p ./ -o cbofs ...
```

> **Note:** Always activate your virtual environment before running the software.

## Manual route 2: conda/Miniconda

If you prefer using conda for environment management but don't want to use the Makefile, you can run the equivalent commands yourself.

If you are new to Python and conda: **Miniconda** manages Python environments and packages for you, bundling everything required by the skill assessment into a loadable environment. Miniconda can be [downloaded freely](https://www.anaconda.com/docs/getting-started/miniconda/install) and also installs Python and the Anaconda Prompt, a command-line interface. If you are a NOAA employee, you can self-install it from the approved software list, or ask your friendly local IT professional.

After installing, open a terminal (or Anaconda Prompt on Windows), use `cd` to navigate to your `working directory` where `environment.yml` is located, and run:

```bash
# Create conda environment from environment.yml
conda env create --name ofs_dps --file=environment.yml

# Activate environment
conda activate ofs_dps

# Install package in editable mode
pip install -e .
```

All of the required packages are now installed and self-contained in the `ofs_dps` environment. ***Always make sure the environment is activated (using the command above) before running the software.***

## Configuring a USGS API key

The USGS Water Data API has rate limits:
- **Without API key:** 50 requests/hour
- **With API key:** 1,000 requests/hour

For production use, an API key is required. First, request a free key from the
[USGS Water Data API](https://api.waterdata.usgs.gov). Then choose one of the
options below.

### Option A — Config file (recommended)

1. Copy the example template to create your config file:

   ```bash
   cp conf/api_keys.conf.example conf/api_keys.conf
   ```

2. Open `conf/api_keys.conf` in a text editor and add your key. The file
   uses a simple `KEY=VALUE` format:

   ```ini
   # API Keys Configuration
   # Lines starting with # are comments and are ignored.
   # Keys with empty values are skipped.

   # USGS Water Data API key
   API_USGS_PAT=your-api-key-here
   ```

   Replace `your-api-key-here` with the key you received from USGS.

3. That's it. The key is loaded automatically whenever `ofs_skill.obs_retrieval`
   is imported -- no extra code or setup required. The `conf/api_keys.conf`
   file is listed in `.gitignore`, so your key will never be committed to the
   repository.

4. To verify the key was loaded correctly, run a quick check in Python:

   ```python
   import os
   from ofs_skill.obs_retrieval import load_api_keys

   load_api_keys()  # also called automatically on import
   print(os.environ.get("API_USGS_PAT", "NOT SET"))
   ```

### Option B — Conda environment variable

If you prefer to set the key through conda instead of a config file, use
`conda env config vars set` to attach it to your conda environment.

Bash:

```bash
# Set the API key as an environment variable in the conda environment
conda env config vars set API_USGS_PAT=<your-api-key> -n ofs_dps

# Reactivate the environment for the variable to take effect
conda deactivate
conda activate ofs_dps

# Verify the key is set
echo $API_USGS_PAT
```

Anaconda PowerShell:

```powershell
conda activate ofs_dps
conda env config vars set API_USGS_PAT=<your-api-key>
conda deactivate
conda activate ofs_dps
echo $env:API_USGS_PAT
```

> **Note:** Environment variables always take precedence over the config file.
> If `API_USGS_PAT` is already set in your environment (via conda, CI, or
> `export`), the value in `conf/api_keys.conf` is ignored.

## Troubleshooting

**`make env` fails immediately, or `make info` shows an empty solver.**
`CONDA_EXE` is not set in your shell. Run `conda init <your-shell>` once, open a new terminal, and try again. On Windows, use the Anaconda/Miniforge Prompt.

**`make: command not found`.**
GNU Make is not installed — see [Prerequisites](#prerequisites) and [Windows notes](#windows-notes).

**The environment exists but `make env` tries to create it again (or vice versa).**
Existence is detected by searching `conda env list` output for the environment name. Run `make info` and `conda env list` to compare; if you created the environment under a different name, pass `ENV_NAME=<that-name>`.

**Solver is slow.**
Classic conda was detected. Install mamba into your base environment (`conda install -n base mamba`) or switch to Miniforge, then re-run — `make info` should now report mamba.

**I want a completely clean rebuild.**

```bash
make clean
make setup
```

For run-time errors after installation, see [Troubleshooting](Troubleshooting).

## After setup

Environment and package installation are only the first half. Before running the software you still need to:

1. **Activate the environment**: `conda activate ofs_dps` (or your venv).
2. **Configure the software** — copy `conf/ofs_dps.conf.example` to `conf/ofs_dps.conf` and set the working-directory path. See the [Configuration File Reference](Configuration-File-Reference) for every setting, including logging options.
3. **(Optional) Set a USGS API key** to raise the USGS rate limit — see [Configuring a USGS API key](#configuring-a-usgs-api-key) above.

To verify the installation, run the test suite from the repository root:

```bash
conda activate ofs_dps
pytest
```

Then continue with [Downloading OFS Model Data](Downloading-OFS-Model-Data) and [Running the 1D Skill Assessment](Running-the-1D-Skill-Assessment).
