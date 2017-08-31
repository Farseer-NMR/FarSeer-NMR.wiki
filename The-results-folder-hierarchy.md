# The main Run folder...

... is the folder that contains the *spectra/* folder (which contains all the input peaklists) and is where where all the Farseer-NMR generated output will be stored:
+ copy of the version used
+ copy of the user defined variables
+ log file
+ folder where results are stored

# The *Backbone/* and *Sidechains/* folders...
... are created in the main calculation folder and separate the results obtained for backbone atoms and those of side-chains atoms (if present). Farseer-NMR separates these two types of results because, by experience, concatenating results for backbone atoms and side-chains atoms inside the same tables and plots results in awkward representations. Both folders have the same internal hierarchy.

## The *Calculations/* folder...
... appears under *Backbone/* or *Sidechains/* folders and stores the results generated for the different series sets analysed along each [Farseer-NMR Cube][1] axis (condition).

### The conditions subfolders...
... contain te series originated from slicing the [Farseer-NMR Cube][1] along a specific axis, where *cond1/*, *cond2/* and *cond3/*, refer to *X*, *Y* and *Z* axis respectively.

#### The different series

The series generated for each axis (*cond* subfolder) are hierarchycally stored according to the data points fixed for each of the other two axes, where the previous axis is parent to the next axis, where the next axis of *X* is *Y* and the previous is *Z*.

**Some examples:**  
* The analysis generated for a series of experiments (*increasing ligand concentration*) performed at *298K* for ligand *L1*, will be stored under the following folder tree: *Backbone/Calculations/cond1/298/L1/*.
* For the *298K* for ligand *L2*, the folder would be *Backbone/Calculations/cond1/298/L2/*.
* Along the Y axis, for *ratio1* and *278*, *Backbone/Calculations/cond2/ratio1/278/*.

Each of these series subfolders store the results generated from the [Farseer-NMR Analysis routines][]. Read further on [how the results are stored][2].

![Example of a Farseer-NMR calculation folder][4]

## Comparisons Folder

*Comparisons/* folder is present at the same hierarchycal level as the *Calculations/* folder, stored under *Backbone/* (or *Sidechain/*), and stores the output from the [Comparative Analysis][5] method.

This folder has an additional initial subfolder, named *C1*, *C2* or *C3*, respectively to the *X*, *Y* and *Z* axes. These folders represent the *axis along which* the **calculations** were previously performed. Inside, there are *cond1/*, *cond2/* and *cond3/* folders corresponding to *the axes along which* the **comparisons** were performed.

**Example:**  
* Calculations performed along the *X* axis and compared along the *Y* axis are stored under: *Backbone/Comparisons/C1/cond2/*

Recall that each comparison is by itself a series of experiments. Therefore under these folder hierarchy you will find the that series are organized in the same scheme as described above for the *Calculations/* folder. The *Backbone/Comparisons/C1/cond2/* structure is followed by a 
*\<previous axis\>* / *\<next axis\>* / *<[results][2]>* folder tree where series along these axes are stored. Bellow a descriptive picture where, *3D_comparisons* is the main *Run* folder, *r1* is the first data point along the *X* axis and *278K* is the first data point along the *Z* axis. *r2* and *r3* are other datapoints along *X* axis and *298K* is the other datapoint long the *Z* axis. This series runs along the *Y* axis data points.

![][6]

[1]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure#the-farseer-nmr-cube
[2]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Reading-the-results
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Analysis-Routines
[4]:https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/results_hierarchy.png?raw=true
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Comparative-Analysis
[6]:https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/comparisons_folder_tree.png?raw=true
