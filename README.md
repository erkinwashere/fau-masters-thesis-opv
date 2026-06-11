# Optimizing and Investigation of PIN Organic Solar Cells on Automated Research Lines

Master's thesis project — data analysis pipeline for the optimization and degradation study of p-i-n structured non-fullerene organic solar cells (OSCs) fabricated on automated, high-throughput research lines.

**Institution:** Helmholtz-Institut Erlangen-Nürnberg (HIERN), Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU)  
**Supervisor:** Prof. Christoph J. Brabec  
**Author:** Erkin Köseoglu  
**Year:** 2026

## Overview

This repository contains the Jupyter notebook used to process, clean, and analyze data from p-i-n architecture organic solar cells produced and characterized on automated research lines at HIERN. The work covers multiple donor–acceptor–additive combinations and process parameters, tracking device performance and degradation behavior over time under continuous illumination.

The automated workflow enables systematic exploration of fabrication variables (spin-coating speed, annealing time, additives, material systems) and links them to device performance and long-term stability.

## Material Systems Studied

- **Donors:** PM6, VA14, VA20
- **Acceptors:** BTP-eC9, L8-BO
- **Additives:** various (analyzed comparatively)
- **Processing variables:** spin-coating rpm, annealing time, solvent system

## Analysis Pipeline

The notebook performs the following:

- Merges and cleans degradation data from two independent chambers (CHAMBER1, CHAMBER2)
- Filters measurements by illumination spectrum
- Excludes outlier pixels per device (PID-level curation)
- Computes statistical aggregates (mean ± std) across pixels and devices
- Tracks normalized performance parameters (Pmax, Jsc, Voc, FF, PCE) vs. degradation time
- Compares degradation behavior across donor–acceptor–additive combinations
- Correlates IV characteristics and absorption spectra with device performance and process parameters

## Tools & Dependencies

- Python 3.x
- pandas, numpy
- matplotlib, seaborn
- Internal data interface: `AMANDAdata` (HIERN database connector)

## Repository Structure
> Note: Raw data files (CHAMBER1.csv, CHAMBER2.csv, df_iv.csv, df_abs.csv, PIDS.txt) are not included in this repository due to institutional data policies. The notebook documents the full analysis workflow.

## Contact

Erkin Köseoglu  
erkin.koeseoglu@gmail.com
