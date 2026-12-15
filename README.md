# Metrological Quality Gate for Reliable SEM Carbide Fraction Measurement
**Machine Learning for Microscopy Hackathon 3 — Challenge 3.19 (*Know When to Stop*)**

## Overview
In automated Scanning Electron Microscopy (SEM) quality control of high-chromium cast iron, acquiring high-dwell images for every Region of Interest (ROI) is expensive and time-consuming, whereas relying solely on fast low-dwell acquisitions introduces high measurement uncertainty due to shot noise and specimen contrast variations.

This project implements a **Metrological Quality Gate** inspired by laboratory quality assurance principles (ISO/IEC 17025) to decide when a fast `bse_low` measurement is reliable, when to invest budget in a high-dwell `bse_high` acquisition, and when to abstain from reporting an unreliable result.

## Methodology
1. **Noise-Aware Pre-Filtering & Hybrid Thresholding:** Applies Gaussian smoothing ($\sigma = 1.2$) prior to segmentation and blends specimen-fitted thresholds with local Otsu thresholding ($\alpha = 0.5$) to stabilize carbide area fraction estimation across varying contrast conditions.
2. **Metrological Uncertainty Quantification:** Evaluates measurement stability via threshold perturbation sensitivity ($\pm 5\%$) combined with residual high-frequency image noise to estimate expected error in percentage points (`pp`).
3. **Budget-Matched Selective Upgrade & Post-Acquisition Abstention:** Upgrades only the highest-uncertainty ROIs to `bse_high` within the exact acquisition budget, and abstains only if post-upgrade uncertainty remains above acceptable tolerance.

## Key Results (Public HCCI Specimen-Held-Out Benchmark)

| Policy | Mean Absolute Error (MAE) | Mean IoU | Accepted Coverage | Mean Cost Proxy |
| :--- | :---: | :---: | :---: | :---: |
| `always_low` (Baseline) | 20.05 pp | 0.453 | 100.0% | 419,430 |
| `always_high` (Baseline) | 20.97 pp | 0.452 | 100.0% | 10,905,190 |
| `random_upgrade` (Baseline) | 19.48 pp | 0.483 | 100.0% | 5,662,310 |
| `quality_gate` (Starter) | 22.35 pp | 0.460 | 100.0% | 5,662,310 |
| `quality_gate_abstain` (Starter) | 50.90 pp | 0.145 | 8.3% | 5,662,310 |
| **`metrological_gate` (Ours)** | **15.02 pp** | **0.576** | **100.0%** | **5,662,310** |
| **`metrological_gate_abstain` (Ours)** | **14.22 pp** | **0.569** | **33.3%** | **5,662,310** |

![Benchmark Comparison](metrological_comparison.png)

## How to Run
Open `Copy_of_01_getting_started.ipynb` in Google Colab, set `USE_PUBLIC_DATA = True`, and execute all cells including the final `MetrologicalThresholdModel` benchmark cell.
