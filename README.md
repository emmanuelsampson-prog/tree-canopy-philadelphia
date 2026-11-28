# Mapping Philadelphia's Tree Canopy with U-Net and Aerial Imagery

**Website:** https://emmanuelsampson-prog.github.io/tree-canopy-philadelphia/

Emmanuel Amissah Sampson · MUSA 6950 AI for Urban Sustainability · Stuart Weitzman School of Design, University of Pennsylvania · Fall 2026

## Summary

This project tests whether a U-Net trained on free 2017 NAIP aerial imagery (1 m, four bands) can reproduce the City of Philadelphia's classified tree-canopy map in geographically held-out areas, how it compares with a greenness baseline and with my earlier Sentinel-2 models, and whether it transfers to the later NAIP flights of 2019 and 2022.

| Question | Result |
|---|---|
| RQ1: tree-pixel accuracy on 60 held-out 1 km blocks | Tree IoU 0.754, F1 0.859 |
| RQ2: against an NDVI threshold, a second run and Sentinel-2 at 60 m | NDVI IoU 0.540; second run IoU 0.750; 60 m RMSE 4.7 points against 5.9 (Sentinel-2 CNN) and 6.8 (XGBoost) |
| RQ3: transfer to the October 2019 and spring 2022 flights | IoU 0.569 and 0.522; the apparent canopy decline equals the shift in model bias, so no change can be claimed |

## Repository structure

```
├── index.qmd, introduction.qmd, data.qmd, methods.qmd,
│   results.qmd, transfer.qmd, conclusions.qmd, resources.qmd   Quarto pages
├── _quarto.yml                 site configuration
├── notebooks/
│   ├── 11_unet_naip.ipynb      data collection, labels, split, training, 2017 evaluation, 60 m comparison, citywide map
│   └── 12_naip_years.ipynb     second training run, NAIP catalogue, 2019 and 2022 transfer, canopy by tract and income
├── data/
│   ├── results/                2017 outputs (block split, test scores, training history, 60 m comparison, results summary)
│   └── years/                  2019 and 2022 outputs (transfer scores, seed check, catalogue, tract canopy by year)
├── assets/
│   ├── geo/                    block and tract boundaries with results, for the interactive maps
│   └── img/                    figures
├── reports/                    submission report, full report and slides (PDF)
└── docs/                       rendered website (served by GitHub Pages)
```

## Data sources

- **NAIP aerial imagery**, 2017, 2019 and 2022: USDA Farm Service Agency, accessed through the Microsoft Planetary Computer STAC API.
- **Philadelphia Land Cover Raster 2018** (0.5 ft, seven classes): City of Philadelphia, via PASDA.
- **Census tracts and household income**: U.S. Census Bureau (TIGER/Line; ACS 2014–2018 five-year estimates).
- **Sentinel-2 benchmark**: out-of-fold predictions from my earlier project, *Seeing Philadelphia's Trees from Space*.

## Reproducing the analysis

The notebooks run on Google Colab with a GPU and read and write a project folder on Google Drive. Run `11_unet_naip.ipynb` first, then `12_naip_years.ipynb`. Every stage caches its output and resumes after interruption. The large rasters (the citywide 1 m mask and model weights) are not stored here; the notebooks regenerate them.

To rebuild the website locally:

```bash
pip install pandas plotly folium jupyter
quarto render
```
