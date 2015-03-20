In this document, I am going to provide a step-by-step guide to using Luscinia, from making a database, adding data (song recordings) to it, measuring and finally analyzing these songs.

# Prerequisites

Luscinia (and Java) should be [installed](Installation) on your system.

# 1. Making A New Database.

Start Luscinia; you should see the [start-up window](Start-up-Window). Click on the **+** button to make a new database. A dialog box will guide you to choose a location for your new database. Enter a name for the database in the text box:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/MakingANewDatabase.png)

# 2. Log-in To Your New Database.

The new database should now be found under the **Database location** drop-down list. Select it, and click **Log In**. The default password for local databases should already be entered. If not, the default password is "SA" and the password is blank. For more on Local and Networked databases see [Start up Window](Start-up-Window).

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/LogInToNewDB.png)

# 3. Organising Your New Database.

Your database is blank to begin with:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/NewDatabaseView.png)

The first step is to add an **Individual** to your database. Individuals are the fundamental component of Luscinia databases; each Individual can have any number of different **Songs** ("Songs" is just their name; they could equally well be "Calls" or "Utterances"), and each Individual and Song has a range of different metadata and/or measurements associated with it. To add an individual, click once on the database icon, and then click on **Add Individual**. You can then add a range of metadata to the Individual, such as species, population, and recording details.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/AddingANewIndividualToTheDB.png)

For more on the database window, see [here](Database-window).

# 4. Processing A New Recording.

For our purposes here, a "Recording" is an audio file that contains one or more songs (or calls, utterances etc). Processing a Recording involves finding the songs within it, and copying them out into the database, where they "belong" to one particular Individual. Here, we will open up a recording of a juvenile chaffinch. First, click on the Individual from which the Recording was made, and then click on **Add Recording**:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/OpeningARecording1.png)

The recording was a stereo recording, but we only want the Left channel. Luscinia will prompt you to choose different ways to process stereo files:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/ChoosingTheStereoChannel.png)

After we have done this, Luscinia will open an [Editor Spectrogram](Editor-Spectrogram) . This is a spectrogram view of the song that you can move around in, and select out individual Songs that you want to add to your database. 

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SpectrogramView.png)

At the bottom is the **Navigation Panel**, a view of the whole sound. By clicking in the panel, clicking-and-dragging, or using the buttons to the left, you can navigate around the sound.   
In the middle is the **Main Spectrogram** panel, giving you a close-up view of the selected part of the sound.   
At the top is the **Controls Panel**, which gives you options to play, save, set parameters and measure the sound.

For more on the Spectrogram Window, see [here](Spectrograms).

In the example above, I have begun highlighting one song. I clicked once to the left of the song (before it started), and then moved my mouse to the right. As I did so, Luscinia highlighted in pink the selected part of the song. Once the whole of the song is covered, I clicked again. Luscinia then marked this region of the spectrogram as a new Song:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/HighlightedSong.png)
 
I then worked my way through the whole recording, marking each of the songs that I wished to add to the database:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/HighlightedAllSongs.png)

At this point, I clicked on the **Save to Database** button (In the **Controls** tab of the **Control Panel**). At this point, Luscinia copied the marked sections of the sound file, and put them in the database.

A key point here is that a Luscinia database contains the sound data itself; metadata about sounds and individuals; and measurements of the sound - all kept together in the same place.

After clicking the **Save to Database** button, Luscinia returns to the **Database Window**. Now we can see that within our **Individual**, there are six separate songs. We can add metadata to each of these (see [Song details](Song-details) for more information):

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/AddingSongMetaData.png)

# 5. Measuring A Song

Now we have songs in our database, we can begin measuring them. To do so, we first click on the **Make Sonogram** button. This opens a new, more complex [Spectrogram window](Spectrograms). It gives you a wide range of options for setting up the appearance of the spectrogram, including field-recording specific features such as dereverberation (see [here](Settings). The window looks like this:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/MeasuringAnElement.png)

The most basic unit of a song is called an [Element](Components-of-Luscinia-Databases). Although you can stretch this definition somewhat depending on your study system, the general idea is that an Element is a "vocal gesture", or an unbroken stretch of signal. To measure an Element, click within the spectrogram and move your cursor over the Element that you wish to measure. This process is underway in the image above. The idea is to cover the image with a red 'blob', and then click again. If you have a good recording you can do this very roughly and quickly, and cover several elements at once, and Luscinia will automatically parse the elements for you (See [Measurements](Measurements) for ways to customise the 'brush' and measurement methods for this process). In this case, we have a less-than-perfect recording of a fairly quiet song, and we have to be more careful in isolating the song from the background, so I have more carefully traced around the element with a fine brush.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/ElementMeasured.png)

When all the Element is covered, click again, and Luscinia will search for the signal within the blob, and measure it (see [Measurements](Measurements) for more details). The resulting 'green blob' indicates which part of the spectrogram is treated as a signal. Within this, Luscinia measures contours of 15 different acoustic parameters - measuring at each time slice of the spectrogram (see [Parameters](Parameters)). All of this information is stored in the database when you save your song.

In many species, elements are structured hierarchically within a larger vocalization. Luscinia treats each "Song" unit as one such unit. But there may also be intermediate units, sometimes called "syllables" or "phrases". In Luscinia, functional groups of elements are called **Syllables**. In some species, Syllables are denoted because they are repeated several times in a row within the Song. In such cases, Luscinia also recognises a higher hierarchical level, equivalent to phrases. 

Denoting how Elements are hierarchically organised within a Song is a key part of song measurement, because this informs how Luscinia goes on to treat the song during analysis.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/MeasuringSyllables.png)

