# The concept of complex analysis
A titration experiment studies the evolution of a system as a function of the change of a variable. However, multiple titrations can be combined to explore the effect of several variables. Though experimentally only one variable can be assayed at a time, data can be combined *in silico* to generate complex analyses. With this in mind, Farseer-NMR was developed to be more than a tool that automates the analysis of simplistic titration experiments, Farseer-NMR allows complex analysis of multiple-condition experiments which, rather than rare, are becoming daily routine and requirement in the today's Biomolecular NMR sciences. Farseer-NMR brings the computational power of multidimensional arrays ([with numpy](http://www.numpy.org/)) to this realm.

# How does Farseer-NMR analyses multi-condition titrations?

### Consider the following example:
> Given a protein system **P**, what is the binding profile of the ligand **L1** along a concentration range **R** of five points and at temperature **T1**? This experimental setup defines a titration experiment. Imagine that protein **P** is screened against four different ligands (**L1**, **L2**, **L3**, **L4**) and at three different temperatures (**T1**, **T2**, **T3**); this setup corresponds to a set of 12 titrations, containing a total of 60 2D-NMR experiments, that have followed always the same logic: What is the effect of the ligand concentration on protein **P**?

With Farseer-NMR we can query additional questions to the dataset that were not posed in the initial experimental setup.

## Organizing the full data set
Farseer-NMR loads the whole input dataset to a single digital object, a [numpy](http://www.numpy.org/)/[pandas](http://pandas.pydata.org/) five-dimensional matrix; which for the sake of simplicity can be visualized as a cube made of data points, where the three dimensional axes (x, y, z) are the experimental variables, in our example, temperature range, ligand nature and ligand concentration, and each data point is a 2D-NMR peaklist with the respective rows (residues) and columns (information and experimental observables). Historically, we have called this object the **Farseer Cube**.

![preparation of the farseer-NMR cube](https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/preparation_of_cube.jpg?raw=true)

## Reading the data

The great advantage of having the whole experimental dataset in a single digital object, the Farseer-NMR Cube, is that it can be arbitrarily sliced to investigate specific questions that were not posed in the initial experimental dataset. In the above example, the protein **P** was assayed against different ligands at different temperatures, though the underlying questions is always the same, how the concentration of ligand affects the state of **P**? This corresponds to slicing the data along the *x axis*. Having the data stacked into the Farseer-NMR Cube, without further experiments, and in a *single click*, we can query it to two additional questions, by slicing along the *y* and *z* axes. In total, just by stacking the data side by side in a 5D matrix we can extract the answer to three scientific relevant questions that are hidden in the data:

x. How does the system evolves with the increase in *ligand concentration*?  
y. How does the system evolves with the *ligand nature*?  
z. How does the system evolves with variations in *temperature*? 

Following this procedure, we can fix two points in two given axes and slice along the third to generate single 1D-vectors of 2D-NMR peaklists. These vectors are, and can be treated as, independent titrations. In this way, out of 12 experimentally acquired titrations, *Farseer-NMR can extract up to 47 *in silico* generated titrations* by combining the different experimental variables. 

To each titration extracted, Farseer-NMR executes the [whole analysis workflow](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Workflow), where restraints are calculated and data are plotted.

<img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube_workflow.gif?raw=true" width=400>

In this way, the answer to three scientific questions can be easily extracted:  
1. How does the system evolves with the increase in *ligand concentration*?  
2. How does the system evolves with the *ligand nature*?  
3. How does the system evolves with variations in *temperature*?  

**Farseer-NMR** can perform full analysis over the three axes in a single calculation run.





