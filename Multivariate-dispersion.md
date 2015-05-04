**Multivariate dispersion** tests the hypothesis that different groups in the data (species, populations, individuals) differ in the variability of their vocalisations. 

The method used to carry out this analysis is that developed by M.J. Anderson (2006, Biometrics, 62:245-253): first a metric MDS scaling of the data is carried out; second the spatial median for each group is calculated, across the MDS dimensions; third, the dissimilarity between each data point and its groups spatial median is calculated; fourth Levene's F-statistic is calculated for comparisons between groups. Finally, the significance of differences between groups is calculated by permuting units between groups and recalculating the Levene's F-statistic.

Users can set two options for the multivariate dispersion tests, using the **Options** button in the [Statistics](Statistics) page:
* Number of permutations (a high number of permutations, >=10,000 is recommended for reliable p-value calculation)
* Level to analyse: Species, Population or Individual.

Several statistics are reported by Luscinia: 
* A table showing the mean distance to the spatial median within and between groups.
* The Levene's F-statistic for differences between groups.
* A p-value for differences between groups.