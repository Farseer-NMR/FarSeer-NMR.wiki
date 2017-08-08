# Introduction

Farseer-NMR performs complex analysis on series of NMR experiments that inspect a system’s dependency on (up to) three different variables (eg. ligand concentration, ligand nature, temperature, pH, paramagnetic agents, etc…).

### Consider the following example:

> Given a protein system **P**, the binding profile of the ligand **L1** was measured at five concentrations (**C**). The same protein **P** was screened against four related ligands (**L1**, **L2**, **L3**, **L4**) and each experiment was repeated at three different temperatures (**T1**, **T2**, **T3**).

The above experimental setup embodies a set of 12 experimental series which result from the combination of two *continuous* conditions (temperature and concentration) and one *discontinuous* variable (ligand nature). In total, 60 2D-NMR experiments were acquired (5x4x3). NMR data are sensitive to the contribution of each experimental variable. In order to fully understand the contribution of each variable to the system under study is essential to have a flexible, yet simple, way to access the data which preserves the whole information and allows the deconvolution into simpler parts of those complex contributions.

# The Farseer-NMR Cube

To freely navigate and explore experimental datasets spanning multiple conditions, Farseer-NMR loads the whole input data to a single digital object, a Python [Numpy][1]/[Pandas][2] **five-dimensional array**; which, for the sake of simplicity, can be visualized as a cube made of 2D data points, where the three-dimensional axes of the cube (*x*, *y*, *z*) are the experimental variables ([in our example][3], *ligand concentration*, *ligand nature* and *temperature range*), and each data point is a 2D-NMR peaklist (loaded as [pandas.DataFrame][5]) with the respective rows (residues) and columns (experimental observables) extracted from the user preferred NMR analysis suite. We have called this object the **Farseer-NMR Cube**.  
  
Dimensions can have any number of data points. We will see later that, data can be accessed freely and combined in any desired manner to generate diverse series that encode the answer to different experimental questions.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer_NMR_cube.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer_NMR_cube.png?raw=true"></a>

# Analysis Workflow

The great advantage of having the whole experimental dataset in a single digital object, the Farseer-NMR Cube, is that it can be arbitrarily sliced to investigate specific questions that are not limited to the acquisition schedule of the multivariate data. [Following the above example][3], we can query the dataset different questions that directly relate to the conditions assayed:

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
   
As explained above, the the Farseer-NMR Cube's three-dimensional axes correspond to the progression along the three experimental assayed conditions and, therefore, we can explore the above cited questions by slicing the cube along the different axes, where **1**, **2** and **3** correspond to **x**, **y** and **z**, respectively. Following this rationale, we can fix two points in two given axes (say x=**C2** and z=**T2**) and slice along the third axis (**y**) to generate single 1D-vectors of 2D-NMR peaklists. These vectors are, indeed, independent series of experiments that are defined by the variation of a condition with the other 2 variables fixed at a value/condition. In this way, out of the 12 experimentally acquired series that relate to the ligand concentration (4x3, in our example), *Farseer-NMR can extract up to 47* in silico *generated experimental series* that result from the different combinations of the experimental variables:

* 4x3 (ligand concentration)
* 3x5 (ligand nature)
* 5x4 (temperature dependence)

## Navigating Farseer-NMR Cube's Axes

The implemented workflow sequentially generates experimental series out of the Farseer-NMR's Cube that result from all possible combinations of *x*, *y* and *z*, when two axes' datapoints are kept constant and evolution along the remaining axis is considered.

### Evolution along the x axis

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_x.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_x.png?raw=true" width=600></a>

### Evolution along the y axis

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_y.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_y.png?raw=true" width=600></a>

### Evolution along the z axis

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_z.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/navigation_along_z.png?raw=true" width=600></a>

## How are experimental series analysed?

A series of NMR experiments is any set of experiments (peaklists) that follow a progressive change of a variable - that can be continuous or discontinuous - where the first experiment is the reference to which all the others are consecutively compared to. The results obtained for the peaklist under analysis are added direcly to the peaklist DataFrame itself. And, for each series, a corresponding output folder is generated with all the Farseer-NMR output results as described in the [analysis routines][4] section.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/series_analysis.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/series_analysis.png?raw=true" width=600></a>

[1]:http://www.numpy.org/
[2]:http://pandas.pydata.org/
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/the-farseer-nmr-datastructure#consider-the-following-example
[4]:
[5]:https://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.html
