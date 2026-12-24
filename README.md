# Equilibrium-based gain calibration and recovery-time design of a reconfigurable Rössler oscillator

Research archive accompanying the IJDC manuscript draft. All numerical results are computational; no bench measurements. No global chaos, global attractor, or globally optimal design is certified.

## Complete numerical campaign

[Download the original computational research archive (ZIP)](https://github.com/rivarius/rossler-numerical-campaign/raw/refs/heads/main/Rossler_IJDC_Computational_Research.zip) — 93 files (16.3 MB compressed), including all original raw CSVs, processed results, source programs, SPICE netlists, figures, tests, logs and audit documentation. The archive is unchanged from the research package supplied by the authors.

SHA-256: `03a5800a9d28dc6db8d324c6af0783bc6c29f38daa9e25bc5da34c0e9d1857f2`

Extract the archive into a separate directory and execute the following commands from its extracted root. No simulations were rerun to prepare this repository.

## Reproduction
Python 3.12.16; g++ with OpenMP; ngspice 44.2. Install Python requirements in a virtual environment and install ngspice through the OS package manager. Set NGSPICE to an absolute executable path if needed. From the archive root:
    python -m pip install -r requirements.txt
    bash run_all.sh
The campaign may take several minutes or longer depending on CPU speed. Output is in data/raw, data/processed, figures and logs. Chaotic trajectories are not bitwise portable across processors, solvers or compilers; compare statistical diagnostics and divergence residuals, not identical trajectories. Figures are PDF plots included by LaTeX. To replot supplied data only:
    python plotting/figures.py
All times are dimensionless except SPICE, whose physical time is in seconds. Data under raw include solver summaries, peaks and circuit traces resampled from ngspice output at 10 microsecond intervals (not unprocessed internal SPICE solver steps).
- symbolic/verify.py differentiates and checks polynomials, conjugacy and Hopf coefficient using interval arithmetic.
- src/sweep.cpp integrates state and three tangent vectors; QR every unit of time.
- src/adaptive.py supplies independent adaptive integrations and Hopf amplitude checks.
- src/design.py computes weighted exponential norms, gain headroom and local design search, stationary calibration Monte Carlo. Fixed RNG seed in source. Robust search samples plant mismatch, not full component tolerance.
- src/endpoint.cpp checks terminal response with/without compensation for 900 draws and a 90-draw finer-step check.
- spice/run_spice.py constructs and runs nine netlists; supplied .cir files also run individually via ngspice -b. Op-amp and multiplier are behavioral models rather than specific devices. Offsets are gated with feedback. Corrected response assumes command headroom and offset compensation.
- bibliography: DOI-verified metadata, evidence matrix, BibTeX. Run get_metadata.py only if refreshing external data; the offline campaign needs no network. Not all cited articles were read in full.
- audit: traceability table and limitations.
- tests/check_results.py validates supplied numerical aggregates and consistency.
For double-anonymous review, remove CITATION.cff and author-identifying metadata before uploading; the Overleaf ZIP has separate anonymized source. Authors must approve the manuscript and declarations.
