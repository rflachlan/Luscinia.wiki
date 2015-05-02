![Geographic Analysis](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/GeographicComparison.png)

A common topic of study in bioacoustics is how signals vary over geographic distance. Luscinia allows recordings from different populations to be compared (see xxx), but in the **Geographic Analysis** option, a more fine-scaled approach is provided.

In the **[Individual details](Individual-details)** window, users can provide metadata about individuals in the database, which includes their location as a latitude and longitude. **Geographic Analysis** uses this information to examine how the similarity of individuals' repertoires varies with the distance between them.

The geographic distance between individuals is calculated using the Haversin approach (finding the closest great-circle) distance between them. The algorithm ranks each pair of individuals by their geographical distance and divides this list into a number of evenly sized groups. This is, by default, 20, but the user can manually select the number of **distance categories**.

Repertoire similarity is currently calculated using the Jaccard Index only: the proportion of the common pool of unit types sung by the two individuals that are shared between them. This requires units to be categorised into types. To do this, **Geographic Analysis** relies on the output of a **[hierarchical clustering](Dendrogram)** (and if the user doesn't select **Dendrogram**, **Geographic Analysis** will call this anyway). 

By default, the hierarchical clustering solution with the highest Silhouette Index will be selected to provide the overall number of categories. But the user can also select the **Number of categories** manually. The algorithm will then calculate the Jaccard Index between individuals on the basis of this categorization.

The analysis plots the mean Jaccard Index for each of the distance categories, plus an estimate of the 95% confidence interval around the mean. This is calculated by a delete-half jackknife method, recalculating the mean Jaccard Index 10000 times, having removed a randomly selected half of the individuals each time.

