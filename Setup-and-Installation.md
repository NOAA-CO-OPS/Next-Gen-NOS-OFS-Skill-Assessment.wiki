
This page describes the quickest way to set up the Skill Assessment software for development: a single `make setup` command that creates the conda environment, installs the package, and installs the git pre-commit hooks. It is an alternative to the manual installation routes described in the [README](https://github.com/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment#readme) (pip + virtualenv, or manual conda commands), and is the recommended route for contributors.

## Table of contents

- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Target reference](#target-reference)
- [What each target does](#what-each-target-does)
- [Keeping your environment up to date](#keeping-your-environment-up-to-date)
- [Customizing the environment name](#customizing-the-environment-name)
- [Windows notes](#windows-notes)
- [Troubleshooting](#troubleshooting)
- [After setup](#after-setup)

## Quick start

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

## Prerequisites

- **A conda distribution** — any of Miniforge, Miniconda, Anaconda, or Mambaforge works. The Makefile locates the solver via the `CONDA_EXE` environment variable, which every distribution sets when you run `conda init` for your shell. If you have never run `conda init`, do that once and reopen your terminal.
- **GNU Make** — preinstalled on virtually all Linux distributions and on macOS (via the Xcode Command Line Tools). See [Windows notes](#windows-notes) for Windows.
- **mamba (optional but recommended)** — if mamba is on your `PATH` or installed in your conda base environment, the Makefile detects it automatically and uses it for environment solves, which is significantly faster than classic conda. Miniforge and Mambaforge ship with mamba out of the box. No configuration is needed; run `make info` to see which solver was detected.

## Target reference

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

## What each target does

### `make env`

Creates or updates the conda environment from `environment.yml`:

- If the environment does **not** exist yet: `<solver> env create -f environment.yml -n ofs_dps --yes`
- If it **does** exist: `<solver> env update -f environment.yml -n ofs_dps --prune`

The `--prune` flag removes packages that are no longer listed in `environment.yml`, so the environment converges to exactly what the file specifies. `<solver>` is mamba when available, conda otherwise.

> **Note:** the Makefile names the environment `ofs_dps` (matching the `name:` field in `environment.yml`). The README's manual conda instructions use `ofs_dps_env` as an example name — these are the same environment specification, just different names. Pick one route and stick with it to avoid maintaining two copies of the environment.

### `make install`

Runs `pip install -e ".[dev]"` **inside** the `ofs_dps` environment (via `conda run`), so you do not need to activate the environment first. The `-e` (editable) flag means changes you make to the source code take effect immediately without reinstalling. The `[dev]` extra installs the developer toolchain: pytest, pytest-cov, black, flake8, mypy, type stubs, and ipython.

### `make pre-commit`

Runs `pre-commit install` inside the environment, wiring the hooks from `.pre-commit-config.yaml` into your local `.git/hooks`. After this, formatting and lint checks run automatically on `git commit`.

### `make info`

Prints the detected solver, the environment name, and the relevant conda/mamba paths (`CONDA_EXE`, `CONDA_PREFIX`, `MAMBA_ROOT_PREFIX`). Useful for diagnosing setup problems before filing an issue — include its output in bug reports about installation.

### `make clean`

Deletes the `ofs_dps` conda environment entirely (`env remove`). Use this for a fresh start; follow with `make setup` to rebuild.

## Keeping your environment up to date

After pulling changes that modify `environment.yml` or `pyproject.toml`, simply re-run:

```bash
make setup
```

The environment is updated in place (with stale packages pruned), the editable install is refreshed, and the hooks are re-installed. Re-running is always safe.

## Customizing the environment name

The environment name is a Makefile variable and can be overridden on the command line:

```bash
make setup ENV_NAME=my_ofs_env
conda activate my_ofs_env
```

All targets (`env`, `install`, `pre-commit`, `clean`) respect the override — just remember to pass the same `ENV_NAME` every time, including to `make clean`.

## Windows notes

The Makefile is fully cross-platform, with Windows-specific solver detection built in. To use it on Windows you need:

1. **Git for Windows** — provides `sh.exe`, which the Makefile recipes use. If you cloned this repository you almost certainly have it already.
2. **GNU Make** — not included with Git for Windows. The easiest way to get it is through conda itself:

   ```
   conda install -n base make
   ```

   (Alternatives: `winget install GnuWin32.Make`, or `choco install make`.)

3. Run `make` from the **Anaconda/Miniforge Prompt** (or any shell where `conda init` has been run), so that `CONDA_EXE` is set.

Mamba detection works on Windows too — the Makefile checks the conda distribution's `Scripts` and `Library/bin` directories for `mamba.exe`.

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

## After setup

The Makefile handles environment and package installation only. Before running the software you still need to:

1. **Activate the environment**: `conda activate ofs_dps`
2. **Configure the software** — copy `conf/ofs_dps.conf.example` to `conf/ofs_dps.conf` and set the working-directory path, as described in the README's configuration section.
3. **(Optional) Set a USGS API key** to raise the USGS rate limit — see the README's "Configure USGS API key" section.

To verify the installation, run the test suite from the repository root:

```bash
conda activate ofs_dps
pytest
```
