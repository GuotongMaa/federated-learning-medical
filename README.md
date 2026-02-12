# Federated Learning for Medical Data

## Objective
Train a shared model across distributed clients without centralizing patient data.

## Method
- Client-local training + server aggregation (FedAvg).
- Comparison between local-only and federated performance.
- Round-level metric tracking.

## Repository Structure
- `notebooks/` federated learning experiments.
- `src/` reusable code modules.
- `results/` round-level metrics and plots.
- `assets/` README figures.
- `models/` saved states (optional).
- `data/` local dataset directory (not versioned).

## Data Access
Use local partitioned datasets in `data/`.

## Run
1. Place partitioned data under `data/`.
2. Run `notebooks/federated_learning_medical.ipynb`.
3. Export round-wise outputs to `results/`.

## Result Artifacts
- Round-wise validation curves
- Client-wise metrics table
- Local vs federated comparison
