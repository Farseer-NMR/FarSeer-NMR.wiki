Farseer-NMR is more than a simplistic tool to automate the analysis of titration experiments. Farseer-NMR allows the analysis of multiple-condition and complex titration experiments which, rather than rare, are becoming daily routine and requirement in the today's Biomolecular NMR sciences. Farseer-NMR brings the computational power of multidimensional arrays ([with numpy](http://www.numpy.org/)) to this realm.

**Consider the following example:**

Given a protein system **P**, what is the binding profile of the ligand **L1** along a concentration range **R1** of five points and at temperature **T**? This experimental setup corresponds to a titration experiment. Imagine protein **P** is screened against four different ligands (**L2**, **L3**, **L4**) and at three different temperatures (**T1**, **T2**, **T3**); this setup corresponds to a total of 12 experimentally performed titrations.


Farseer-NMR loads the input data to a three-dimensional cubic matrix, where the cube axes are the experimental variables data points, say temperature range, ligand nature and ligand concentration. In fact, each point in the cube coordinates is a 2D-NMR peaklist which render our three-dimensional cubic matrix a five-dimensional matrix instead. Once part of a 5D-matrix, NMR-peaklists titration data can be sliced and queried without restrictions and a multitude of *in silico* generated titrations can be analysed.



Each vector inside the cube can be viewed as a tritration where the first point is the reference experiment. 


Queries along the different axes represent different and specific scientific questions that are encrypted in the data and can be *in silico* investigated by Farseer-NMR.

In an example, given 12 titrations spanning three different conditions (say, temperature, ligand nature and ligand concentration), Farseer-NMR can analyse all the possible combinations of data which results in 47 different titrations analysed as described in the [Farseer-NMR Workflow](). *Bellow, a graphical representation of the  prior to a deeper text explanation.*

![](https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube.gif?raw=true)



