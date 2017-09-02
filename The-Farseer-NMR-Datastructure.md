# Introduction

Farseer-NMR performs complex analysis on series of NMR experiments that inspect a system’s dependency on (up to) three different variables (eg. ligand concentration, ligand nature, temperature, pH, paramagnetic agents, etc…).

### Consider the following example:

> Given a protein system **P**, the binding profile of the ligand **L1** was measured at five concentrations (**C**). The same protein **P** was screened against four related ligands (**L1**, **L2**, **L3**, **L4**) and each experiment was repeated at three different temperatures (**T1**, **T2**, **T3**).

The above experimental setup embodies a set of 12 experimental series which result from the combination of two *continuous* conditions (temperature and concentration) and one *discontinuous* variable (ligand nature). In total, 60 2D-NMR experiments were acquired (5x4x3). NMR data are sensitive to the contribution of each experimental variable. In order to fully understand the contribution of each variable to the system under study is essential to have a flexible, yet simple, way to access the data which preserves the whole information and allows the deconvolution into simpler parts of those complex contributions.

# The Farseer-NMR Cube

To freely navigate and explore experimental datasets spanning multiple conditions, Farseer-NMR loads the whole input data to a single digital object, a Python [Numpy][1]/[Pandas][2] **five-dimensional array**; which, for the sake of simplicity, can be visualized as a cube made of 2D data points, where the three-dimensional axes of the cube (*x*, *y*, *z*) are the experimental variables ([in our example][3], *ligand concentration*, *ligand nature* and *temperature range*), and each data point is a 2D-NMR peaklist (loaded as [pandas.DataFrame][4]) with the respective rows referring to the residues and columns to the experimental observables previously extracted from the [user preferred NMR analysis suite][6]. We have named this object the **Farseer-NMR Cube**.  
  
Dimensions can have any number of data points and, [as described][5], they can be accessed and combined freely to generate a panoply series that encode the answer to different experimental questions.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer_NMR_cube_vertical.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer_NMR_cube_vertical.png?raw=true" width=700></a>

##### Continue reading...

[Multidimensional Analysis Workflow][5].

[1]:http://www.numpy.org/
[2]:http://pandas.pydata.org/
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/the-farseer-nmr-datastructure#consider-the-following-example
[4]:https://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.html
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Multidimensional-Analysis-Workflow
[6]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/compatible-peaklist-formats
[7]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure#the-farseer-nmr-cube
