# MSCS 634 Lab 5: Clustering Techniques Using DBSCAN and Hierarchical Clustering

**Name:** Suresh Ghimire  
**Course:** MSCS 634 – Advanced Big Data and Data Mining  
**Professor** Satish Penmatsa  
**Lab 5:** Clustering Techniques Using DBSCAN and Hierarchical Clustering

## Purpose of the Lab
This lab explores two clustering techniques on the Wine dataset from `sklearn`: Agglomerative Hierarchical Clustering and DBSCAN. The main goal was to understand how each algorithm forms clusters, how parameter choices affect the results, and how visualizations and evaluation metrics help interpret clustering quality.

## Tools and Libraries Used
- Python
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- scikit-learn
- scipy

## Lab Summary
The Wine dataset was loaded and explored using pandas functions such as `head()`, `info()`, and `describe()`. The features were standardized using `StandardScaler` so that all variables contributed more fairly during clustering.

Hierarchical clustering was tested with `n_clusters = 3`, `4`, and `5`. The cluster plots and dendrogram showed that the method produced stable and predictable groupings.

DBSCAN was tested with multiple parameter combinations:
- `eps = 1.5`, `min_samples = 5`
- `eps = 2.0`, `min_samples = 5`
- `eps = 2.5`, `min_samples = 4`

The DBSCAN results changed significantly depending on the selected parameters, which showed the sensitivity of density-based clustering.

## Key Insights
- Standardizing the data was important because the Wine dataset contains features with different scales.
- Hierarchical clustering produced clear and controlled cluster outputs because the number of clusters was selected in advance.
- The dendrogram helped visualize how observations were merged and gave a better understanding of the hierarchical structure.
- DBSCAN was much more sensitive to parameter choices.
- With `eps=1.5`, DBSCAN treated all 178 points as noise and found no clusters.
- With `eps=2.0`, DBSCAN found 5 clusters and 85 noise points.
- With `eps=2.5`, DBSCAN found 1 cluster and 23 noise points.
- Based on these results, Hierarchical Clustering was more stable for this dataset, while DBSCAN was more useful for showing noise and outliers.

## Evaluation Highlights
### DBSCAN Results
| Parameters | Clusters Found | Noise Points | Silhouette Score | Homogeneity Score | Completeness Score |
|---|---:|---:|---|---:|---:|
| `eps=1.5, min_samples=5` | 0 | 178 | Not applicable | 0.0000 | 1.0000 |
| `eps=2.0, min_samples=5` | 5 | 85 | -0.0329 | 0.3624 | 0.3247 |
| `eps=2.5, min_samples=4` | 1 | 23 | Not applicable | 0.0668 | 0.1885 |

## Strengths and Weaknesses Observed
### Hierarchical Clustering
**Strengths**
- Easy to interpret.
- Dendrogram makes the cluster relationship clear.
- Produced stable results when changing the number of clusters.

**Weaknesses**
- Requires the number of clusters to be chosen beforehand.
- Does not directly identify noise points.

### DBSCAN
**Strengths**
- Can detect noise and outliers.
- Does not require the number of clusters to be fixed in advance.

**Weaknesses**
- Very sensitive to `eps` and `min_samples`.
- Small parameter changes produced very different outcomes.
- Did not perform as consistently as Hierarchical Clustering on this dataset.

## Challenges Faced / Decisions Made
- A key decision was to standardize the features before clustering so that large-scale variables would not dominate the results.
- Different parameter values had to be tested for both methods to understand how cluster formation changed.
- DBSCAN required more tuning than Hierarchical Clustering, especially when trying to reduce the number of noise points.
- All plots were saved to the `/screenshots` folder so they could be reused easily in the final submission.

## Screenshots
> Note: The images below are referenced from the `screenshots/` folder.

### Step 1: Data Preparation and Exploration
![Step 1 Scatter Plot](screenshots/step1_alcohol_vs_malic_acid.png)

### Step 2: Hierarchical Clustering
#### Hierarchical Clustering with 3 Clusters
![Hierarchical 3 Clusters](screenshots/step2_hierarchical_clusters_3.png)

#### Hierarchical Clustering with 4 Clusters
![Hierarchical 4 Clusters](screenshots/step2_hierarchical_clusters_4.png)

#### Hierarchical Clustering with 5 Clusters
![Hierarchical 5 Clusters](screenshots/step2_hierarchical_clusters_5.png)

#### Dendrogram
![Dendrogram](screenshots/step2_dendrogram.png)

#### Truncated Dendrogram
![Truncated Dendrogram](screenshots/step2_dendrogram_truncated.png)

### Step 3: DBSCAN Clustering
#### DBSCAN with `eps=1.5`, `min_samples=5`
![DBSCAN eps1.5 min5](screenshots/step3_dbscan_eps1_5_min5.png)

#### DBSCAN Noise Highlighted
![DBSCAN Noise Highlighted](screenshots/step3_dbscan_noise_highlighted.png)

#### DBSCAN with `eps=2.0`, `min_samples=5`
![DBSCAN eps2.0 min5](screenshots/step3_dbscan_eps2_0_min5.png)

#### DBSCAN with `eps=2.5`, `min_samples=4`
![DBSCAN eps2.5 min4](screenshots/step3_dbscan_eps2_5_min4.png)

## Conclusion
This lab showed that Hierarchical Clustering and DBSCAN behave very differently on the same dataset. Hierarchical Clustering gave more stable and easier-to-interpret results, while DBSCAN was helpful for identifying noise but was much more sensitive to parameter settings. Overall, the lab improved understanding of how clustering algorithms must be tuned and interpreted based on the dataset.