By switching to syllable **Mode** within the [Measurements](Measurements) tab of the **Control Panel** allows you to mark syllables. Luscinia can also attempt to automatically infer syllables for you, but here I have done it manually again. Again, I click and the move the mouse to cover a syllable, click again, and the syllable is measured. A red line above the spectrogram denotes the syllable.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SyllableMeasured.png)

When all Elements and Syllables are marked and measured, go to the [Controls](Controls) tab of the **Control Panel** and click on the **Save to database** button

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/AllMeasuredSave.png)

Now all of your measurements are saved in the database. This is indicated in the **Database Window** in the Song Information panel: the syllables and elements are there. You can also add metadata about the song at this stage:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SongDataUpdated.png)

# 6. Analysing A Database

When you have measured a set of songs from a number of individuals, you will probably want to analyse your measurements. I have constructed, for example, a large database of chaffinch (_Fringilla coelebs_) songs from >700 individuals. Here I am going to describe an analysis of one population of chaffinches, consisting of the repertoires of 60 territorial males.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/WholeDBMeasured.png)

To start an Analysis, click on the **Analyze** button within the **Database window**.

## 1. Selecting Songs To Analyse

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/AddingSoundsForAnalysis.png)

Clicking the **Analyze** button will open an Analysis window. The first step of an analysis is to select a set of songs to analyse. On the right, there is a view of the database Individuals and Songs. Highlight songs you wish to analyse (using the shift-click method to highlight a range of contiguous songs within the databse), and then click **Add Sound** to add them to the list on the left-hand side of the window. Then click on **Next Step** to continue.

## 2. Choosing An Analysis Type.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/AnalysisType.png)

Luscinia provides a wide range of different types of analyses, including exporting acoustic measurements to a spreadsheet, setting up a visual comparison framework and multivariate comparison of songs. The most powerful and best-supported method, however, is its implementation of the Dynamic Time Warping algorithm - a method to align and compare time series. Again, click on **Next Step** to continue.

## 3. Setting DTW Parameters

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/DTWSettings.png)

The dynamic time warping implementation is flexible with a wide range of options. The most critical point is that you can choose which parameters you wish to analyse based on your knowledge of your system. The parameters shown in this image have been shown to work particularly well for chaffinches and other species without much harmonic complexity. Again, click on **Next Step** to continue. This will start the DTW analysis, which may take a few seconds to several hours depending on your sample size and computer (on my laptop, this analysis of 872 syllables took around 7 secs). The output of this analysis is a dissimilarity matrix, containing the measured dissimilarity, according to the DTW, between each pair of syllables in the dataset (nearly 400,000 comparisons).

## 4. Choosing Statistical Analyses

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/StatisticsOptions.png)

Luscinia offers a wide range of different statistical analyses, from syntactical analysis to k-medoids cluster analysis. Analyses can also be carried out at different levels, from Elements to Songs. Again, click on **Next Step** to continue. This will start the various analyses, which tend to take somewhat longer to run than the DTW comparison (around 35 secs in this case).

## 5. Dissimilarity Matrix Display
 
![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SyllableMatrix.png)

The simplest output is simply a plot of the dissimilarity matrix. Each cell in this graph represents a syllable-syllable DTW comparison. White represents dissimilar syllables, and black similar syllables. Note how the diagonal is all black: these represent self-comparisons. You can click on individual cells to see a sketch of the syllable spectrogram to the right. Also note the options to **Save Image** and **Export Data** at the top of the window. These allow you to save the image to an image file for presentations, and to export the data within the matrix to a spreadsheet format respectively. These two options are present for all analysis options.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SongMatrix.png)

We can't see very much detail in the syllable dissimilarity matrix because there are too many syllables! We can see a little more structure in the song dissimilarity matrix. Here, we can see possible cases of song sharing between different songs.

## 6. Multidimensional Scaling

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SyllableMDS.png)

Luscinia carries out a non-metric multidimensional scaling analysis of the dissimilarity matrix in order to ordinate the syllables into a Euclidean space, which can then be plotted. In this space, nearby points are more similar in structure. Points can be labeled in different ways, such as (as shown here) their position within the song. By clicking on individual points in the MDS plot, an example spectrogram is shown to the right, but also, the trajectory of syllables throughout that song can be plotted in the graph.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SongMDS.png)

Here is the MDS plot for songs. You can click and drag to highlight a range of different syllables and Luscinia will plot the corresponding spectrogram sketches to the right. Note how in this case, all these nearby points have very similar song structure.

##7. Dendrograms

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SyllableDendrogram.png)

Luscinia can calculate dendrograms using different methods (UPGMA, Wards method etc). Again, the resulting dendrograms are interactive. If you click on nodes in the dendrogram, spectrogram sketches of all units (syllables in this case) subtending that node are displayed to the right of the dendrogram.

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SongDendrogram.png)

At the top of the dendrogram, there are graphs showing various cluster validation metrics. A peak in the red line (Global Silhouette Index) indicates that clusters at that depth in the dendrogram are well-separated and distinct. In this case, a peak at about 25 songs correctly represents the division of songs into 'song-types'. You can also zoom into large dendrograms to get a better sense of the global structure of the database, using the slider at the top of the window:

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/SongDendrogram2.png)

##8. Geographic Analysis

![Start-up window](https://raw.githubusercontent.com/rflachlan/Luscinia/master/Luscinia/images/GeographicVariation.png)

Many bioacoustic analyses concern how vocalizations vary geographically. Because Luscinia allows users to add location metadata to individuals, it can calculate how patterns of song sharing vary over distance. Simply add in the number of song-type categories, and a graph of song sharing versus geographic distance between individuals is displayed, along with a jackknifed estimate of confidence limits.