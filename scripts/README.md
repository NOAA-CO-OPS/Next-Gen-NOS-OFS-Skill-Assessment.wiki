# `validate_fortran_ha.py` — Fortran-vs-Python HA validation utility

This is the standalone utility used to validate the Python harmonic-analysis
package (`src/ofs_skill/tidal_analysis/harmonic_analysis.py`, the UTide wrapper
replacing the legacy NOS `harm29d.f` / `harm15.f` / `lsqha.f` programs) against
the harmonic constants written by the legacy NOS **Fortran** HA package.

It is archived here, alongside the
[Harmonic Analysis](Harmonic-Analysis#validation-against-the-legacy-fortran-package)
wiki write-up, rather than in the code repository. Download the raw file:

- **Script:** [`validate_fortran_ha.py`](https://raw.githubusercontent.com/wiki/NOAA-CO-OPS/dev-Next-Gen-NOS-OFS-Skill-Assessment/scripts/validate_fortran_ha.py)

## What it does

Given a Fortran HA log (`W*.log`) and the exact `.obs` series it analysed, it runs
two complementary checks and writes a per-constituent statistics CSV,
interpretation figures, and a markdown report:

- **Validation A — same-window real-data comparison.** Runs the Python HA on the
  identical observed series and compares the resolved constituents to the Fortran
  constants (amplitude difference, wrapped Greenwich-phase difference, and NOS
  vector difference). Because the input, record length, and epoch are identical,
  residuals isolate the analysis method alone.
- **Validation B — closed-loop round-trip.** Injects the Fortran amplitudes and
  phases into a UTide coefficient set, reconstructs a clean signal, and re-solves
  to confirm the two packages share the same amplitude units and Greenwich-phase
  convention.

## Requirements

A Python environment with the `ofs_skill` package importable (so the script can
import `ofs_skill.tidal_analysis`), plus `utide`, `numpy`, `pandas`, and
`matplotlib`. In this project that is the `ofs_dps` conda environment.

## Usage

```bash
python validate_fortran_ha.py \
    --fortran-log W8638901.log \
    --obs-file 8638901W_CB.obs \
    --latitude 37.033 \
    --station-id 8638901 \
    --station-name "Chesapeake Channel (CBBT)" \
    --out-dir ha_validation
```

Run `python validate_fortran_ha.py --help` for all options (`--min-duration`,
`--amp-tol`, `--phase-tol`, `--no-roundtrip`, ...).

## Inputs

- `--fortran-log` — a NOS Fortran HA log whose first result block has the
  `Constituent (H) (K) (K'-K) (K')` table.
- `--obs-file` — whitespace-delimited columns
  `day-of-year year month day hour minute value` (metres; values `<= -99` are
  treated as missing).

## Results

The results of the 8638901 (Chesapeake Channel) validation are summarised in the
[Harmonic Analysis wiki page → Validation Against the Legacy Fortran Package](Harmonic-Analysis#validation-against-the-legacy-fortran-package).
