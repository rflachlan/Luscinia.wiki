This option calculates a hierarchical clustering and displays a dendrogram of the input data.

In the [Statistics](Statistics) screen, the user can select one of five different algorithms to calculate the hierarchical clustering: UPGMA (average link), Ward's Method, Flexible Beta (beta=-0.25), Complete link, and Single link.

Luscinia produces a dendrogram view of the clustering:

![Dendrogram view](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/DendrogramScreen2.png)

In this view, the dendrogram is displayed in the main window (you may need to scroll to view every tip). The dendrogram is interactive. If one clicks on the tree, the nearest node is highlighted, and spectrogram sketches of the selected units are displayed to the right of the window.

At the top of the window are a range of controls. The first three of these (from the left) allow the user to zoom in and out of the dendrogram (equivalent to cutting the tree at different depths) in different ways:
* A slider, which can be quickly moved to a particular depth.
* The number of branches displayed. By entering a number in this box, the user can zoom to the cut tree showing that number of branches.
* The depth of the cut. By entering a number here, the user can zoom to that particular depth in the tree.

Next is the "Branch label" drop down box. This allows users to colour-label branches according to various criteria (position within a song; song, individual, population and species identity). Finally, there are four check-boxes, with which users can control how the name for the tip label is displayed.

Beneath these controls is a graph that shows various indices of clustering validity. These can help inform the user about where natural groups might exist in the data. The red line represents the **global silhouette index** (Rousseeuw, 1987) at that point in the tree - scaled from 0 to 1. 0 represents evenly distributed data; 1 represents data that has no variation within clusters and high variation between clusters (i.e. perfectly clustered). A peak in the Silhouette index represents a point at which the data may fall into natural clusters.

Luscinia's implementation of the Silhouette index includes an adjustment for what one might expect with randomly sampled data. In this case, 25 simulated trees are calculated, their Silhouette indices calculated, and the mean subtracted from the empirical estimate. 

The blue line represents a crude attempt to estimate a p-value for a Silhouette index, using the above simulated data-sets. Low values represent high significance - these should be used as a indicative tool rather than a definitive measure of significance!

The green line represents the mean within-cluster dissimilarity. A sudden drop in this parameter may reflect a point at which natural clusters are formed.

If one clicks within the cluster validation panel, a dotted line indicates where that point corresponds to in the tree. 

