# Deforestation Monitoring with Sentinel-2 – São Félix do Xingu

Mini project for the course **Image Processing and Learning for Earth Observation (IPL4EO), 2025**. This project measures forest loss between **2018 and 2024** in the municipality of São Félix do Xingu (Pará, Brazil). It compares bitemporal Sentinel-2 imagery using two methods: an NDVI threshold and a fine-tuned CNN segmentation model.

## Notebooks
| Notebook | Content |
|---|---|
| `Task_1.ipynb` | Get the municipality boundary from OpenStreetMap (`osmnx`). Query the Copernicus Data Space OData API for Sentinel-2 L2A scenes in the dry seasons of both years. Download the bands through the Copernicus S3 endpoint (`boto3`) and visualize them. |
| `Task_2.ipynb` | Load a ResNet-18 segmentation model pretrained on BigEarthNet v2 and fine-tune it for forest segmentation in the Amazon (PyTorch Lightning, LMDB dataset). Track mIoU. |
| `Task_3.ipynb` | Resample 20 m bands to 10 m and split the tiles into 120×120 patches. Compute NDVI and CNN forest masks for 2018 and 2024, estimate forest loss per patch, and compare the two methods qualitatively. |

Fine-tuning results (`src/ipl4eo_miniproject_2025/logs/finetune/version_0/metrics.csv`): best validation mIoU **0.727**, test mIoU **0.735**.

## Tech stack
Python 3.12, PyTorch + Lightning, torchmetrics, ConfigILM, rasterio, geopandas, shapely, osmnx, boto3, NumPy, Matplotlib, Jupyter; dependencies managed with `uv` (`pyproject.toml`, `uv.lock`).

## Setup
```bash
uv sync
uv run jupyter lab
```
Downloading data in Task 1 needs Copernicus Data Space credentials, which are read from a local `.env` file (not part of this repository):
```
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
CDSE_USER=...
CDSE_PASSWORD=...
```
The satellite data, LMDB datasets and model checkpoints (several GB) are **not included**. Task 1 downloads the Sentinel-2 scenes. The pretrained BigEarthNet checkpoint and the training LMDBs were provided by the course.

## Context
University course project: IPL4EO mini project 2025. The notebook structure and task descriptions were provided by the course; the solutions are my own work. Author: Theodor Hagen.
