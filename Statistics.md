After carrying out either a [Time-Warping Comparison](Time-Warping-Analysis) or a [Multivariate Parametric Comparison](Multivariate-Parameter-Analysis), Luscinia generates a **Dissimilarity Matrix** between either pairs of **Elements**, or (if **Stitch Syllables** had been selected in **Time-warping analysis**) pairs of **Syllables**. These dissimilarity matrices contain values representing the dissimilarity between each pair of **Elements** or **Syllables** in the data-set, and are the basis for further analysis. On the *Statistics Options** screen, you can choose which types of analysis to carry out.

![Statistics Options](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/StatisticsOptions2.png)

In the top-left is a box containing a list of different types of analysis:

**[Distance matrix](Distance-matrix)** simply plots the matrix of dissimilarity scores

**[Distance distribution](Distance-Distribution)** plots the frequency distribution of dissimilarity scores

**[Dendrogram](Dendrogram)** carries out hierarchical clustering of the dissimilarity scores, and plots the outcome as a dendrogram.

**[Non-metric MDS](Non-metric-MDS)** carries out Non-metric multidimensional scaling of the dissimilarity matrix, ordinating it into a Euclidean space.

**[Geographic analysis](Geographic-Analysis)** analyses patterns of sharing between individuals at different distances (this requires that locations have been entered into the metadata for each individual in the analysis)

**[Hopkins Statistic](Hopkins-Statistic)** calculates the Hopkins Statistic of clustering tendency.

**[Multivariate Dispersion](Multivariate-Dispersion)** calculates the Anderson statistic of variation in multivariate dispersion between populations.

**[Distance/Nearest Neighbour](Distance-Nearest-Neighbour)**  calculates a variety of statistics about nearest-neighbour distances in the dataset

**[K-Medoids Clustering](K-Medoids-Clustering)** carries out a Partioning Around Medoids (PAM) K-Medoids clustering of the dissimilarities.

**[SNN Density Clustering](SNN-Density-Clustering)** carries out a Shared Near Neighbour Density Clustering algorithm based on the dissimilarities.

**[Syntactical Clustering](Syntactical-Clustering)** clusters data points based on a combination of their similarity, and their syntactical congruence (the algorithm attempts to maximise the entropy-based redundancy of the data-set).

In the top-right is a list of the different levels over which analyses can be carried out. Not all options are available for all analyses (e.g. **Syntactical clustering** only applies to **Elements** or **Syllables**), and the **Element** level of analysis will not be selectable if the Time-warping analysis employed the **Stitch syllables** option. **Elements**, **Syllables**, **Songs** and **Individuals** are described elsewhere. A **Syllable transition** is defined as a pair of neighbouring syllables (phrases) within a song. Analysing songs at the Syllable transition level can therefore reveal details about the syntactical structure of songs.

In the bottom half of the window, there are a range of options and parameter settings for these different analyses. _In the future, these are likely to be wrapped up in to a tidier UI._

**Compress element distance** compresses **Element** dissimilarities within phrases. That is, dissimilarities are averaged among each of the elements within a syllable over each occurrence of that element within the phrase.

**Use DTW to compress songs** uses a dynamic time warping approach to align syllables within songs to calculate an overall song dissimilarity score. The alternative is to find the best match in song B for each unit in song A.

**Use syllable transitions for song distance** uses transition dissimilarity scores to calculate overall song dissimilarities. The alternative is to use syllable dissimilarity scores.

**Cycle at end of song** for some species, the beginnings and ends of song motifs are not clearly delineated, and provide little information. In such cases, it may be desirable to examine all possible alignments of two songs. If this option is selected, Luscinia will consider each syllable of one song as the start point, and attempt to align with the other song. The alternative is to only consider the sequence of syllables as it was produced. 

**Population comparison** enables various Population level comparisons in song structure.

**Number of dimensions for NMDS** NMDS ordinates the dissimilarity matrix into a predetermined number of Euclidean dimensions. You can set the number of dimensions here. If the number is equal or greater than the number of data points, n, Luscinia will only consider up to n-1 dimensions.

**Maximum and Minimum K-Medoid Clusters** K-medoid clustering, like K-means, requires the user to set a predefined range of the number of clusters (k) to consider. Here you can set a range of values (inclusive).

**SNN k, MinPts, EPS** sets the parameters for the SNN analysis. Up to k clusters are considered. All points with an SNN density greater than MinPts are considered core points. All non-core points that are not within a radius of EPS of a core point are discarded (regarded as noise points).

**Maximum K syntax clusters** gives the number of clusters considered in the Syntactical clustering algorithm (e.g. if 20, all solutions from 2 to 20 clusters inclusive are considered).

**Syntax methods** Markov chain and/or Match length (Suzuki et al. 2008 JASA) entropy measures can be calcualted.

**Dendrogram method** Luscinia implements a range of different agglomerative clustering methods: UPGMA (average-linkage), Ward's method, Complete and Single linkage and flexible Beta (-0.25). 

**Song dist. upper and lower lim. (%)**. In calculating song dissimilarity scores, these parameters are used to add limits to syllable/transition dissimilarities. They are based on the distribution of syllable/transition dissimilarities. If for example, these limits are set to 20 and 5, respectively, all syllable/transition dissimilarities greater than the 20%ile of the syllable dissimilarity distribution are set to the same value, and all dissimilarities less than the 5%ile are set to the same value. This is a reasonable thing to do if you are mostly interested in "how many syllables do two songs have in common".  