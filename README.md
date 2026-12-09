# KPFM + Machine Learning: metallic domain evolution across the VO₂ insulator-to-metal transition

Code accompanying the article:

> J.L. Calderón, M. Ramírez-del-Solar, M. Domínguez. *Combining Kelvin Probe Force Microscopy and Machine Learning to Quantitatively Track Metallic Domain Evolution Across the VO₂ Insulator-to-Metal Transition.* Microscopy and Microanalysis (submitted).

The notebooks segment frequency-modulated KPFM (FM-KPFM) contact potential difference (CPD) maps of VO₂ thin films with unsupervised K-means clustering, and quantify the nucleation, growth, coalescence and percolation of metallic domains during heating.

## Contents

| Notebook | Description |
|---|---|
| `VO2_KPFM_Potential_KMeans_Colab_EN.ipynb` | Trains (or loads) a K-means model on CPD maps exported from Gwyddion (`.gsf`), segments the maps into insulating and metallic domains, and computes the domain descriptors: area fraction, number of domains, mean domain area and largest-domain fraction. It also exports the cluster masks (`.npy`), CPD statistics per cluster and temperature, cluster fraction vs. distance to the grain boundary, and distance-to-grain-boundary maps. |
| `VO2_KPFM_complementary_analysis.ipynb` | Complementary analyses that use the K-means masks as input: Otsu segmentation of the CPD maps for comparison with K-means, distance-to-grain-boundary maps from watershed grain masks, K-means and manual CPD thresholds overlaid on distance maps, and the grain-resolved overlay of metallic domains on the topography. |
| `VO2_KPFM_fractal_analysis.ipynb` | Fractal (perimeter–area) analysis of the minority-phase domains in the K-means masks: perimeter–area exponent α and fractal dimension D_H = 2α per temperature and pooled per phase, with bootstrap confidence intervals and a sensitivity analysis (minimum domain area, perimeter estimator, median filtering). |

Each notebook starts with a table describing all its cells and the order in which to run them.

## Requirements

Python ≥ 3.9 with:

```
numpy pandas matplotlib scipy scikit-learn scikit-image joblib tifffile openpyxl xlsxwriter pillow
```

The notebooks run directly in **Google Colab**, where missing packages are installed automatically. They also run in a local Jupyter environment: there, provide file paths in the `..._PATHS` variables of each cell.

## Input data

- **CPD maps** exported from Gwyddion as Gwyddion Simple Field files (`.gsf`), channel *Potential*, with the temperature in the file name (e.g. `Potential_68C.gsf`).
- **Topography** (`.gsf`) and **binary grain masks** from watershed segmentation in Gwyddion (`.gsf`, 1 = grain, 0 = boundary), for the grain-boundary analyses.
- **K-means masks** (`<map>_cluster_<k>.npy`) exported by the K-means notebook, for the complementary and fractal analyses.

All maps are displayed with the same orientation as in Gwyddion (row 0 at the top).

## Usage

1. Open `VO2_KPFM_Potential_KMeans_Colab_EN.ipynb` and run CELL 1 → 2 → 3.1 (train) or CELL 1 → 3.2 (load a saved `.joblib` model), then CELL 4 (segmentation) and the analysis cells.
2. Export the cluster masks (CELL 5) and use them in `VO2_KPFM_complementary_analysis.ipynb` and `VO2_KPFM_fractal_analysis.ipynb` (metallic-cluster masks, `<map>_cluster_1.npy`).

The model used in the article was trained with two clusters on nine CPD maps (64–77 °C), using 100,000 pixels, the absolute CPD as the only feature, scaling to the 2nd–98th percentiles, `n_init = 20` and `random_state = 42`.

## Citation

If you use this code, please cite the article above (citation details will be updated upon publication).

## License

This code is released under the MIT License (see `LICENSE`).
