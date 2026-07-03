# Parkinson's Voice Biomarker Clustering

## Project Overview
This project applies unsupervised machine learning (k-means clustering) 
to voice biomarker data collected from Parkinson's disease patients via 
home telemonitoring. Rather than predicting disease severity, the goal 
is to explore whether patients naturally group into distinct subtypes 
based on their voice features alone.

This was developed as an individual exam project for the course 
Digital Health Data Analytics & AI (SS26), Deggendorf Institute of 
Technology, under the supervision of Prof. Dr. Mouzhi Ge.

## Dataset
- **Source:** Kaggle — Parkinson's Telemonitoring Dataset
- **Original paper:** Tsanas et al. (2010), IEEE Transactions on 
  Biomedical Engineering
- **Size:** 5,875 recordings from 42 Parkinson's disease patients
- **Features:** 16 voice biomarker measurements per recording 
  (jitter, shimmer, HNR, NHR, RPDE, DFA, PPE and variants)
- **Clinical variables:** motor UPDRS, total UPDRS, age, sex

## What the Notebook Does
1. Loads and inspects the dataset
2. Aggregates recordings to one row per patient (42 patients total)
3. Standardizes the 16 voice features
4. Determines optimal number of clusters using elbow method 
   and silhouette score
5. Detects and removes an extreme outlier (subject 36)
6. Re-runs clustering on the cleaned 41-patient dataset
7. Validates clusters against clinical variables (UPDRS, age, sex) 
   using t-tests and correlation analysis
8. Visualizes results with boxplots

## Key Finding
K-means identified two balanced patient clusters (22 vs 19 patients). 
These clusters were significantly associated with patient age (p = 0.005) 
but not with Parkinson's-specific motor severity (UPDRS, p > 0.10), 
suggesting the voice-based grouping currently reflects age-related vocal 
differences rather than disease-specific subtypes.

## Libraries Required
- pandas
- scikit-learn
- scipy
- matplotlib
- seaborn

All libraries are pre-installed in Google Colab. No additional 
installation is needed if running in Colab.

## How to Run
1. Open the .ipynb file in Google Colab 
   (File → Upload notebook, or drag and drop)
2. Upload the dataset CSV file when prompted 
   (download from Kaggle: search "Parkinson's Telemonitoring Dataset")
3. Run all cells in order (Runtime → Run all)



