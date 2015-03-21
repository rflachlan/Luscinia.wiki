The **Sound Editor Mode** is a simplified version of the [Spectrogram Window](Spectrograms), in which the user can process raw recordings and select **Songs** to be stored in the database.

Users mark songs that they want to add to the database. Then, when they click the **Save to Database** button, Luscinia will copy the marked regions of the audio file, and make each one a separate **Song** in the database. The **Sound Editor Mode** can only be used when a particular **Individual** is selected in the [Database Window](Database-Window). The newly created **Songs** are assigned to the selected **Individual**.

Most of the controls are similar to the [Spectrogram Window](Spectrograms), except:   
1.  The [Parameters](Parameters) panel and much of the [Measurements](Measurements) panel are missing. In this mode, all the user does is mark songs, not measure them.   
2.  Only one mode of marking (similar to **Syllable** marking in the [Spectrogram Window](Spectrograms)) is enabled. At the moment, this is manual only, although future releases of Luscinia will employ automatic detection algorithms.   

Users can add song metadata to the recording via the [Records](Records) panel. These metadata will be added to each of the generated **Songs**. The time and date of the recording are initially taken from the modification date of the sound file. When the **Songs** are created, their time and date depends on their position within the recording. If you are using recordings directly from a solid-state recorder (for example), which is correctly set up, the songs should automatically be assigned the correct time and date.


