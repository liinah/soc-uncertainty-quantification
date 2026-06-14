# SOC Prediction Intervals

Python scripts for modelling and comparing prediction intervals in machine-learning-based soil organic carbon (SOC) mapping.

This repository is linked to the related FOSS4G 2026 conference proceedings paper. The scripts used for the baseline SOC prediction model, uncertainty quantification and comparative analysis will be made available here after the related study has been published.

## Overview

The study compares different approaches for expressing spatial prediction uncertainty in SOC modelling, with a focus on prediction intervals and their behaviour across land-cover classes, predicted SOC ranges, validation points, and mapped raster outputs.

The analysed uncertainty quantification methods include:

- Quantile Regression Forests (QRF)
- Conformalized Quantile Regression (CQR)
- Class-conditional Conformalized Quantile Regression
- Class-conditional Split Conformal Prediction
- Random Forest on conformity scores

## Repository status

This repository is currently a placeholder for the code associated with the related study.

The scripts will be added after publication and will include code for:

- fitting the baseline SOC prediction model;
- generating prediction intervals using different uncertainty quantification methods;
- evaluating empirical coverage, interval width, and interval score;
- analysing interval behaviour by land-cover class and SOC range;
- comparing point-level and raster-based uncertainty patterns;


The analysis was carried out in Python. The main packages used include:

```text
numpy
pandas
geopandas
rasterio
matplotlib
scikit-learn
quantile-forest
clover
