The **Distance/Nearest-neighbour functions** option calculates summary statistics about the distribution of dissimilarities in the dissimilarity matrix:

1. Density: Luscinia calculates the proportion of points that are within a certain distance of each other point. 
2. Nearest-neighbour distances: Luscinia calculates the mean k-nearest-neighbour distance for each point in the dataset.

The user can choose the number of points, n, to be calculated. In the case of Density, the algorithm first calculates the proportion of points within a distance of x, where x is the mean dissimilarity in the dataset. Then it calculates the same for x/2, x/3 ... x/n.

In the case of k-nearest-neighbour distances, the mean k-nearest-neighbour distance is calculated for k =1, 2... n

