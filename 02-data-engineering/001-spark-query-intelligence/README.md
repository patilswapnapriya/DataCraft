# Lab 001 — Spark Query Intelligence

**Research question:** How does Spark plan joins, and how can runtime statistics change execution?

## Run in Databricks
Import `experiment_notebook.ipynb` into a personal learning workspace. Run cells sequentially. Uses synthetic data only; no external services or credentials. Start with serverless compute where available. AQE configuration changes are optional and may be unsupported on Free Edition.

## Deliverables
- Compare baseline, broadcast and merge hints; verify identical business results.
- Inspect logical and physical plans and query profiles.
- Record actual metrics in `benchmark_results.csv`.
- Explain Catalyst vs AQE without claiming that hints isolate AQE.

Status: starter notebook, not yet executed or benchmarked.
