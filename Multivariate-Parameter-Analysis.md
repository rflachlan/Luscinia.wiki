![Parameter analysis](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/MultivariateParameterComp.png)

**Multivariate parameter analysis** allows users to compare **Elements**, **Syllables**, and **Songs** using summary statistics (**mean**, **start**, **maximum** etc) of the **Acoustic features** that are measured in Luscinia (see [Parameters](Parameters) for more details).

By choosing **Comparison by parameter** from the **Comparison type** panel (see [Analysis](Analysis)), the user arrives at the screen shown above.

The parameters are laid out in a table, with columns representing the type of statistic and rows the acoustic feature. In addition, **Time** and **Gap between elements** are also provided. Together, this provides up to 114 different parameters for each **Element**.

To compare these parameters, Luscinia first standardises them by the sample standard deviation. Then, the Euclidean distance is calculated between each pair of **Elements** across the different parameters that were selected. This generates a dissimilarity matrix, which is then ordinated using Principal Coordinates Analysis.

Luscinia provides three further options to fine tune the analysis:   
1.  **Normalize per row**. If this option is selected, Luscinia will weight each of the acoustic features equally. For example, if 5 **Peak frequency** parameters were selected, they will each be weighted at 0.2, and if **Time** is selected, that will be weighted at 1. In this way "**Peak frequency**" and "**Time**" will play approximately equal roles in the overall comparison.   
2.  **Log-transform Frequencies**. Frequencies are generally thought to be perceived on an approximately logarithmic scale. Selecting this option log-transforms frequencies before analysis.   
3.  **Log-transform Time**. Time is also thought to be (at least sometimes) perceived on an approximately logarithmic scale. Selecting this option log-transforms the length of the Elements before analysis.


