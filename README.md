# Pixel-based landslide susceptibility modelling in Huancabamba (Peru)

This repository contains the code used to reproduce the modelling workflow presented in the study:

**"Spatially explicit validation of pixel-based landslide susceptibility modelling in the northern Peruvian Andes"**

The analysis evaluates landslide susceptibility using Random Forest and multi-scale spatial block cross-validation.

---

## Author

Wendy Quiroz

Instituto Geofísico del Perú (IGP)

---

## Repository contents

The repository includes:

- Python notebook implementing the modelling workflow
- scripts for spatial block cross-validation
- code for model evaluation and variable importance analysis

---

## Methodological overview

The modelling workflow includes the following steps:

1. Preparation of terrain conditioning factors
2. Rasterization of the landslide inventory
3. Generation of pseudo-absence samples using a buffer strategy
4. Spatial block cross-validation at multiple spatial scales
5. Random Forest model training
6. Evaluation using discrimination and calibration metrics
7. Generation of a landslide susceptibility map

---

## Main libraries used

The analysis relies on the following Python libraries:

- numpy
- pandas
- geopandas
- rasterio
- scikit-learn
- matplotlib
- shapely
- scipy

Dependencies are listed in:
requirements.txt

Install them using:
pip install -r requirements.txt


---

## Reproducibility

All analyses are implemented in the provided notebook.  
Running the notebook reproduces the modelling workflow used in the study.

---

## Notes on model interpretation

Because the modelling dataset was constructed using balanced sampling (1:1 presence and pseudo-absence), the Random Forest outputs are interpreted as **susceptibility scores** rather than absolute probabilities of landslide occurrence.

---

## License

This repository is provided for scientific reproducibility and research purposes.
