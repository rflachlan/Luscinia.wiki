**K-medoids** contains an implementation of the Partitioning-Around-Medoids k-medoids clustering algorithm. Data points are clustered on the basis of their dissimilarities into a predetermined range of k clusters.

In this algorithm, individual data-points in the data-set are chosen as cluster centroids, and the algorithm attempts to find the set of cluster centroids that minimises the overall distance to the nearest centroid.

This algorithm is computationally demanding and may take some time to complete.

Several options are available to the user, via the **options** button in the [Statistics](Statistics) page:

* Maximum k-medoids clusters: the maximum value of k for which clusters are computed
* Minimum k-medoids clusters: the minimum value of k for which clusters are computed
* Number of reseeds: the number of times the algorithm is reseeded with randomly chosen initial centroids and the algorithm re-run.
* Number of simulations: the number of times simulated data is clustered, in order to adjust Silhouette Index values of cluster validity.

Output data are displayed in several ways: 

* Global Silhouette Indices for the different values of k are displayed in the Summary text box. Higher values of the Global Silhouette Index indicate greater separation between clusters and/or cohesion within clusters, and may indicate a natural clustering solution.
* In the [MDS display](NMDS), K-Medoids clustering solutions can be visualised graphically:

![K-Medoids chart](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/KMedoidsMDS.png)

In the **MDS display**, you can select K-Medoids (if you have earlier selected K-Medoids as a type of analysis in the **Statistics** window) from the **Labels for...** drop-down list. You can then select the number of clusters to display, k, from the **Number of clusters:** drop-down. Finally, if you have selected one unit to display its spectrogram sketch, you can also view all other members of the same cluster by clicking on the **Select all within class** button.