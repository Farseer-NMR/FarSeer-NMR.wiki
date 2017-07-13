# Overview of the Farseer-NMR workflow

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer-workflow.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer-workflow.png?raw=true" width=700></a>

The Farseer-NMR workflow can be summarized in three main steps:
1. Farseer-NMR receives as input two-dimensional NMR peaklists, of several formatting syntaxes,
2. analyses the progression of NMR observables along a titration calculating the derived restraints
3. represents the results in convenient plots and parsed data tables.

# The concept of analysing a titration experiment

Farseer-NMR was thought and is designed to analyse titration NMR experiments. Under these lines, Farseer-NMR receives has input series of peaklists, in the format of *.csv* files, that correspond to a series of experiments in a titration, where there the first peaklist is the reference spectrum to each every other spectra (data points) is going to be compared to. A titration experiment is an experiment setup where the evolution of a system is studied in consequence of the change in a single experimental variable.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/titration-scheme.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/titration-scheme.png?raw=true" width=700></a>

# Formatting Peaklists tables

