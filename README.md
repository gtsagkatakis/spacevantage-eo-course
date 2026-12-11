# AI/ML for Earth Observation: course exercises

Notebooks and data for the exercises of the course "AI/ML for Earth Observation",
developed for the SpaceVantage project (co-funded by the European Union).

Grigorios Tsagkatakis, University of Crete and FORTH-ICS

## Exercise 3: Classify crop type from a Sentinel-2 season

Train an LSTM and a transformer on Sentinel-2 time series of field parcels in
Brittany, France, and compare them on a region the models have not seen.

[Open in Colab](https://colab.research.google.com/github/gtsagkatakis/spacevantage-eo-course/blob/main/Exercise_3_BreizhCrops_subset.ipynb)

| File | Purpose |
|---|---|
| `Exercise_3_BreizhCrops_subset.ipynb` | The exercise |
| `breizhcrops_subset.npz` | The data (see Releases) |
| `BreizhCrops_make_subset.ipynb` | How the data file was produced |

## The data file

`breizhcrops_subset.npz` is a subset of the BreizhCrops dataset (2017, Sentinel-2
L1C, top-of-atmosphere reflectance averaged over each parcel).

- Training: 20,000 parcels from region FRH01
- Test: 10,000 parcels from region FRH04
- Each parcel: 45 dates, evenly spaced over its own observations, × 13 bands
- Reflectance is scaled to 0–1; clouds are not removed
- Parcels are drawn at random with a fixed seed

| Array | Shape | Content |
|---|---|---|
| `X_train`, `X_test` | N × 45 × 13 | Reflectance per date and band |
| `doy_train`, `doy_test` | N × 45 | Day of year of each date |
| `y_train`, `y_test` | N | Class id |
| `id_train`, `id_test` | N | Parcel id in BreizhCrops |
| `class_names`, `band_names` | 9, 13 | Names for the class ids and bands |

Load it with:

    import numpy as np
    d = np.load("breizhcrops_subset.npz")
    X, y = d["X_train"], d["y_train"]

## Source and credit

The data comes from BreizhCrops. If you use it, cite the original authors:

Rußwurm, M., Pelletier, C., Zollner, M., Lefèvre, S., Körner, M. (2020).
BreizhCrops: A Time Series Dataset for Crop Type Mapping. ISPRS Archives,
XLIII-B2-2020. https://doi.org/10.5194/isprs-archives-XLIII-B2-2020-1545-2020

Original dataset and code: https://github.com/dl4sits/BreizhCrops

The subset is redistributed under the terms of the original dataset: [licence to be confirmed].
