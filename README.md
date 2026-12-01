# YouTube Gaming Viewer Engagement Prediction

Introduction to Data Science (Fall 2026) course project at FAST-NUCES Karachi.

- **Muhammad Zaheer Saqib** (25K-2515)
- **Muhammad Yousuf Abdul Rehman** (25K-2534)

## Problem & Approach

Raw view counts favor established channels with large audiences. To measure viewer interaction on a more even footing, engagement is defined as:

```text
engagement_score = (likes + comment_count) / views
```

Videos at or above the 75th percentile (`0.06346`) are labeled **1** (High Engagement), and all others are labeled **0** (Standard Engagement).

To avoid target leakage, post-publish interaction metrics (`views`, `likes`, `dislikes`, `comment_count`) are used only for target creation and exploratory analysis. Model training uses pre-publish metadata from titles, tags, and upload timing.

## Dataset

Source: [Kaggle Trending YouTube Video Statistics](https://www.kaggle.com/datasets/datasnaek/youtube-new) (`USvideos.csv`, `GBvideos.csv`, `CAvideos.csv`).

| Stage | Record Count | Notes |
| :--- | :---: | :--- |
| Combined raw rows | 120,746 | US (40,949), GB (38,916), CA (40,881) |
| Gaming category (`category_id == 20`) | 3,949 | Filtered from combined trending data |
| Cleaned records | 3,707 | Deduplicated, timestamp-parsed, and range-checked |
| Model feature matrix `X` | 23 | Pre-publish lexical, tag, and timing features |

## Repository Layout

```text
IDS Project/
├── data/
│   ├── USvideos.csv
│   ├── GBvideos.csv
│   ├── CAvideos.csv
│   └── cleaned_engineered_gaming.csv
├── figures/
│   ├── views_distribution.png
│   ├── engagement_by_day_boxplot.png
│   ├── temporal_engagement_heatmap.png
│   ├── correlation_heatmap.png
│   ├── engineered_features_eda.png
│   ├── pca_kmeans_clusters.png
│   ├── decision_tree.png
│   ├── confusion_matrices.png
│   ├── roc_curves.png
│   └── feature_importances.png
├── notebooks/
│   └── YouTube Gaming Engagement.ipynb
├── report/
│   └── Project Report.docx
├── requirements.txt
└── README.md
```

## Results

### 5-Fold Stratified Cross-Validation

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Decision Tree | 0.8363 | 0.7095 | 0.5890 | 0.6427 | 0.8458 |
| Random Forest | 0.8975 | 0.8446 | 0.7238 | 0.7790 | 0.9527 |
| XGBoost | 0.8800 | 0.7316 | 0.8252 | 0.7751 | 0.9407 |

### Holdout Test Set (80/20 Stratified Split, n = 742)

| Model | Accuracy | Precision | Recall | F1 Macro | F1 Weighted | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Decision Tree | 0.8342 | 0.8387 | 0.4194 | 0.7285 | 0.8130 | 0.8324 |
| Random Forest | 0.8881 | 0.8160 | 0.7151 | 0.8445 | 0.8856 | 0.9472 |
| XGBoost | 0.8720 | 0.7177 | 0.8065 | 0.8361 | 0.8743 | 0.9356 |

## Setup & Execution

Install dependencies:

```bash
pip install -r requirements.txt
```

Make sure `USvideos.csv`, `GBvideos.csv`, and `CAvideos.csv` are in `data/`, then open and run `notebooks/YouTube Gaming Engagement.ipynb`:

```bash
jupyter notebook
```
