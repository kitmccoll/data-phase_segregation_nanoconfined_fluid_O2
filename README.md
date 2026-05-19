# Phase Segregation and Nanoconfined Fluid O₂ in a Lithium-Rich Oxide Cathode

[![DOI](https://img.shields.io/badge/DOI-10.1038%2Fs41563--024--01873--5-blue)](https://www.nature.com/articles/s41563-024-01873-5)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Data and analysis scripts for the computational results in:

**Phase segregation and nanoconfined fluid O₂ in a lithium-rich oxide cathode**
K. McColl et al. — *Nature Materials* 23, 826–833 (2024)
[https://doi.org/10.1038/s41563-024-01873-5](https://www.nature.com/articles/s41563-024-01873-5)

## Repository structure

- `Kinetics/` — AIMD-based analysis of kinetically accessible structural rearrangements (Figure 2)
- `Thermodynamics/` — Cluster expansion and Monte Carlo analysis of thermodynamically favoured structures (Figure 3)
- `Fluid_O2/` — Analysis of nanoconfined fluid O₂ behaviour (Figure 4)

Each section contains annotated Jupyter notebooks showing how the computational analysis was performed from raw calculation data.

> **Note:** Raw DFT calculation files and AIMD trajectories are not included due to size constraints. Key figure data has been collated into `.json` files in each subdirectory.

## Authors

- Kit McColl · [ORCID](https://orcid.org/0000-0002-7794-8276)
- Samuel W. Coles · [ORCID](https://orcid.org/0000-0001-9722-5676)
- Pezhman Zarabadi-Poor
- Benjamin J. Morgan · [ORCID](https://orcid.org/0009-0000-2755-5004)
- M. Saiful Islam · [ORCID](https://orcid.org/0000-0002-8077-6241)

## Requirements

Python 3.8+, pymatgen, ase, icet, numpy, matplotlib, jupyter



