![Simple analysis](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/AddingSoundsForAnalysis.png)

The default type of analysis, which appears when you click **Analysis** in the [Database window](Database-window) is a **Simple Analysis Scheme**. In this scheme, a list of songs are loaded, and each elements in each song is compared with each other.

On the right-hand side of the window is a panel containing a view of the database you are logged-in to. This is very much the same as the view found in the Database window: it displays individuals, and hierarchically arranged under them, the sounds that have been recorded form them. You can expand and collapse the tree using the Expand Tree button to the right of the panel. Analyses are started by selecting sounds from this view.

On the left-hand side of the window is a different panel, initially containing an empty list. This is a view of Luscinia's "comparison schemes". A simple comparison scheme is one list of sounds, and the scheme tells Luscinia to compare every member of the list with every other member.

To add a sound to a simple scheme, first select it in the database. Then click **Add Sound**. You can add multiple sounds simultaneously by using the SHIFT or CONTROL/CMD keys to select multiple items from the database.

To remove a sound from a simple scheme, select it in the scheme list, and click **Remove Sound**. Again, multiple items can be selected and removed.

When you have created a scheme, you can click **Save Comparison to Database** to save the scheme. This stores a record of what you compared, and allows you to repeat the same analysis at a later point in time, without having to select the sounds from the database again.

To load a saved comparison from the database, use the drop-down list under **Load Scheme From Database**.  To remove a saved comparison scheme from the database, use **Delete Scheme From Database**.

Three radio buttons provide options for how syllabic structure is organised in the analysis:   
**Select One Syllable Per Phrase** selects one representative syllable for each phrase within a song (a phrase occurs when a syllable is repeated several times). To pick a representative syllable, Luscinia runs a simple DTW analysis, and selects the syllable that has the lowest mean dissimilarity to all other syllables within the phrase.

**Make Each Element A Phrase** overrides any syllable structure that you have marked in the songs and treats each element as a separate syllable. This new syllable organisation is not saved in the database, it just influences the particular analysis underway.

**Segment syllables by threshold** also overrides any marked syllable structure, but this time prompts you to enter a threshold (in ms). Luscinia will then re-segment the song into syllables: any inter-element gaps larger than the threshold become syllable boundaries.
