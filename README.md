# County Rainfall and Planting Advisory

## Project Summary

This project cleans raw monthly rainfall readings from five Kenyan counties (Nairobi, Nakuru, Kisumu, Mombasa, and Machakos), analyzes seasonal patterns using NumPy, and exports a county-level summary (`rainfall_summary.csv`) to support SMS planting advisories.

## How to Run

1. Install dependencies: `pip install -r requirements.txt`
2. Open and run `rainfall_analysis.ipynb` in Jupyter or [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kiplah/plp-da-a2-rainfall-advisory/blob/main/rainfall_analysis.ipynb)

## Planting Advisory

- Farmers in Nairobi, Nakuru, Kisumu, and Mombasa should target the **Apr-May** planting window, when two-month combined rainfall is highest across these counties.
- Machakos experiences **7 dry months** (below 50 mm), so farmers there should prioritize drought-tolerant crops and prepare for the **Nov-Dec** window.
- Because Machakos's **April** and **September** readings were missing and imputed with the annual mean (**68 mm**), the NGO should verify April rainfall locally before sending Machakos SMS alerts.
