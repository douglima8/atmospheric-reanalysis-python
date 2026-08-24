# Atmospheric Reanalyses in Python

A reproducible Python workflow for **downloading, processing, visualizing, intercomparing, and evaluating atmospheric reanalysis data**, with a focus on **MERRA-2 (NASA/GMAO)** and **CAMS EAC4 (ECMWF/Copernicus)**.

This repository provides a practical framework for working with atmospheric composition and meteorological reanalysis datasets, covering the complete workflow from data acquisition and preprocessing to visualization, statistical comparison, and evaluation against observational datasets.

The examples focus particularly on **aerosol variability and transport over South America**, including applications related to biomass-burning events and regional atmospheric composition.

---

## Repository Structure

### `01_Download_Reanalysis.ipynb`

This notebook contains the workflow for downloading and preprocessing atmospheric reanalysis data from MERRA-2 and CAMS EAC4. The workflow is designed to reduce unnecessary data transfer and storage by downloading only the variables and spatial domains required for the analysis.

---

### `02_Visualization_Reanalysis.ipynb`

This notebook provides the analysis and visualization workflow for the downloaded MERRA-2 and CAMS EAC4 datasets.

Since both reanalyses differ in spatial resolution, temporal resolution, variable definitions, and model formulation, the notebook performs the required harmonization before direct comparison.

Statistical metrics include:

- **Bias**
- **Root Mean Square Error (RMSE)**
- **Pearson correlation coefficient**

---

## Evaluation with Observations

A direct comparison between MERRA-2 and CAMS should not be interpreted as independent validation, since atmospheric reanalysis systems may assimilate similar observational datasets.

For this reason, the workflow also considers comparisons with observational products.

### AERONET

Ground-based sun-photometer observations can be used to evaluate aerosol optical depth at specific locations.

### MODIS

MODIS satellite observations can also be used to provide broader spatial context for aerosol optical depth.
