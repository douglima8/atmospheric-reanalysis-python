# Atmospheric Reanalyses in Python

A practical Python workflow for **downloading, processing, visualizing, intercomparing, and evaluating atmospheric reanalysis data**, with a focus on:

- **MERRA-2** — NASA Global Modeling and Assimilation Office (GMAO)
- **CAMS EAC4** — Copernicus Atmosphere Monitoring Service / ECMWF

The notebooks provide a workflow from data acquisition to atmospheric composition analysis, with examples focused on **aerosols, meteorological conditions, and biomass-burning transport over South America**.

<p align="center">
  <a href="https://colab.research.google.com/github/douglima8/atmospheric-reanalysis-python/blob/main/01_Download_Reanalysis.ipynb">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open Download Notebook in Colab">
  </a>
  &nbsp;
  <a href="https://colab.research.google.com/github/douglima8/atmospheric-reanalysis-python/blob/main/02_Visualization_Reanalysis.ipynb">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open Visualization Notebook in Colab">
  </a>
</p>

---

## Overview

Atmospheric reanalysis datasets combine numerical models with observations to provide spatially and temporally consistent representations of the atmosphere.

This repository demonstrates how to work with two widely used atmospheric composition reanalyses: **MERRA-2** and **CAMS EAC4**.

### MERRA-2

The **Modern-Era Retrospective analysis for Research and Applications, Version 2 (MERRA-2)** is produced by NASA's Global Modeling and Assimilation Office (GMAO). MERRA-2 aerosol optical depth is directly constrained by assimilated aerosol observations, whereas aerosol surface mass concentrations and related quantities are model-derived products.

### CAMS EAC4

The **CAMS Global Reanalysis (EAC4)** is produced by ECMWF through the Copernicus Atmosphere Monitoring Service.

The workflow retrieves atmospheric composition and meteorological variables using the Copernicus Atmosphere Data Store API.

Because MERRA-2 and CAMS EAC4 differ in spatial resolution, temporal resolution, model formulation, and variable definitions, appropriate harmonization is required before direct comparison.

---

## Repository structure

```text
atmospheric-reanalysis-python/
│
├── 01_Download_Reanalysis.ipynb
├── 02_Visualization_Reanalysis.ipynb
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

### `01_Download_Reanalysis.ipynb`

Downloads and preprocesses MERRA-2 and CAMS EAC4 data.

The notebook follows a simple principle:

> **Never download more data than necessary.**

For MERRA-2, spatial and variable subsetting is performed during data acquisition whenever possible, reducing data transfer and storage requirements. For CAMS EAC4, requests are organized through the Copernicus Atmosphere Data Store API.

### `02_Visualization_Reanalysis.ipynb`

Performs the analysis and visualization of the downloaded datasets.

---

## Observational evaluation

### AERONET

Ground-based sun-photometer measurements from the **AErosol RObotic NETwork (AERONET)** can be used to evaluate aerosol optical depth at individual stations.

### MODIS

Satellite aerosol products from the **Moderate Resolution Imaging Spectroradiometer (MODIS)** can provide broader spatial context for the evaluation of aerosol optical depth.

---

## Requirements

The workflow was developed for **Python 3.10+**.

Install the required Python packages with:

```bash
pip install -r requirements.txt
```

Google Colab users can also execute the installation cells provided directly in the notebooks.

---


## Reproducibility

To reproduce an analysis:

1. Use the same Python environment.
2. Record the analysis period.
3. Record the geographical domain.
4. Record the variables and collections used.
5. Preserve the original downloaded datasets.
6. Document any spatial or temporal interpolation applied before comparison.

The `requirements.txt` file provides the Python dependencies required by the workflow.

---

## Connect

<p align="center">
  <a href="https://linktr.ee/douglima8">
    <img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https%3A%2F%2Flinktr.ee%2Fdouglima8" alt="Douglas Lima Linktree QR Code" width="180">
  </a>
</p>

<p align="center">
  Scan the QR code or visit <a href="https://linktr.ee/douglima8">linktr.ee/douglima8</a>
</p>

---

## Author

**Douglas Lima**

Meteorology / Atmospheric Sciences

GitHub: [@douglima8](https://github.com/douglima8)

---

## License

This project is distributed under the **MIT License**.

See the `LICENSE` file for details.


---

