# Federated Learning for Medical Data

Simulation of federated learning across clients without centralizing sensitive data.

## Problem
Train a shared model without pooling patient data across institutions.

## Approach
Client-side training with server aggregation (FedAvg) and comparisons to local training.

## Highlights
- Client-server FL training loop
- Local vs federated performance comparison
- Privacy-preserving setup and metrics

## Data
Partitioned dataset archives (zip). Place under `data/` and unzip.

## Project Structure
- notebooks/ - Main workflow notebooks
- data/ - Datasets (as noted above)
- models/ - Model checkpoints (optional)
- results/ - Metrics, plots, and outputs
- assets/ - Figures for README

## How to Run
- Unzip datasets into `data/`
- Run `notebooks/federated_learning_medical.ipynb`

## Status
Notebook is ready for rerun; update paths if needed.

## Git LFS
This repo contains large files. Track `*.pth`, `*.pt`, `*.zip` with Git LFS.

## Results Showcase
- Recommended outputs in `results/`: round-wise validation curves, client-wise metric table, and local-vs-federated comparison chart.
- Add final figures to `assets/` and link them in this section after reruns.
