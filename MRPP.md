**MRPP** (Multivariate Response Permutation Procedure) tests for differences in the means between groups, based on dissimilarity matrices. In this context, it allows for tests between the means of different groups within an analysis (species, populations, individuals).

There are several user options for the analysis:

* The number of permutations. MRPP works by permuting units randomly between groups. To generate a reliable p-value and an estimate of the difference between groups, a large number of permutations is required.
* The level to compare - Species, Populations, or Individuals.
* Weighting Method. The statistic is weighted for each group, and several alternative options have been proposed for how to do so: 1) The number of members in each group, n; 2) n-1; 3) n(n-1) . The first of these is perhaps most generally used.

The output of the analysis is displayed in the Display Summaries text pane, and contains several different pieces of information:

* The empirical and predicted delta (a measure of within-group variation). The predicted delta is calculated as the means of the permuted data. If the empirical delta is much smaller than the predicted delta, this suggests that there are significant differences between the groups.
* The p-value
* The a-value - a measure of effect size, and calculated as 1-de/dp, where de is the empirical delta, and dp the predicted delta.