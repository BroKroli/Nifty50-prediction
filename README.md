# NIFTY 50 Index Prediction using EMD and Hybrid ML

This repository contains the implementation of a research-based predictive framework for the NIFTY 50 index. The project utilizes Empirical Mode Decomposition (EMD) to decompose non-stationary financial time series into stable oscillatory components, which are then modeled using a hybrid of M5P Decision Trees and Support Vector Regression (SVR).

## Project Overview
Financial time series are notoriously difficult to predict due to noise and non-stationary volatility. This research proposes a multi-scale decomposition approach to isolate latent market trends from high-frequency noise, significantly improving directional predictive accuracy.

## Key Results
Our framework achieved a 98.37% Directional Accuracy (DAC) using a 5-component optimal model. The ablation study demonstrated that the optimal predictive signal is achieved by filtering out the initial, high-frequency noise components (IMF1-IMF3) and focusing on the structural components.

| Scenario | RMSE | MAE | DAC (%) |
| :--- | :--- | :--- | :--- |
| 3-Component | 0.0512 | 0.0381 | 96.22 |
| 4-Component | 0.0245 | 0.0194 | 99.18 |
| 5-Component (Optimal) | 0.0289 | 0.0210 | 98.37 |

## Repository Structure
* nifty50-pred.ipynb: A high-performance hybrid model implementation for NIFTY 50 index prediction, utilizing Empirical Mode Decomposition (EMD) to isolate latent market trends and minimize predictive noise. 
* .csv data: Preprocessed datasets (metadata).
* Requirements: Python library dependencies.

## Installation
Ensure you have Python 3.x installed. Install the required dependencies:

```bash
pip install -r Requirements
```
## Methodology

The model operates by:

Preprocessing: Cleaning raw data and handling missing values to ensure temporal continuity.

Decomposition: Applying EMD to extract Intrinsic Mode Functions (IMFs) and a residual trend component.

Hybrid Modeling: Mapping mid-frequency IMFs to M5P classifiers and low-frequency components/residuals to SVR with a polynomial kernel.

Reconstruction: Integrating predicted components to generate the final index forecast.

