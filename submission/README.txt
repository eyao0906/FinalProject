STAT 906 final submission

Open report/STAT906_Final_Report.pdf for the rendered report. The editable
Quarto source and local bibliography are in report/.

Saved core evidence is in results/core_20261118/; the separate five-fit
training sensitivity is in results/training_sensitivity/. Policy training,
value fitting, value-model validation, and pricing use distinct saved streams.
The report's main intervals are conditional on the single core fit per
scenario. No pricing experiments were rerun to prepare this submission.

To prepare a Python environment from this directory:
  py -3.14 -m venv .venv
  .\.venv\Scripts\Activate.ps1
  python -m pip install -e ".[dev]"

The report can be read without installing dependencies. For plots based on
the saved core CSVs, run:
  python presentation/build_assets.py

The full core and five-fit simulations can be run with scripts/run_core.py
and scripts/run_training_sensitivity.py, respectively, but are computationally
expensive and are not needed to inspect or verify the report. Use new output
directories if rerunning; do not overwrite the preserved saved results.
scripts/make_tables_figures.py recomputes summary.csv from per_replication.csv,
so run it only on a copy or a new result directory when regeneration is
intended. The report figures are reused saved assets; the report PDF itself
was rendered from the included Quarto source.
