# FADS – Exercise 9: Unsupervised Learning

**Filipe Rodrigues**

## 1. Cluster analysis

The dataset is from the 2019 Portuguese Agricultural Census, aggregated at parish level. It contains 3,068 observations and 16 columns, including three geographical identifiers and 13 numeric variables related to education, labour and agricultural production. Following the exercise, I restricted the analysis to mainland Portugal (2,858 parishes). Madeira and the Azores were excluded to make the agricultural context more comparable, not because their observations were invalid. There were no missing values.

The histograms, scatterplots and boxplots show differences in the scale and distribution of the variables, including extreme observations. Standardization is important when using Euclidean distance because production value is expressed in euros, whereas the other variables have different units. StandardScaler centres the variables and divides them by their standard deviation.

### K-means and hierarchical clustering

I reproduced the original K-means example with five clusters on the unscaled data and Ward hierarchical clustering with four clusters on standardized data.

- Unscaled K-means (k = 5), cluster sizes: 0: 2,431, 1: 25, 2: 303, 3: 4, 4: 95.
- Standardized Ward (k = 4), cluster sizes: 0: 685, 1: 2,134, 2: 1, 3: 38.

The unscaled K-means result is highly unbalanced, with 2,431 parishes in the largest group and only four in the smallest. Production value may dominate distances because of its numerical scale. Ward also identifies a singleton, which should be examined as a potentially unusual parish rather than automatically removed.

To compare the methods more fairly, I tested both on the same standardized variables, varying the number of clusters.

| Method | k | Silhouette | Smallest cluster | Largest cluster |
|---|---:|---:|---:|---:|
| K-means | 4 | 0.409 | 1 | 1,928 |
| Ward | 4 | 0.446 | 1 | 2,134 |
| K-means | 5 | 0.291 | 1 | 1,343 |
| Ward | 5 | 0.436 | 1 | 2,134 |
| K-means | 6 | 0.298 | 1 | 1,333 |
| Ward | 6 | 0.211 | 1 | 1,211 |

Of these alternatives, Ward with four clusters has the highest silhouette score (0.446). The adjusted Rand index between standardized K-means and Ward at k = 4 is 0.666, showing partial agreement. These measures are useful for comparing solutions, but do not establish that the clusters are the best geographical or agricultural classification. The cluster profiles and parish identifiers should also be considered.

Full results and plots: [031-cluster-example.ipynb](031-cluster-example.ipynb).

## 2. Dimensionality reduction

The second notebook applies PCA to the same standardized variables. The first two components retain 71.55% of the original variance. The lecturer's Isolation Forest example, with contamination set to 10%, identifies 286 potentially unusual observations, leaving 2,572 parishes. After filtering, two components retain 65.32% of the variance in the retained dataset.

Seven components are needed to retain at least 90% of variance in the filtered dataset. Two components are nevertheless useful for visualization and exploratory clustering, although they discard some information.

Repeating the clustering with four clusters on the two PCA scores gives:

- K-means cluster sizes: 0: 1,116, 1: 202, 2: 399, 3: 855.
- Ward cluster sizes: 0: 1,491, 1: 409, 2: 588, 3: 84.

The adjusted Rand index is 0.387, showing that the two methods do not produce identical groups.

### Parameter experiments

I varied the Isolation Forest contamination parameter and the number of components, keeping k = 4.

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

With 10% filtering, K-means on two components has a silhouette of 0.460, compared with 0.327 for Ward in the same PCA space. With three components, more variance is retained (74.06%) but the K-means silhouette falls to 0.391. The choice of components therefore involves a trade-off between representation of the original information and separation in the reduced space. Scores calculated in different feature spaces or on different filtered samples cannot establish that one solution is universally better. The flagged parishes may represent genuine agricultural differences.

Full results and plots: [032-pca-example.ipynb](032-pca-example.ipynb).

## 3. Conclusion

This exercise shows how unsupervised learning can identify patterns without predefined classes. K-means and Ward group parishes differently, while PCA provides a more compact representation of the variables. Standardization, the treatment of extreme observations, the number of clusters and the number of components all influence the results. From a geographical perspective, cluster membership and the original indicators could subsequently be linked to parish boundaries in a GIS to explore spatial patterns; that mapping is outside the scope of this exercise.

## Source and reproducibility

- [Lecturer's exercise instructions](https://github.com/isa-ulisboa/greends-fads-exercises/blob/main/fads_ex_09_unsupervised_learning.md)
- [Original notebooks and census data](https://github.com/isa-ulisboa/greends-fads-jupyter/tree/main/example03-cluster), source commit 118c6a4687b5eb32af86e81a2c8532db3484b9fa.
- Dataset: `raw-data/data_agric_census_freg.csv`.

The notebooks retain the lecturer's workflow, with the missing plot cells completed, a fixed random seed, explicit K-means initializations and additional parameter comparisons. The full-variable scatterplot matrix uses a random sample of 700 records only for visualization; all mainland observations are used in the clustering. Both notebooks contain executed outputs.
