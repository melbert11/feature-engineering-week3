# Feature Engineering Week 3

This repository contains a small logistics dataset pipeline for cleaning, feature engineering, and exporting AI-ready CSV files.

## Project Structure

- `data/` - source CSV files
- `scripts/` - Jupyter notebooks used for cleaning and feature engineering
- `output/cleaned_data/` - cleaned datasets
- `output/unnormalized/` - engineered datasets before normalization
- `output/normalized/` - normalized outputs, if generated

## Datasets

The project uses three tables:

- `drivers.csv` - driver behavior data
- `inventory.csv` - stock and restock data
- `deliveries.csv` - delivery timing and distance data

The delivery dataset now includes foreign keys for joining:

- `driver_id` -> `drivers.driver_id`
- `item_id` -> `inventory.item_id`

This means you should use joins on those keys instead of a cross join.

## Setup

This repo uses `uv` and `pyproject.toml` for dependency management.

Install dependencies:

```bash
uv sync
```

If you prefer pip, you can install the main packages manually:

```bash
pip install pandas numpy jupyter notebook
```

## How to Run

1. Open `scripts/clean_dataset.ipynb` to clean and standardize the raw CSV files.
2. Open `scripts/feature_engineering.ipynb` to create the derived features.
3. Review the generated files in the `output/` folder.

## Feature Engineering

The notebook create these features:

- `risk_score` for drivers
- `urgency_score` for inventory
- `delay_index` for deliveries

The notebook also generate normalized versions of these features for downstream modeling.

## Notes

- The project is intended for coursework and feature engineering practice.

