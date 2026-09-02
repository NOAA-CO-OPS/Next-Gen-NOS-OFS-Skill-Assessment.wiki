# Code Development Tips

Conventions and local tooling for writing code in this repository. For where the code lives and how a run flows through it, see [Architecture and Data Flow](I.-Architecture-and-Data-Flow); for tests, [Testing Guide](J.-Testing-Guide); for what runs on your pull request, [Continuous Integration](K.-Continuous-Integration).

## Table of contents

- [Pre-commit hooks](#pre-commit-hooks)
- [What each hook does](#what-each-hook-does)
- [The ruff auto-fix workflow](#the-ruff-auto-fix-workflow)
- [Code style](#code-style)
- [Docstrings](#docstrings)
- [Logging and configuration](#logging-and-configuration)
- [Before you push](#before-you-push)

## Pre-commit hooks

Install pre-commit into your working environment using either:

```
pip install pre-commit
```

> this method is recommended

or

```
conda install -c conda-forge pre-commit
```

Then install the hooks into your clone:

```
pre-commit install
```

`make pre-commit` (or `make setup`) does this for you. Note that `default_install_hook_types` is `[pre-commit, pre-push]`, so this installs **both** a commit-time hook set and a push-time gate.

Run pre-commit on all files in the branch by using:

```
pre-commit run --from-ref origin/main --to-ref HEAD
```

> recommended

or all files in the repository by using:

```
pre-commit run --all-files
```

or a subset of files using wildcards:

```
pre-commit run --files "bin/**/*.py"
```

or a single specific file:

```
pre-commit run --files "bin/visualization/create_1dplot.py"
```

## What each hook does

Configured in `.pre-commit-config.yaml`, pinned to Python 3.11:

| Hook | What it enforces |
|---|---|
| `trailing-whitespace`, `end-of-file-fixer` | Whitespace hygiene; both rewrite files in place. |
| `check-yaml` | YAML files parse. |
| `debug-statements` | No stray `breakpoint()` or debugger imports. |
| `double-quote-string-fixer` | **Single quotes**, matching the codebase. |
| `name-tests-test` | Test files are named `*_test.py` or `test_*.py` (`tests/helpers/` excluded). |
| `requirements-txt-fixer` | Requirements files stay sorted. |
| `setup-cfg-fmt` | Formats `setup.cfg` if present. |
| `pyupgrade --py311-plus` | Modernizes syntax to the minimum supported Python. |
| `ruff --fix` | Lint, with auto-fixes applied. Pinned to **0.7.0**, same as CI. |
| `detect-secrets` | Scans against `.secrets.baseline`. |
| `mypy` | Type checks, with `types-requests` and `types-python-dateutil`. |
| `ci-local` (**pre-push**) | Runs `scripts/ci-local.sh`: pinned ruff, detect-secrets over all tracked files, and a package-import smoke test. |

The mypy hook passes on a clean checkout. If it fails, that is a real finding on your change, not a broken hook.

The pre-push `ci-local` hook runs in your ambient shell environment and preflights that the dev environment is active — if `ofs_skill` is not importable it tells you how to fix it rather than emitting a wall of `ModuleNotFoundError`.

## The ruff auto-fix workflow

The ruff hook runs with `--fix`, which means it **rewrites your files and then fails the commit**. This is expected, not an error. The sequence is:

```bash
git commit -m "..."        # ruff rewrites files, commit aborts
git add -u                 # stage the rewrites
git commit -m "..."        # now it passes
```

Re-stage and commit again. Do not `--amend` a commit that a hook rewrote unless you have re-staged the rewrites first — you will otherwise commit the unfixed version.

Keep your local ruff at the pinned **0.7.0**. A newer ruff reports rules CI does not have, so you will chase findings that are not gating; an older one misses rules that are. `make ci-local` checks the version and tells you if it drifted.

## Code style

* **Single quotes** for strings. `ruff format` is configured with `quote-style = "single"` and the `double-quote-string-fixer` hook enforces it, so double quotes will be rewritten under you.
* **Line length 100** (ruff). Black is configured at 88 but ruff's 100 is what CI enforces.
* **Target Python 3.11.** `pyupgrade --py311-plus` rewrites older idioms; `from __future__ import annotations` is used widely.
* **Import sorting** is enforced by ruff's `I` rules. Two files carry deliberate per-file ignores for a circular-import constraint and for matplotlib backend selection that must precede `pyplot` — see `[tool.ruff.lint.per-file-ignores]` in `pyproject.toml` before "fixing" an import order that looks wrong.
* **Pylint** is not run by pre-commit or CI, but the pull request template asks for a score above 8 on the files you changed. Compare against `main` for the same file rather than reading the number in isolation — some long-standing files carry pre-existing structural warnings a focused change should not be expected to fix. See [Reviewing and Testing Pull Requests](F.-Reviewing-and-Testing-Pull-Requests#linting-and-pylint).
* **Author initials** in a module header (`@author: XYZ`) are an existing convention; leave them alone.

## Docstrings

Google style, and the API documentation is generated from them with warnings enabled — `mkdocs build --strict` is a required CI check, so a malformed docstring fails the build rather than rendering wrong. Practically:

* Use `Args:`, `Returns:`, `Raises:` sections with the standard indentation.
* If you rename or remove a public function, check whether a page under `docs/` references it.
* Preview with `mkdocs serve` after installing `pip install -e ".[docs]"`.

## Logging and configuration

Two conventions that are easy to violate without noticing:

* **Pass the logger down.** Entry points load `conf/logging.conf` and get the `root` logger; functions take a `logger` argument rather than constructing their own. A function that creates its own logger will not honor the run's configuration.
* **Read config through `Utils`.** `obs_retrieval/utils.py` is the single reader for `conf/ofs_dps.conf`. Thread the optional config path through so the `-c` flag keeps working, and resolve directory settings through the path helpers — they may be relative or absolute.

Do not commit your local `conf/ofs_dps.conf` or `conf/logging.conf` preferences. `conf/ofs_dps.conf.example` is the tracked template; the working copy is yours.

## Before you push

```bash
make ci-local                              # the fast gate (also runs on push)
pytest -m "not network and not manual" -o addopts="" tests/your_test.py
pre-commit run --from-ref origin/main --to-ref HEAD
```

Then open the pull request using the [pull request template](B.-Contributing-Code%3A-Pull-Request-Template), which asks you to answer the developer questions and quote a pylint score.
