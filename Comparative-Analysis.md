Once you have read through the [basic Farseer-NMR Workflow][2] and how multi-variate complex data is decomposed by Farseer-NMR using multi-dimensional arrays ([Workflow for Complex Analysis][1] wiki page) you can dive into the **Comparative Analysis**. :-)

# The concept of Comparative Analysis

**Comparative Analysis** do not generate new data. Instead, it consists in parsing algorythms that reorganize the Farseer-NMR results differently.

*Latter, we will see that comparative analysis in fact generates additional pseudo dimensions in the [Farseer-NMR Cube][2] that are essential to analyse paramagnetic derived restraints.*

### Consider the following example

> The protein **P** was investigated against five progressive concentrations of two similar, yet now equal, ligands (**L1** and **L2**), at 298K. The Farseer-NMR Cube of this data set has the following scheme:
>
><a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube_comparison_1.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube_comparison_1.png?raw=true" width=400></a>
>
> the **z** dimension contains only one point (298K), and therefore can be disconsidered *(though tecnically it exists)*. Lets consider the user wants to analyse the two experimental series for **L1** and **L2** only along the **x** axis of the Cube, that is, along the increase of ligand concentration. In this case, two folders containing the respective results for **L1** and **L2** are generated ([further reading on folder organization][3]) with all the tables and plots required by the user.


The generated plots, within each folder, will represent the evolution of the experimental series along the increase in *ligand concentration*. But, sometimes it is fruitful to compare the results obtained for the two ligands and, say, for a given concentration.
This requirement could be fulfilled if the user simply opens the two plot figures (or hard prints) and places them side by side for comparison. This manual procedure may become awkward if one needs to compare large experimental datasets where several points for a particular variable were acquired: say it is a ligand screening of a 20 ligand library.

## The comparative parsing

Following the above example, the generated data can be compared along the **y** axis. It cannot be compared along the **z** axis though (temperature), becase there is only one point in this variable: *there is nothing to compare with*.

### Comparing along Y

Farseer-NMR *comparative analysis* generates stacked plots along the **y** axis for **each** of the points in the **x** axis with the results obtained **previously** along the **x** dimension (ligand concentration). Confusing? Lets try to illustrate it.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube_comparison_scheme_y.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube_comparison_scheme_y.png?raw=true" width=700></a>

**Important** Comparing along **y** is different from analysing an experimental series along the **y** axis!

### Comparing for each dimension/experimental variable?

Not to overload this wikipage, deeper information about the comparison architecture is been split in different pages:

* [A fully featured example][5] where all the three Farseer-NMR Cube axes are analysed and the respective comparisons are generated.
* How the comparison algorythm creates a new *pseudo* dimension to represent [the evolution of a paramagnetic system][6].

### Where are the comparative results stored?

You can read [here][4] on how the comparative analysis is stored in the hard disk.


[1]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Workflow-for-complex-analysis
[2]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Workflow
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-results-folder-hierarchy
[4]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-results-folder-hierarchy#hierarchy-on-comparative-analysis
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Full-Comparative-Analysis-Description
[6]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-cases-of-Paramagnetic-NMR-restraints
