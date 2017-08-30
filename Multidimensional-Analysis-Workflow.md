# Introduction

The great advantage of having the whole experimental dataset in a single digital object, [the Farseer-NMR Cube][3], is that it can be arbitrarily sliced to investigate specific questions that are not limited to the acquisition schedule of the multivariate data. [Following the previous example][1], we can query the dataset different questions that directly relate to the conditions assayed:

1. *Ligand concentration range:*
   1. Where does the *ligand* bind to the *protein system* **P**?
   1. Are there multiple binding sites or allosteric effects?
   1. What are the *ligand concentration* dependencies of these effects?
   1. What is the binding constant?
2. *Ligand Nature:*
   1. What is the binding profile of the various *ligands*?
   2. Do the ligands interact with the same binding site?
   3. Do they provoke the same changes in **P**?
3. *Temperature variations:*
   1. How does the *temperature* affects the binding profiles of the ligand library?
   
As explained above, the the Farseer-NMR Cube's three-dimensional axes correspond to the progression along the three experimental assayed conditions and, therefore, we can explore the above cited questions by slicing the cube along the different axes, where the above bullets **1**, **2** and **3** correspond to Farseer-NMR Cube's axes **X**, **Y** and **Z**, respectively.  

## A Series of NMR experiments

A series of NMR experiments is any set of experiments (peaklists) that follow a progressive change of a variable - that can be *continuous* or *discontinuous* - where the first experiment is the reference to which all the others are consecutively compared to.

Following the above rationale, we can fix two points in two given axes (say X=**C2** and Z=**T2**) and slice along the third axis (**Y**) to generate a 1D-vector of 2D-NMR peaklists which would corresponding to the experimental series [Z=T2][X=C2][Y=[L1-L4]]. In general terms, we can generate a set of 1D-vectors corresponding to different series along an axis for each combination of the other two axes.  

[Following our example][1], out of the 12 experimentally acquired series relating to the progression in ligand concentration (4x3, in our example), *Farseer-NMR can extract up to 47* in silico *generated series of experiments* that result from the different combinations of the other experimental variables:

* 4x3 (ligand concentration)
* 3x5 (ligand nature)
* 5x4 (temperature dependence)

# Navigating the Farseer-NMR Cube's Axes

The implemented workflow sequentially generates *series of experiments* out of the Farseer-NMR's Cube that result from all possible combinations of *X*, *Y* and *Z*, by fixing datapoints at two axes and extracting the series along the third one.

## Evolution along the X axis

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_x.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_x.png?raw=true" width=600></a>

## Evolution along the Y axis

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_y.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_y.png?raw=true" width=600></a>

## Evolution along the Z axis

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_z.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_z.png?raw=true" width=600></a>

## How are experimental series analysed?

Experimental series are analysed by comparing each peaklist in the series to the reference peaklist. What is the output of such comparison depends on what is being analysed, normally, calculations along series generate restraints (chemical shift perturbations, intensity rations, etc...) that are plot at the end. The results obtained are stored direcly in the peaklist DataFrame itself. Farseer-NMR contains a set of [analysis routines][2] that can be applied to extract the most out of each series.

For each series, the output of the analysis is exported to [dedicated folders][4].

##### Continue reading...

[The Farseer-NMR Analysis Routines][2]

[1]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/the-farseer-nmr-datastructure#consider-the-following-example
[2]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Analysis-Routines
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure#the-farseer-nmr-cube
[4]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-results-folder-hierarchy
