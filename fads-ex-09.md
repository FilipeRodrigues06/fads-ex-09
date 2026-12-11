# FADS – Exercise 9: Unsupervised Learning

**Filipe Rodrigues**

## 1. Cluster analysis

The data come from the 2019 Portuguese Agricultural Census and are organised by parish. The dataset has 3,068 observations and 16 columns: three geographical identifiers and 13 numerical variables related to education, labour and agricultural production. As suggested in the exercise, the analysis only includes mainland Portugal (2,858 parishes), since the agricultural context in Madeira and the Azores is different. There are no missing values.

The histograms, scatterplots and boxplots show that some variables have very different distributions and contain extreme values. For example, agricultural production value is expressed in euros and has much larger numerical values than several other variables. This can affect clustering based on Euclidean distance. StandardScaler subtracts the mean and divides by the standard deviation of each variable to reduce the effect of these differences in scale.

### K-means and hierarchical clustering

The first part follows the lecturer's example: K-means with five clusters using the original data and Ward's hierarchical clustering with four clusters using standardised data.

- Unscaled K-means (k = 5), cluster sizes: 0: 2,431, 1: 25, 2: 303, 3: 4, 4: 95.
- Standardised Ward (k = 4), cluster sizes: 0: 685, 1: 2,134, 2: 1, 3: 38.

In the K-means solution, one cluster contains 2,431 parishes while the smallest has only four. This may be related to the influence of production value on the calculation of distances. The Ward solution also includes a cluster with only one parish. It would be interesting to look at the characteristics of that parish before deciding whether it should be excluded.

Both methods were then tested using the same standardised data, with four, five and six clusters.

| Method | k | Silhouette | Smallest cluster | Largest cluster |
|---|---:|---:|---:|---:|
| K-means | 4 | 0.409 | 1 | 1,928 |
| Ward | 4 | 0.446 | 1 | 2,134 |
| K-means | 5 | 0.291 | 1 | 1,343 |
| Ward | 5 | 0.436 | 1 | 2,134 |
| K-means | 6 | 0.298 | 1 | 1,333 |
| Ward | 6 | 0.211 | 1 | 1,211 |

Ward with four clusters has the highest silhouette score (0.446) among the solutions tested. For four clusters, the adjusted Rand index is 0.666, meaning that the two methods show some agreement but do not group all the parishes in the same way. To decide which solution makes more sense, it would also be necessary to look at the agricultural characteristics of each cluster and the parishes included in it.

Full results and plots: [031-cluster-example.ipynb](https://github.com/FilipeRodrigues06/fads-ex-09/blob/main/031-cluster-example.ipynb).

## 2. Dimensionality reduction

In the second notebook, PCA is applied to the standardised data to reduce the number of variables. Initially, the first two principal components explain 71.55% of the variance. Following the Isolation Forest example, 286 observations are flagged using a contamination parameter of 10%. After excluding these observations, 2,572 parishes remain and the first two components explain 65.32% of the variance of this new dataset.

Seven components would be needed to explain at least 90% of the variance after filtering. Using only two makes it easier to visualise the results, but some information is lost.

Repeating the clustering with four clusters on the two PCA scores gives:

- K-means cluster sizes: 0: 1,116, 1: 202, 2: 399, 3: 855.
- Ward cluster sizes: 0: 1,491, 1: 409, 2: 588, 3: 84.

The adjusted Rand index is 0.387. The two methods therefore produce different groups, even when using the same two principal components.

### Parameter experiments

The analysis was repeated with contamination values of 5% and 10%, using two components, three components and all standardised variables. The number of clusters remained four.

| Contamination | Retained parishes | Feature space | Method | Variance retained | Silhouette |
|---:|---:|---|---|---:|---:|
| 5% | 2,715 | PCA 2 | K-means | 66.22% | 0.463 |
| 5% | 2,715 | PCA 2 | Ward | 66.22% | 0.384 |
| 5% | 2,715 | PCA 3 | K-means | 74.91% | 0.401 |
| 5% | 2,715 | PCA 3 | Ward | 74.91% | 0.348 |
| 5% | 2,715 | Full | K-means | 100.00% | 0.285 |
| 5% | 2,715 | Full | Ward | 100.00% | 0.245 |
| 10% | 2,572 | PCA 2 | K-means | 65.32% | 0.460 |
| 10% | 2,572 | PCA 2 | Ward | 65.32% | 0.327 |
| 10% | 2,572 | PCA 3 | K-means | 74.06% | 0.391 |
| 10% | 2,572 | PCA 3 | Ward | 74.06% | 0.373 |
| 10% | 2,572 | Full | K-means | 100.00% | 0.269 |
| 10% | 2,572 | Full | Ward | 100.00% | 0.237 |

With 10% filtering and two components, K-means has a silhouette score of 0.460, compared with 0.327 for Ward. Using three components explains more variance (74.06%), but the K-means silhouette score decreases to 0.391. This does not necessarily mean that using two components is better, since the distances are calculated in different spaces. It is also important to remember that unusual parishes may reflect real agricultural differences and not errors in the dataset.

Full results and plots: [032-pca-example.ipynb](https://github.com/FilipeRodrigues06/fads-ex-09/blob/main/032-pca-example.ipynb).

## 3. Conclusion

The main conclusion from this exercise is that the groups obtained depend on the method used, the scale of the variables and the parameters chosen. PCA helps simplify the analysis when several variables are involved, but it does not retain all the original information. From a geographical perspective, a possible next step would be to map the clusters in QGIS and see whether the groups correspond to particular agricultural regions. This was not part of the exercise, but it would help interpret the results.

## Source and reproducibility

- [Lecturer's exercise instructions](https://github.com/isa-ulisboa/greends-fads-exercises/blob/main/fads_ex_09_unsupervised_learning.md)
- [Original notebooks and census data](https://github.com/isa-ulisboa/greends-fads-jupyter/tree/main/example03-cluster), source commit 118c6a4687b5eb32af86e81a2c8532db3484b9fa.
- Dataset: `raw-data/data_agric_census_freg.csv`.

Both notebooks follow the lecturer's examples, with the missing plots completed and some additional parameter tests. A fixed random seed and a defined number of K-means initialisations were used so that the results can be reproduced. A sample of 700 records was used only for the scatterplot matrix. The initial clustering uses all 2,858 mainland parishes; the PCA experiments also consider the filtered datasets described above. Both notebooks include the outputs.
