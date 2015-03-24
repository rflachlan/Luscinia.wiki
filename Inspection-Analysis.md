Although computational techniques for sound comparison (such as the [Dynamic Time Warping](Dynamic-Time-Warping-Analysis) in Luscinia) are growing ever more sophisticated and powerful, there are often good reasons to investigate human perception of either spectrograms or sounds. Luscinia provides a way to set-up comparisons using either Visual or Auditory Inspection, using its database-oriented nature to keep the responses of multiple participants organised.

This option is started by choosing the "Comparisons by Inspection" radio button in the [Comparison type](Analysis) panel. After this, the user is first presented with a choice to either **Carry out analysis** or to **Analyze saved results** (which downloads the results to a spreadsheet format).

![Inspect2](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/InspectParam2.png)

After this point, the process diverges, depending on whether the underlying comparison is a [Simple Scheme](Simple-Schemes) or a [Complex Scheme](Complex-Schemes).

## Simple Comparison by Inspection

In this case, an unstructured set of Songs is selected, and in the Inspection, the task of the observer is simply to categorise them. For example, bird songs might be organised into "song types", or anuran calls might be organised by species.

![Simple Inspection](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SimpleInspect.png)

When comparison is begun, pairs of **Spectrograms** are displayed on the screen. At the top are various controls for the appearance of the spectrograms (on the right), and for the process of categorisation (on the left).

The **Top Spectrogram** represents the Sounds that have already been categorised (the first spectrogram in the list is automatically placed there). As comparison proceeds, the user can cycle through the already categorised Sounds by clicking on the **Spectrograms don't match, Next** button. This displays in turn exemplars from the various categories in the top spectrogram slot.

The **Bottom Spectrogram** represents the new Sound for which the user is attempting to find a match. It stays in place until the user either finds a match with a previously categorised Sound, or decides that there is no match in the set of previously inspected Sounds, and adds a new category. Then a new, uninspected Spectrogram is loaded into the bottom spectrogram slot.   
If the user finds a match, she can click on either the **Spectrograms match, 1 better** or **Spectrograms match, 2 better** buttons. In both cases, the bottom spectrogram is added to the same category as the top one. In the latter case, the bottom spectrogram replaces the top one and serves as the new exemplar for the category. In the former case, the top spectrogram remains as the exemplar for the category.   
If the user doesn't find a match, she can click on the "Spectrograms don't match, New Type" button. In this case, the Bottom spectrogram becomes the first member and exemplar of a new category.

There are also controls for playing back sounds of the two Sounds, at various speeds, which may augment or replace comparison based on visual inspection of spectrograms.

##Complex Comparison by Inspection

In this case, the experimenter has previously set up a structured [Complex Comparison Scheme](Complex-Schemes). In this case, only certain combinations of Sounds are compared (e.g. tutors with tutees in a song-learning experiment). The user's task is to assess the similarity between just the selected pairs of Sounds or their components on a quantitative scale.

This option offers considerably more flexibility than the **Simple Comparison** and has a set of options to choose from before beginning comparison (obviously this should not vary within an experiment!). 

![Inspect1](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/InspectParam1.png)

In this panel, the experimenter can select:   
**Randomize order** which
