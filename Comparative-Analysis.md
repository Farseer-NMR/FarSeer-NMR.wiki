Once you have read through the [Farseer-NMR Datastrucure][2] and how multivariable complex data is decomposed by [slicing through a 5-dimensional array][1] you can dive into the **Comparative Analysis**. :-)

# The concept of Comparative Analysis

**Comparative Analysis** does *not* generate new data. Instead, it consists in parsing algorythms that reorganize the Farseer-NMR results differently.

*Latter, we will see that comparative analysis in fact generates additional pseudo dimensions in the [Farseer-NMR Cube][2] that are essential to analyse paramagnetic derived restraints.*

### Consider the following example

> The protein **P** was investigated against five progressive concentrations of two similar, yet not equal, ligands (**L1** and **L2**), at 298K. The Farseer-NMR Cube of this data set has the following scheme:
>
><a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube_comparison_1.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube_comparison_1.png?raw=true" width=500></a>
>
> the **z** dimension consists of a single datapoint (298K), and therefore can be disconsidered *(though tecnically it exists)*. Lets consider the user wants to analyse the two experimental series for **L1** and **L2** only along the **x** axis of the Cube, that is, along the increase of ligand concentration. In this case, two folders containing the respective results for **L1** and **L2** are generated ([further reading on folder organization][3]) containing all the tables and plots required by the user ([analysis routines][4]).

The generated plots, within each folder, will represent the evolution of the experimental series along the increase in *ligand concentration*. But, sometimes it is fruitful to compare the results obtained for the two ligands at a given concentration.  
This requirement could be fulfilled if the user simply opens the two plotting figures (or hard prints) and places them side by side for comparison. This manual procedure may become awkward if one needs to compare large experimental datasets where several points for a particular variable were acquired: say it is a ligand screening of a 20 ligand library.

## The comparative parsing

Following the above example, the generated data can be compared along the **y** axis. It cannot be compared along the **z** axis though (temperature), becase there is only one point in this variable: *there is nothing to compare with*.

### Calculating along X and comparing along Y

Farseer-NMR *comparative analysis* generates **stacked** plots along the **y** axis for **each** of the points in the **x** axis with the results obtained **previously** along the **x** dimension (ligand concentration). Confusing? Lets try to illustrate it.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/comparisons_schemes_along_y.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/comparisons_schemes_along_y.png?raw=true" width=700></a>

**Important** Comparing along **y** is different from analysing an experimental series along the **y** axis!

### Calculating along Y and comparing along X

Simmilarly to the above, subplots resulting from calculations along the *y* axis are stacked along *x*.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/comparisons_schemes_along_x.png?raw=true"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/comparisons_schemes_along_x.png?raw=true" width=700></a>

### Comparing for each dimension/experimental variable?

The same rationale can be applied to any dimension. Therefore, for each condition axis, comparisons can be made along the other two axes, as long as the axis along which we want to perform the comparison has more than one datapoint. Consider the [previous example][8] where 12 experimental series summing 60 HSQC experiments that investigate the system's dependence on 3 different variables - Farseer-NMR Cube with dimensions 5x4x3.

[We have seen][5] that in total 4x3 series can be analysed **along the *x* axis**. Applying a comparative analysis along the *y* axis will generate 5x3 new sets of parsed data (*not new data*). Consistently, comparisons performed along the *z* axis sum a total of 5X4 sets of parsed data.

#### Continue reading...

* [Storing Comparison Results][6]
* [Using the Comparative Algorythm to Analyse Paramagnetic Data][7]


[1]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Multidimensional-Analysis-Workflow
[2]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-results-folder-hierarchy
[4]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Analysis-Routines
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Multidimensional-Analysis-Workflow#evolution-along-the-x-axis
[6]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-results-folder-hierarchy#hierarchy-on-comparative-analysis
[7]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-cases-of-Paramagnetic-NMR-restraints
[8]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure#consider-the-following-example
