# Stochasticity in Biological Neural Networks

This repository contains a computational study on the effects of intrinsic noise in sequestration-based Biological Neural Networks (BNNs). Using the Gillespie Stochastic Simulation Algorithm (SSA), we analyze how molecular fluctuations impact the decision boundaries of chemical classifiers.

## Overview

The project investigates a competitive annihilation model ($Z_1 + Z_2 \to C$) that performs analog subtraction. We compare deterministic ODE models with stochastic simulations to quantify the "uncertainty zone" where biological computation is most susceptible to noise.

## Key Features
- **Deterministic Modeling:** ODE implementation of the sequestration network.
- **Stochastic Simulation:** Custom Gillespie SSA implementation to capture discrete molecular events.
- **Noise Analysis:** Quantification of signal-to-noise ratios using the Fano Factor ($F = \sigma^2/\mu$).
- **Visualization:** Interactive Bokeh plots of decision boundaries, variance heatmaps, and cross-sectional noise profiles.

## Files
- `BNN.ipynb`: The main Jupyter Notebook containing the model definitions, simulation code, and analysis.

## Dependencies
- Python 3.x
- `numpy`, `scipy`
- `bokeh`
- `biocircuits`
- `numba` (for accelerated simulation)

## Usage
Open `BNN.ipynb` in Jupyter Notebook or Google Colab to run the simulations and generate the results.
