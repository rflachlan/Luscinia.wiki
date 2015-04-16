The **Distance Matrix** view provides a simple view of the triangular dissimilarity matrix that results from a [Time-Warping Analysis](time-warping-analysis) or a [Multivariate Parameter Analysis](Multivariate-Parameter-Analysis).

![Distance matrix](https://github.com/rflachlan/Luscinia/blob/master/Luscinia/images/SongMatrix.png)

In this view, each cell represents the comparison of two units (here, **Songs**). Dark cells represent low dissimilarity, light cells high dissimilarity. Along the diagonal are the results of comparing units with themselves; these should always be black.

The Dissimilarity matrix, in common with other statistics outputs, is interactive. If you click on a cell in the matrix, a spectrogram sketch is produced to the right of the window. That sketch is also interactive: click on it, and it opens a full **[Spectrogram window](Spectrograms)**.

As with other statistics outputs, there are options for both saving the image of the matrix (**Save Image**), and for exporting its contents to spreadsheet format (**Export Data**).