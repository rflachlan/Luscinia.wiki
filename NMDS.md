Luscinia carries out a **non-metric multidimensional scaling** ordination of the dissimilarity matrix in order to convert the matrix to Euclidean dimensions. Because of the nature of the time-warping comparisons, the dissimilarity matrix typically doesn't obey the triangle inequality rule, necessitating the "non-metric" scaling. This transformation into Euclidean space is often essential for other statistical analyses, and the MDS may be calculated whether or not you selected the **Nonmetric MDS** option in the [Statistics](Statistics) window.

The only parameter for the NMDS is the number of dimensions you wish to calculate. If you select a number larger than the number of data points, Luscinia will automatically select a number one smaller than the number of dimensions instead.

The output for the NMDS looks like this:

![NMDS syll](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/MDSPlotSyll.png)

Each sound unit being analysed is presented as a point in a scatter plot. Since the NMDS typically produces more than 2 dimensions, users can select which dimensions are displayed using the **X-dimension** and **Y-dimension** drop-downs in the control panel, at the left. The orientation of the axes can also be flipped (for aesthetic reasons), using the **Flip X-axis** and **Flip Y-axis** buttons.

Several details of the NMDS analysis are presented in a text box at the top of the window. These comprise:

* The total percentage of variation explained by all the dimensions produced. In an NMDS, this may not asymptote to 100.
* The percentage explained by the first two dimensions. Luscinia orders the NMDS dimensions by their variances.
* The number of dimensions required to explain 80% and 90% of variance
* The Kruskal stress. Values <0.1 are typically regarded as 'good'.

The first three of these are based on the fact that after the NMDS is carried out, Luscinia then carries out a PCA analysis on the output to re-organise the dimensions according to their variance.

Points in the NMDS plot can be labelled in several ways:

* Individual: units belonging to different individuals are given different symbols.
* Population: units belonging to different populations are given different symbols.
* Position: units are given different colours according to their position within a song (see example above).
* Time: units are given different colours according to their time of recording.
* Clustering: units are given different symbols and colours according to which k-medoids, SNN density, or syntactical cluster they belong to. For k-medoids and syntactical clusterings, users can also select the number of clusters, k, to display.

The NMDS plot is interactive. If the user clicks on a point, a spectrogram sketch is displayed to the right of the window. If the user clicks and drags to select multiple points, their spectrogram sketches are all displayed. If the **Link within songs** option is selected, Luscinia will draw black lines between all units within the songs that the selected units belong to. In the example above, four syllables were selected to the left of the screen. Three of these belonged to very similar songs, in which all of the syllables were similar - this is illustrated by the similarity of the trajectory of the black lines. 

**Clear selection** clears currently selected units.

**Select all within class** selects all units that belong to the same cluster as the selected unit.

**Connect within songs** draws lines between adjacent units within all songs in the display.

**Show grid lines** shows (or hides) grid lines in the NMDS plot

**Alpha** varies the alpha channel of the colours of the plot. This can be used to reveal density more clearly when there are a large number of overlapping points.

**Icon size** varies the size of the icons for the points.

**Line width** varies the width of the line drawn between song units when **Connect within songs** is selected.

Another example of the output is shown below, this time using comparisons between Songs and with Individuals selected:

![NMDS song](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/MDSPlotSong.png)

