# Separating Random from Systematic Defects in Wafer Maps

An unsupervised, interpretable approach to classifying wafer maps from the WM-811K dataset as showing either a random or a systematic defect pattern, without using expert labels to train the model.

## Key Results

Labels are used only for evaluation. For identifying random wafers:

| Split | Random wafers | Precision | Recall |
|:---|---:|---:|---:|
| Training | 68.7% | 0.943 | 0.983 |
| Test | 93.6% | 0.967 | 0.992 |

Because the model is trained without labels, the training set serves as an additional evaluation set.

## Approach

Each wafer is summarized by its overall defect rate and four spatial features, each measuring how far the defects depart from a random arrangement. The four spatial measures are illustrated in the following schematic diagram, which highlights how each measure is effective at capturing specific non-random defect patterns.

![Spatial features derived from a wafer map](feature_schematic.png)

K-means clustering runs separately on two groups of features. In each clustering, the clusters representing random wafers are identified by what their centroids mean, not by labels. A wafer is classified as random only if no group of features finds evidence against randomness.

## Viewing the Analysis

The full analysis is in [`wafer_map_random_vs_systematic.ipynb`](wafer_map_random_vs_systematic.ipynb). If GitHub fails to render it, open it in [nbviewer](https://nbviewer.org/github/andrew0202-art/wafer-map-defect-randomness/blob/main/wafer_map_random_vs_systematic.ipynb) or [Google Colab](https://colab.research.google.com/github/andrew0202-art/wafer-map-defect-randomness/blob/main/wafer_map_random_vs_systematic.ipynb).

## Data

The analysis uses the WM-811K dataset of 811,457 real-world wafer maps, released with:

> M.-J. Wu, J.-S. R. Jang, and J.-L. Chen, "Wafer Map Failure Pattern Recognition and Similarity Ranking for Large-Scale Data Sets," *IEEE Transactions on Semiconductor Manufacturing*, vol. 28, no. 1, pp. 1–12, 2015. [doi:10.1109/TSM.2014.2364237](https://doi.org/10.1109/TSM.2014.2364237)

The dataset is not included in this repository because of its size. It is available on [Kaggle](https://www.kaggle.com/datasets/qingyi/wm811k-wafer-map). To download it with the Kaggle API, you need your own Kaggle API key, which you can generate from your Kaggle account settings. Then run:

```bash
kaggle datasets download -d qingyi/wm811k-wafer-map
```

## Environment

The analysis was developed in Google Colab (Python 3).

