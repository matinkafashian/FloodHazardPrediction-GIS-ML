# Exploratory Flood-Hazard Mapping

A geospatial notebook for exploring flood-hazard classification and mapping with a prepared feature table and basin boundary. The CSV and shapefile components are the inputs previously distributed in the repository archive.

## Review or run locally

- Open **flood_final.ipynb** on GitHub to review the workflow.
- Install the dependencies with **python -m pip install -r requirements.txt** in a virtual environment.
- Open the notebook from the repository root and run it in order. It reads **final_dataset_with_predictions.csv** and the four **BASIN** shapefile components. Later cells produce a local CSV and a GeoTIFF.

## Evaluation limits

The supplied CSV already contains predictions. Parts of the notebook derive hazard labels from model outputs and feature scores. The original model comparison scales features before the split and uses a random split. Treat the results as exploratory. A geographic validation would require independent flood observations, train-only preprocessing, and a spatial or temporal holdout. The supplied table does not include the raw imagery preprocessing workflow or complete provenance.
