# Introduction

Farseer-NMR loads all the peaklist data into a 5-dimensional array that can be visualized as a cube composed of 2-dimensional datapoints - the [Farseer-NMR's Cube][1]. The *x*, *y* and *z* axes of the cube correspond to the different analysed experimental variables. The Cube can be used to its maximum potential (3 distinct variables) or to perform simple operation where only 1 variable is probed, where the Cube being Xx1x1 is indeed a vector.

Axes can take any number of points.  

**Any kind of variable can be analysed in any of the different axes,** though some *buts* apply.

# Current data analysis restrictions

## Data fitting

Farseer-NMR allows fitting of data evolution, for instance to calculate affinity constants over a ligand concentration range. Read about available data fitting [in this page][4].  

Data fitting is only available along the *x* axis. Though it is possible to set a concentration range series along *y* and *z* and perform all the [analysis routines][5], data fittin algorythms are not availabe over these axes.

## Different sample constructs

A possible experimental variable may be protein constructs of different nature. For example:

> A series of five progressively increasing ligand **L1** concentrations are probed againts four different protein constructs/mutants (**P1**, **P2**, **P3**, **P4**), resulting in a Farseer-NMR Cube of 5x4, placing the ligand concentration range along the *x* axis and the protein constructs along the *y* axis.

Conceptually it would be the same to simply swap the axes and place the concentration range along *y* and the protein constructs along *x*. However, we have seen that Farseer-NMR can [read .fasta files][2] and complete the output lists with information on the *unassigned* residues. FASTA files can only be loaded on the data points of the *y* axis - for each *y* datapoint, i.e. protein construct, one .fasta file can be given. For this reason, loading the *protein construct varible* on the *x* axis will hinder the usage of .fasta files.

FASTA files are read only on the *y* axis, but, nevertheless, *y* can take any kind of variable.

## Paramagnetic NMR Analysis

The paramagnetic NMR investigation of a system, a series of ligand concentration range against a protein, is actually composed of of two series: a *diamagnetic* and a *paramagnetic*, where the first serves as reference to the latter. *Dia* and *para* series would fit as datapoints of a second axis where the *concentration range* would fit the first axis, say *x* as in the previous example.

Farseer-NMR incorporates several routines to specifically analyse paramagnetic NMR data, those routines are incorporated over the *z* axis. Therefore when analysing paramagnetic NMR data, say PRE, input data should be organized such that the first point in the *z* axis corresponds to the *diamagnetic* series and the second point to the *paramgnetic* series.

Learn [here][3] everything about the Paramagnetic NMR analysis routines available.

[1]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure#the-farseer-nmr-cube
[2]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Analysis-Routines#identifying-the-unassigned-residues
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-case-of-Paramagnetic-NMR-restraints
[4]:
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Analysis-Routines
