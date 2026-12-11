# FADS – Exercise 9: Unsupervised Learning

Filipe Rodrigues

## 1. Cluster analysis

The data are from the Portuguese Agricultural Census of 2019. There are 3,068 parishes and 16 columns, of which 13 are numerical variables. These describe education, labour and agricultural production. Following the exercise, only the 2,858 mainland parishes were included in the cluster analysis. No missing values were found.

The plots show that the variables have different distributions and some extreme values. Production value, for example, is measured in euros and can have a large influence on distance calculations. Standardisation helps reduce this problem.

### K-means and Ward

The original example uses five clusters for K-means (without standardisation) and four for Ward (with standardisation).

| Method | Number of parishes per cluster (in label order) |
|---|---|
| K-means (5 clusters) | 2,431; 25; 303; 4; 95 |
| Ward (4 clusters) | 685; 2,134; 1; 38 |

The groups are quite uneven. In particular, Ward separates one parish from all the others. This does not necessarily mean that the parish should be removed. Its agricultural characteristics may simply be different.

To compare the methods using the same standardised data, three values of k were tested:

| k | K-means silhouette | Ward silhouette | K-means min/max size | Ward min/max size |
|---:|---:|---:|---:|---:|
| 4 | 0.409 | 0.446 | 1 / 1,928 | 1 / 2,134 |
| 5 | 0.291 | 0.436 | 1 / 1,343 | 1 / 2,134 |
| 6 | 0.298 | 0.211 | 1 / 1,333 | 1 / 1,211 |

Ward with four clusters gives the highest silhouette score in this comparison. The adjusted Rand index for the two methods at k = 4 is 0.666. Before choosing a final solution, it would be useful to examine the parishes and variables that characterise each group.

[Notebook 1 – Cluster analysis](https://github.com/FilipeRodrigues06/fads-ex-09/blob/main/031-cluster-example.ipynb)

## 2. Principal Component Analysis (PCA)

PCA was applied to the standardised variables. The first two components explain 71.55% of the variance. Isolation Forest (10% contamination) flags 286 observations, leaving 2,572 parishes. After filtering, two components explain 65.32% of the variance. Seven components are needed to reach 90%.

The cluster analysis was then repeated with the first two components and four clusters.

| Method | Number of parishes per cluster (in label order) |
|---|---|
| K-means | 1,116; 202; 399; 855 |
| Ward | 1,491; 409; 588; 84 |

The adjusted Rand index is 0.387, so the two methods produce different results even when using the same PCA scores.

### Testing other parameters

The table compares two contamination settings and different numbers of components, keeping four clusters throughout.

| Contamination | Parishes | Variables | Variance explained | K-means silhouette | Ward silhouette |
|---:|---:|---|---:|---:|---:|
| 5% | 2,715 | 2 PCs | 66.22% | 0.463 | 0.384 |
| 5% | 2,715 | 3 PCs | 74.91% | 0.401 | 0.348 |
| 5% | 2,715 | All | 100% | 0.285 | 0.245 |
| 10% | 2,572 | 2 PCs | 65.32% | 0.460 | 0.327 |
| 10% | 2,572 | 3 PCs | 74.06% | 0.391 | 0.373 |
| 10% | 2,572 | All | 100% | 0.269 | 0.237 |

Using three components retains more variance than using two. However, the silhouette scores also change. Since the feature spaces are different, these scores alone are not enough to decide which solution is better. The observations removed by Isolation Forest may also represent real differences between parishes rather than errors.

[Notebook 2 – PCA](https://github.com/FilipeRodrigues06/fads-ex-09/blob/main/032-pca-example.ipynb)

## 3. Conclusion

The exercise shows how the choice of method, standardisation and number of clusters can affect the results. PCA is useful for simplifying the analysis, although some information is lost. A possible next step would be to map the clusters in QGIS to see if the groups have a geographical pattern and how they relate to agriculture in different parts of Portugal.

## Sources and notes

- [Exercise 9 instructions](https://github.com/isa-ulisboa/greends-fads-exercises/blob/main/fads_ex_09_unsupervised_learning.md)
- [Original notebooks and data](https://github.com/isa-ulisboa/greends-fads-jupyter/tree/118c6a4687b5eb32af86e81a2c8532db3484b9fa/example03-cluster)
- Data file: `raw-data/data_agric_census_freg.csv`.

The notebooks include the additional plots and parameter tests. A fixed random seed and a defined number of K-means initialisations allow the results to be reproduced. The scatterplot matrix uses a sample of 700 records for visualisation only; the initial mainland cluster analysis uses all 2,858 records.
