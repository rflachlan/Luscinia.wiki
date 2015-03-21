Running analyses in Luscinia begins with launching the **Analysis Window** from the [Database Window](Database-window), using the **Analysis** button.  Analyses are carried out in a ‘wizard’-style interface, where you are guided from one step to the next. Your progress is shown by the presence of tabs at the top of the window. The **Next step** button moves you to the next step of analysis.

![Analysis Window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/AddingSoundsForAnalysis.png)

The first window in the sequence is shown above. It has two components. On the right is a view of the database (similar to that found in the [Database Window](Database-window)), which you use to select sounds that you wish to analyze. On the left is the **Comparison scheme** panel. This shows what sounds you have selected to analyze. There are two types of comparison schemes. [Simple schemes](Simple-schemes) involve one list of sounds, all of which get treated in the same way. Simple schemes are suitable for most general-purpose use. [Complex schemes](Complex-schemes) provide a more flexible design for which sound gets compared with which. Complex schemes are suitable for experimental designs, like tutor-tutee experiments in which, out of the list of all songs, only certain comparisons are of interest. Complex schemes have a narrower range of post-comparison analysis options available for them, however.

When a comparison scheme has been selected, and **Next step** clicked, the following window appears (after the selected measurements have been loaded from the database):

￼![Analysis types](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/AnalysisType.png)

This window provides the different types of analysis found in Luscinia. These comprise:   
1. Computational comparison using Dynamic Time Warping   
2. Computational comparison by Multivariate parametric methods   
3. Comparison by visual inspection: Human comparison of sounds based on inspection of spectrograms (or sounds)    
4. Exporting measures to a spreadsheet.