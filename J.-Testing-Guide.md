# Testing Guide

How to run the test suite, and how to write a test that fits this repository's conventions. If you are testing someone else's pull request rather than your own change, start with [Reviewing and Testing Pull Requests](F.-Reviewing-and-Testing-Pull-Requests); this page is about the suite itself.

## Table of contents

- [Layout](#layout)
- [Running the suite](#running-the-suite)
- [Markers](#markers)
- [Naming and discovery](#naming-and-discovery)
- [Fixtures and mocks](#fixtures-and-mocks)
- [Coverage](#coverage)
- [Writing a new test](#writing-a-new-test)
- [Cross-platform requirements](#cross-platform-requirements)
- [Common pitfalls](#common-pitfalls)

## Layout

```text
tests/
├── README.md                 # The in-repo version of this page; keep them consistent
├── conftest.py               # Shared pytest fixtures
├── fixtures/                 # Deterministic sample data for offline tests
│   ├── README.md             # What each fixture is and how it was cut
│   └── pipeline/             # Trimmed real .ctl / .obs / .prd / .int / skill CSV
├── helpers/                  # Shared mocks and builders (USGS / CO-OPS / NDBC)
├── manual/                   # Opt-in live audits
└── *_test.py                 # Test modules
```

## Running the suite

From the repository root with the environment activated.

**Reinstall the package from *this* checkout first.** If your environment's editable install still points at a different clone or worktree, the first failure can look alarming — an `ImportError` for a symbol that plainly exists, or coverage stuck at 0% — when the branch itself is fine:

```bash
conda activate ofs_dps
pip install -e ".[dev]"
```

Then:

```bash
# Full default suite (uses the addopts in pyproject.toml, including HTML coverage)
pytest

# Exactly what CI runs: unit + integration, no live network, no manual audits
pytest -m "not network and not manual" -n auto -o addopts="" \
  --cov=src/ofs_skill --cov-report=term-missing

# Integration only (fixture-based pipeline boundaries)
pytest -m integration -o addopts=""

# One file, quickly
pytest tests/hf_radar_test.py -q -o addopts=""

# The fast gate that pre-push runs
make ci-local

# Live API tests — local only, and only with a USGS token
API_USGS_PAT=... pytest -m network -o addopts=""
```

`-o addopts=""` suppresses the default coverage options configured in `pyproject.toml`. Use it whenever you want a quick targeted run; leave it off when you care about the coverage numbers.

`make ci-local` is also wired in as a **pre-push** hook: pinned `ruff`, `detect-secrets` across all tracked files, and a package-import smoke test. It is deliberately not the full matrix — it is the check that catches the failures worth catching before a push.

## Markers

Declared in `pyproject.toml`:

| Marker | Meaning | Runs in PR CI? |
|---|---|---|
| *(none)* | Offline unit test | Yes |
| `integration` | Fixture-based test across a pipeline stage boundary; still no live network | Yes |
| `network` | Needs live APIs | No — scheduled/manual workflow only |
| `manual` | Opt-in live audit, run deliberately with `-m manual` | No |

PR CI always runs `-m "not network and not manual"`. **A test that reaches the network without a marker will pass on your machine and fail or hang in CI**, so mark it.

## Naming and discovery

* Test files must be named `*_test.py` or `test_*.py`. The pre-commit `name-tests-test` hook enforces this and will reject a file named otherwise. `tests/helpers/` is excluded, since those are not test modules.
* Test functions must start with `test_`.
* `testpaths = ["tests"]`, so tests live under `tests/`, not beside the source.

The dominant convention in this repository is `<subject>_test.py` — `hf_radar_test.py`, `ctl_creation_dedup_test.py`, `chs_retrieval_test.py`. Follow it for new files.

## Fixtures and mocks

**PR CI must never require live NODD, USGS, CO-OPS, or NDBC access.** Everything a PR test needs is on disk.

* `tests/fixtures/pipeline/` holds a coherent set of real 1D artifacts, trimmed from a production CBOFS water level run at station 8637689, covering a short overlapping window: inventory CSV, both ctl files, an `.obs`, a `.prd`, a `*_pair.int`, and the resulting skill CSV. They are consistent with one another — the model ctl node `45` is embedded in the `.prd` and pair filenames, so if you edit one, edit them all. Read `tests/fixtures/README.md` before touching anything there.
* `tests/helpers/api_mocks.py` provides the HTTP/`searvey` stubs (`mock_usgs_searvey`, `mock_coops_http`, `mock_ndbc_http`), builders for observation dataframes, a reader for the space-delimited julian `.obs`/`.prd` disk format (`load_julian_disk_series`), and `write_minimal_ofs_config(tmp_path)` for tests that need a config file. Reuse these rather than writing new stubs.
* `tests/conftest.py` holds shared fixtures, such as a synthetic multi-file FVCOM stations dataset. Note the pattern used there: helper imports happen *inside* the fixture body, so collecting unrelated tests does not pull heavyweight dependencies at conftest load time. Keep that pattern.

One format trap worth internalizing: the on-disk `.obs` and `.prd` files are **space-delimited julian-day columns**, not `DateTime,OBS` CSV. That CSV shape exists only in in-memory dataframes. Tests that hand-roll a CSV and expect the reader to accept it are testing something that never happens.

## Coverage

Coverage is a repo-only gate — no external service. The floor lives in `pyproject.toml` under `[tool.coverage.report] fail_under`, and CI fails below it.

Two rules:

* **Ratchet the floor up, never down.** CI explicitly compares your branch's floor against the base branch and fails a PR that lowers it. If you believe a reduction is justified, that is a maintainer conversation, not a quiet edit.
* Print the summary after a CI-equivalent local run:

```bash
python scripts/coverage_summary.py coverage.xml --fail-under-from-pyproject
```

## Writing a new test

1. Prefer an offline unit or integration test with mocks and fixtures over a live API call. If a live check is genuinely the only way, mark it `network` or `manual`.
2. Mark a test that crosses a pipeline stage boundary with `integration`.
3. Reuse `tests/helpers/api_mocks.py` for HTTP stubs and `tests/fixtures/pipeline/` for artifacts. Add a new fixture only when nothing existing fits, and document it in `tests/fixtures/README.md`.
4. Use `tmp_path` for anything written to disk. Never write into the repository, a hard-coded directory, or `/tmp`.
5. Name the file `*_test.py`, run it locally, then run `make ci-local` before pushing.

For a regression test on a bug fix, assert the *behavior* that was wrong rather than the internal call that produced it — several tests in this suite assert on exact file contents, and those are the ones that break when an unrelated header changes.

## Cross-platform requirements

CI runs Ubuntu, Windows, and macOS across Python 3.11 and 3.12. Windows is the one that catches real bugs here, because it exercises path separators and line endings that Linux never will.

* Build paths with `pathlib` or `os.path.join`, never by concatenating with `/`.
* Use the `tmp_path` fixture rather than any POSIX-specific temporary directory.
* Do not assume a case-sensitive filesystem.
* Be careful asserting on exact file bytes when the file has line endings.

## Common pitfalls

| Symptom | Cause |
|---|---|
| `ImportError` for a symbol that exists, or 0% coverage | The environment's editable install points at a different checkout. `pip install -e ".[dev]"` from this one. |
| Test passes locally, hangs or fails in CI | It reaches the network and is not marked `network`. |
| Pre-commit rejects your new test file | It is not named `*_test.py` or `test_*.py`. |
| Coverage gate fails on an unrelated PR | The added code is untested enough to pull the total below `fail_under`. Add tests; do not lower the floor. |
| An exact-bytes assertion fails after someone else's merge | A shared file header changed. Use the helpers in `utils/file_headers.py` as the source of truth rather than a literal. |
| Ruff reports rules CI does not | Your local ruff is newer than the pin. `make ci-local` checks this and tells you the pinned version. |

See also: [Continuous Integration](K.-Continuous-Integration) for what each CI job does, and [Code Development Tips](A.-Code-Development-Tips) for the pre-commit hooks.
