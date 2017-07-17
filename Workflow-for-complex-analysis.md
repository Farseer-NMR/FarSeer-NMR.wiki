# The concept of complex analysis
A titration experiment studies the evolution of a system with the change of a variable. However, multiple titrations can be combined to explore the effect of several variables. Though experimentally only one variable can be assayed at a time, data can be combined *in silico* to generate complex analyses. With this in mind, Farseer-NMR was developed to be more than a tool to automate the analysis of simple titration experiments. Farseer-NMR allows complex analysis of multiple-condition experiments which, rather than rare, are becoming daily routine and requirement in the today's Biomolecular NMR sciences. Farseer-NMR brings the computational power of multidimensional arrays ([with numpy](http://www.numpy.org/)) to this realm.

###Consider the following example:

> Given a protein system **P**, what is the binding profile of the ligand **L1** along a concentration range **R** of five points and at temperature **T1**? This experimental setup corresponds to a titration experiment. Imagine that protein **P** is screened against four different ligands (**L1**, **L2**, **L3**, **L4**) and at three different temperatures (**T1**, **T2**, **T3**); this setup corresponds to a total of 12 experimentally performed titrations containing 60 total 2D-NMR experiments.

## How does Farseer-NMR analyses multi-condition titrations?
Farseer-NMR loads the whole input data to a [numpy](http://www.numpy.org/)/[pandas](http://pandas.pydata.org/) three-dimensional cubic matrix, where the cube axes are the experimental variables data points (temperature range, ligand nature and ligand concentration). In fact, each point in the cube coordinate space is a 2D-NMR peaklist (with rows and columns) which render our three-dimensional cubic matrix a five-dimensional matrix instead, but for the sake of simplicity, lets consider each peaklist a single point and reduce the whole matrix to a 3D-cube.

The cube of data can be sliced in any direction to generate single 1D-vectors which are, in fact, independent titrations. Therefore, even though experimentally only 12 titrations where acquired, that is, variations of ligand concentrations for different ligands and at different temperatures, *we can extract up to 47 *in silico* titrations* by discriminatory selection of data points (peaklists). For example, from the whole dataset we can extract an artificial titration corresponding to evolution of the system **L1**/**R1** (fixed data points) along a temperature range (**T1**, **T2**, **T3**), or, the system **T2**/**R1** along the ligand nature (**L1**, **L2**, **L3**, **L4**). to each titration extracted, Farseer-NMR executes the [whole analysis workflow](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Workflow), where restraints are calculated and data are plotted.

In this way, the answer to three scientific questions can be easily extracted:  
1. How does the system evolves with the increase in *ligand concentration*?  
2. How does the system evolves with the *ligand nature*?  
3. How does the system evolves with variations in *temperature*?  

**Farseer-NMR** can perform full analysis over the three axes in a single calculation run.

![](https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube.gif?raw=true)



