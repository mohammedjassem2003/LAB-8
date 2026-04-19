# ARTI308 – Lab 8: K-Nearest Neighbors (KNN)

## Overview

This lab covers the **K-Nearest Neighbors** algorithm for binary classification applied to two datasets.

---

## Part 1: Classified Data (Lab Notebook)

**Dataset:** Classified_Data | **Rows:** 1,000 | **Features:** 10 anonymised  
**Target:** `TARGET CLASS` (0 or 1) — perfectly balanced (500 each)

### Pipeline
1. Loaded data with `index_col=0`
2. Standardized features with `StandardScaler` (essential for KNN)
3. Train/Test split (70/30)
4. Trained KNN with K=1 as baseline
5. Elbow method to find optimal K (tested K = 1–39)
6. Retrained with K=23

### Results

| Model | K | Accuracy | F1-Score |
|-------|---|----------|----------|
| Baseline | 1 | ~94.0% | 0.94 |
| **Optimised** | **23** | **~94.3%** | **0.95** |

---

## Part 2: KNN Project (Assignment)

**Dataset:** KNN_Project_Data | **Rows:** 1,000 | **Features:** 10 (XVPM, GWYH, TRAT…)  
**Target:** `TARGET CLASS` (0 or 1) — perfectly balanced

### Pipeline
Same as Part 1 — Load → Scale → Split → K=1 baseline → Elbow → Retrain

### Results

| Model | K | Accuracy | F1-Score |
|-------|---|----------|----------|
| Baseline | 1 | 72.3% | 0.72 |
| **Optimised** | **21** | **84.3%** | **0.84** |

**+12% accuracy improvement** from tuning K alone!

---

## Key Concepts Covered

| Concept | Detail |
|---|---|
| **Why scale?** | KNN uses distance — unscaled features dominate unfairly |
| **K=1 problem** | Noisy, overfits to outliers |
| **Elbow Method** | Plot error rate vs K, pick the "elbow" point |
| **Higher K trade-off** | Less variance, more bias, smoother boundary |

---

## Repository Contents

| File | Description |
|---|---|
| `README.md` | This summary |
| `Classified_Data` | Lab dataset |
| `KNN_Project_Data` | Assignment dataset |
| `ARTI308_Lab8_KNN_Solved.ipynb` | Complete solved notebook (both parts) |
