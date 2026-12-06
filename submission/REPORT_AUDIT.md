# Report audit

## Evidence map

| Report item | Authoritative source |
|---|---|
| Contract scenarios and sample counts | `results/core_20261118/config_resolved.yaml`; `docs/methods.md` |
| Main six-scenario price and VRF table | `results/core_20261118/summary.csv`, filtered to `n_paths=20000` |
| Matched monthly CRR prices and refinement | `results/core_20261118/reference_prices.csv`, benchmark `same-grid monthly Bermudan CRR`, 1,200 and 2,400 steps |
| ATM 20% estimates and intervals | `results/core_20261118/summary.csv`, `vanilla_atm_sigma20`, `n_paths=20000`, plain and spline rows |
| Main VRF, CPU efficiency, and ATM interval figures | `presentation/assets/vrf_main.png`, `cpu_efficiency.png`, `atm20_price.png`; original inputs are the core summary and reference CSVs, and figure code is `presentation/build_assets.py` |
| Vanilla path-size sensitivity figure | `results/core_20261118/figures/vrf_vanilla_by_size_volatility.png`, sourced from saved summary data |
| Five-fit sensitivity discussion | `results/training_sensitivity/sensitivity_summary.csv` and `core_stability_comparison.csv`; design and interpretation in `docs/training_sensitivity.md` |
| Test and numerical-check totals | `results/smoke/test_results.json`, `results/smoke/pytest_output.txt`, and `results/core_20261118/validation.json` |
| Estimator definitions and implementation | `src/stat906cv/lsm_policy.py`, `value_fit.py`, `hinge_expectations.py`, `martingale.py`, and `statistics.py`; fuller definitions in `docs/methods.md` |

## Scope and limitations retained

The report treats the estimate as a fixed-policy value, not an optimal
Bermudan price. Its pricing-replication intervals condition on one core
training fit; the separate sensitivity analysis has only five fits. No exact
Asian benchmark is available. The additive fixed-quantile spline is not full
adaptive MARS, the EH policy-improvement procedure, or a dual upper-bound
implementation. CPU efficiency is hardware-dependent. The report uses only
the saved numerical evidence and reused figures; it does not claim that a new
simulation was run.
