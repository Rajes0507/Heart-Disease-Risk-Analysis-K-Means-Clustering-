# Heart Disease Risk Analysis (K-Means Clustering)

Unsupervised machine learning module analyzing **918 clinical patient records** across 15 standardized health features (`heart_preprocessed.csv`) to uncover distinct heart disease risk profiles using **K-Means Clustering** and **PCA**.

## Methodology & Results
- **Preprocessing:** Converted boolean clinical indicators to integers and standardized all 15 feature columns (excluding the target label `HeartDisease`) with `StandardScaler`.
- **Optimal Cluster Selection (`k = 2` to `10`):** Evaluated inertia via the Elbow Method and Silhouette Scores, selecting **`k = 4`** (`silhouette score = 0.1805`, `inertia = 9522.23`).
- **Cluster Risk Profiling (mean `HeartDisease` rate per cluster):**
  - **Cluster 0:** `83.5%` heart disease rate (`ST_Slope_Flat`: `87.7%`, `ExerciseAngina_Y`: `62.0%`)
  - **Cluster 3:** `82.5%` heart disease rate (`RestingECG_ST`: `96.5%`, `ExerciseAngina_Y`: `65.7%`, mean age `58.7`)
  - **Cluster 1:** `43.5%` heart disease rate (`ChestPainType_TA`: `100%`)
  - **Cluster 2:** `14.7%` heart disease rate (`ST_Slope_Up`: `96.0%`, mean age `49.6`)
- **Visualization:** Projected standardized features onto 2 principal components (`PCA(n_components=2)`) to plot cluster separation alongside Elbow Method and Silhouette Score charts.

## Tech Stack
- Python, Pandas, NumPy, Scikit-learn (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`), Matplotlib, Google Colab
