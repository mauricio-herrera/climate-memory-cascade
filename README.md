# Climate Memory Cascade — CMIP6 Analysis Pipeline

**Repository for:**  
Herrera-Marín, M., Godoy-Faúndez, A., and Rivera, D. (2025).  
*Memory-driven cascading tipping dynamics in the Earth system: a regime-switching Volterra framework calibrated with CMIP6 ensembles.*  
Nonlinear Processes in Geophysics (NPG), under review.

---

## Overview

This repository contains all data and analysis code required to reproduce the figures, tables, and numerical results reported in the manuscript. The pipeline implements:

- **Detrended Fluctuation Analysis (DFA)** for Hurst-exponent estimation across CMIP6 ensembles
- **Rolling 30-year tail diagnostics** (fixed per-model historical thresholds)
- **Annealed–Quenched (A–Q) decomposition** and memory amplification index M̂
- **Regime-switching Volterra cascade simulation** (Greenland → AMOC → Amazon)
- **Greenland SLE emulator** (ECS-constrained, n = 37 models)
- Publication-quality figures (PDF + PNG) and camera-ready LaTeX tables

---

## Repository Structure

```
climate-memory-cascade/
├── README.md
├── volterra_cascade_pipeline.ipynb   # Main analysis notebook
├── requirements.txt                  # Python dependencies
├── Data/
│   ├── cmip6_annual_amazon_master.csv          # Amazon basin: precip + DSL, 37 CMIP6 models, 1850–2100
│   ├── tail_metrics_amoc_annual_W30y_RAW.csv   # AMOC tail diagnostics, 10 CMIP6 models
│   └── tail_bands_amazon_annual_W30y.csv       # Amazon rolling tail bands (pre-aggregated)
└── pipeline_outputs/
    ├── figs/          # All manuscript figures (PDF + PNG)
    ├── tables/        # LaTeX tables + CSV summaries
    └── greenland/     # Greenland SLE emulator output
```

---

## Data Description

| File | Source | Models | Period | Variables |
|------|--------|--------|--------|-----------|
| `cmip6_annual_amazon_master.csv` | Direct CMIP6 output | n = 37 | 1850–2100 | Annual basin-mean precipitation (mm/d), dry-spell duration (months/yr) |
| `tail_metrics_amoc_annual_W30y_RAW.csv` | Direct CMIP6 output | n = 10 | 1850–2100 | AMOC lower-tail frequency, mean deficit, run length (W = 30 yr) |
| `tail_bands_amazon_annual_W30y.csv` | Pre-aggregated from CMIP6 | n = 37 | 1850–2100 | Rolling tail bands (median, IQR) for Amazon variables |

CMIP6 primary data are publicly available through the **Earth System Grid Federation (ESGF)**: https://esgf-node.llnl.gov  
Scenarios used: historical (1850–2014), SSP1-2.6, SSP2-4.5, SSP5-8.5 (2015–2100).

---

## Requirements

```
python >= 3.9
numpy
pandas
scipy
matplotlib
seaborn
tqdm
```

Install with:
```bash
pip install -r requirements.txt
```

---

## Usage

1. Clone the repository:
```bash
git clone https://github.com/mauricio-herrera/climate-memory-cascade.git
cd climate-memory-cascade
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Open and run the notebook:
```bash
jupyter notebook volterra_cascade_pipeline.ipynb
```

The notebook auto-detects the CSV files in the `Data/` folder and writes all outputs to `pipeline_outputs/`.

---

## Reproducing Manuscript Results

| Manuscript element | Notebook module |
|--------------------|-----------------|
| Table 1 (Memory diagnostics) | Module 2 |
| Figure 1 (DFA scaling) | Module 3 |
| Table 2 (AMOC tail diagnostics) | Module 4 |
| Table 3 (Amazon tail diagnostics) | Module 4 |
| Table 4 (A–Q decomposition) | Module 5 |
| Figure 2 (Rolling tail, 4 panels) | Module 6 |
| Figure 3 (Greenland SLE) | Module 9 |
| Figure 4 (M̂ bar chart) | Module 5b |
| Figure 5 (Cascade simulations) | Module 7–8 |
| Figure 6 (Y-transform) | Module 8 |
| Figure 7 (Regime occupancy) | Module 8 |

---

## Citation

If you use this code or data, please cite:

```
Herrera-Marín, M., Godoy-Faúndez, A., and Rivera, D. (2025).
Memory-driven cascading tipping dynamics in the Earth system:
a regime-switching Volterra framework calibrated with CMIP6 ensembles.
Nonlinear Processes in Geophysics, under review.
DOI: [to be assigned upon publication]
```

---

## License

Code: MIT License.  
Data: Derived from CMIP6 model output distributed under the CMIP6 terms of use (https://pcmdi.llnl.gov/CMIP6/TermsOfUse).

---

## Contact

Mauricio Herrera-Marín  
Faculty of Engineering, Universidad del Desarrollo, Santiago, Chile  
mherrera@udd.cl
