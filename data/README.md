# Data

The raw data are not included in this repository. Both datasets are open (CC BY 4.0).

## AI4I 2020 (Part A)

- Source: UCI Machine Learning Repository, https://doi.org/10.24432/C5HS5C
- Download `ai4i2020.csv` (10,000 rows, 14 columns) and place it next to the Day 1 notebook, or upload it when the notebook asks.

## SCANIA Component X, version 3 (Part B)

- Source: Swedish National Data Service, https://doi.org/10.5878/bnh5-ka77
- Version 3 must be used (version 2 has a different DOI and different files).
- The archive is about 1.5 GB. `P2_SCANIA_preparation.ipynb` downloads or reads it and writes `scania_reduced.parquet` (one row per truck), which `P2_Day5_scania.ipynb` reads.
- Only the validation and test trucks, which carry the providers' time-to-failure class, are analysed (10,091 trucks).
