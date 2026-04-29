<h1 align="center">
F1 Pattern Recognition: Driver Behavior Analysis using <br> Machine Learning and Clustering Algorithms
</h1>

Course: CAP5638 - Pattern Recognition | Spring 2026
Institution: Florida State University, Department of Computer Science

---

## Team Members

| Name | Email |
|------|-------|
| Bharadwaj Manne | bm24o@fsu.edu |
| Aamuktha Rao Rangineni | ar23co@fsu.edu | |

---

## Abstract
 
This project identifies and analyzes distinct behavioral patterns in Formula 1 driver performance across 75 years of racing data (1950-2024). Using a combination of unsupervised learning techniques, K-Means, DBSCAN, and Hierarchical Clustering, alongside dimensionality reduction via PCA, we classify drivers into three distinct behavioral archetypes: Consistent Climbers, Midfield Stabilizers, and Volatile Drivers.
 
The analysis engineers 7 behavioral features from position change metrics, normalizes them using StandardScaler, and applies statistical significance testing (permutation tests, chi-square tests) to validate clustering results. Supervised learning models (Random Forest, Linear Regression) are trained using 5-fold cross-validation to predict driver performance characteristics, achieving a 37.9% improvement over naive baselines.
 
The project leverages 26,759 historical race records from the Kaggle F1 dataset, validates results on 2024 season data, and generates 12 visualizations documenting cluster assignments, transition matrices, and model performance metrics.
 
---
 
## Repository Structure
 
```
2026-Spring-CAP5638-ApexFlow-F1-Driver-Behavior-Analysis/
|
|-- Source_Code/
|   |-- f1_analysis.ipynb
|   |-- requirements.txt
|
|-- Results/
|   |-- behavioral_space.png
|   |-- pca_behavioral_space.png
|   |-- k_selection.png
|   |-- dbscan_eps_selection.png
|   |-- dbscan_outliers_pca.png
|   |-- cluster_over_time.png
|   |-- era_cluster_composition.png
|   |-- hierarchical_clustering.png
|   |-- driver_longitudinal.png
|   |-- permutation_test.png
|   |-- transition_heatmap.png
|   |-- supervised_comparison.png
|
|-- ApexFlow_Report.pdf
|
|-- ApexFlow_Presentation.pdf
|
|-- README.md
```
 
---
 
## Results and Visualizations
 
### PCA Behavioral Space
![PCA Behavioral Space](Results/pca_behavioral_space.png)
 
### Behavioral Space (K-Means Clusters)
![Behavioral Space](Results/behavioral_space.png)
 
### K-Selection Elbow Curve
![K Selection](Results/k_selection.png)
 
### Hierarchical Clustering Dendrogram
![Hierarchical Clustering](Results/hierarchical_clustering.png)
 
### DBSCAN Epsilon Selection
![DBSCAN Eps Selection](Results/dbscan_eps_selection.png)
 
### DBSCAN Outlier Detection
![DBSCAN Outliers](Results/dbscan_outliers_pca.png)
 
### Cluster Evolution Over Time
![Cluster Over Time](Results/cluster_over_time.png)
 
### Era-Based Cluster Composition
![Era Cluster Composition](Results/era_cluster_composition.png)
 
### Driver Longitudinal Trajectories
![Driver Longitudinal](Results/driver_longitudinal.png)
 
### Season-to-Season Transition Heatmap
![Transition Heatmap](Results/transition_heatmap.png)
 
### Permutation Significance Test
![Permutation Test](Results/permutation_test.png)
 
### Supervised Model Comparison
![Supervised Comparison](Results/supervised_comparison.png)
 
---
 
## Setup and Running Instructions
 
### Prerequisites
 
- Python 3.10 or higher
- pip package manager
- Git
### Step 1 - Clone the Repository
 
```bash
git clone https://github.com/Teaching-Class-Projects-Highlights/2026-Spring-CAP5638-ApexFlow-F1-Driver-Behavior-Analysis.git
cd 2026-Spring-CAP5638-ApexFlow-F1-Driver-Behavior-Analysis
```
 
### Step 2 - Install Dependencies
 
```bash
pip install -r Source_Code/requirements.txt
```
 
### Step 3 - Launch the Notebook
 
```bash
jupyter notebook Source_Code/f1_analysis.ipynb
```
 
### Step 4 - Run All Cells
 
In Jupyter: Kernel > Restart and Run All
 
The first cell automatically downloads the complete dataset from Google Drive into a data/ folder. No manual data setup is required. The notebook will execute all 54 cells and reproduce the complete analysis pipeline.
 
---
 
## Data
 
The dataset is hosted on Google Drive and downloaded automatically by the notebook. Do not manually download or place any files.
 
Google Drive dataset link: https://drive.google.com/drive/folders/1zmh2uDPgVtXeyX0Gun_Ry9uQ_wHNgeak?usp=sharing
 
| Dataset | Description | Records |
|---------|-------------|---------|
| Historical F1 Data (1950-2023) | Race results, qualifying, drivers, constructors | 26,759 race records |
| 2024 Season Data | External validation dataset | 24 drivers |
 
Data source: Kaggle F1 Dataset (Ergast Motor Racing API)
 
---
 
## Features Engineered
 
| Feature | Description |
|---------|-------------|
| avg_gain | Mean position change across races (grid to finish) |
| gain_pct | Percentage of races with positive position gains |
| volatility | Standard deviation of position changes |
| p10_gain | 10th percentile position change (worst races) |
| p90_gain | 90th percentile position change (best races) |
| gain_per_qual_rank | Position gain normalized by qualifying rank |
| teammate_delta_avg | Average finish position relative to teammate |
 
---
 
## Key Results
 
### Clustering Performance
 
| Metric | Value |
|--------|-------|
| Optimal K (elbow method) | 3 |
| Permutation test p-value | < 0.001 (highly significant) |
| Adjusted Rand Index (Hierarchical vs K-Means) | 0.3868 |
| Driver-seasons analyzed | 604 |
| 2024 validation drivers | 24 |
 
### Driver Archetypes
 
| Cluster | Archetype | Characteristics |
|---------|-----------|----------------|
| 0 | Midfield Stabilizers | Near-zero avg_gain, moderate volatility, limited upward mobility |
| 1 | Volatile Drivers | High volatility, high p90_gain, unpredictable performance |
| 2 | Consistent Climbers | High avg_gain, high gain_pct, low volatility |
 
### Supervised Learning Performance
 
| Model | MAE | Improvement over Baseline |
|-------|-----|--------------------------|
| Naive Baseline | 4.194 | N/A |
| Linear Regression | 3.256 | 22.4% |
| Random Forest (5-fold CV) | 2.567 +/- 0.045 | 37.9% |
 
---
 
## Technologies Used
 
| Category | Technology |
|----------|-----------|
| Language | Python 3.10+ |
| ML Libraries | scikit-learn 1.2+, pandas 1.5+, numpy 1.23+ |
| Visualization | matplotlib 3.6+, seaborn 0.12+ |
| Statistics | scipy 1.9+ |
| Notebook | Jupyter 1.0+, IPython 8.0+ |
| Data Download | gdown 4.6+ |
 
---
 
## Report and Presentation
 
- [Final Report](ApexFlow_Report.pdf)
- [Presentation Slides](ApexFlow_Presentation.pdf)
---
 
## Contact
 
- Bharadwaj Manne: bm24o@fsu.edu
- Aamuktha Rao Rangineni: ar23co@fsu.edu