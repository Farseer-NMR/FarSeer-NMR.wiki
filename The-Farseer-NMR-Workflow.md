# The Farseer-NMR Analysis Routine

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer-workflow.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer-workflow.png?raw=true" width=700></a>

The Farseer-NMR workflow can be summarized in three main steps:
1. Farseer-NMR receives as input two-dimensional NMR peaklists, of several formatting syntaxes,
2. analyses the progression of NMR observables along a series of experiments calculating the derived restraints
3. represents the results in convenient plots and parsed data tables.

# Formatting Peaklits

## Extracts and Adds Assignment Information

All Farseer-NMR calculations are based on the residue information encoded along rows, each row contains all the information for a given residue. In the input format (CCPNMR version 2), the residue number and type informations are concatenated in a single column (*Assign F1*), it is therefore necessary to split this information first. Prior to any operation, Farseer-NMR creates three additional columns (*Res#*, *1-letter*, *3-letter*) to store information on the residue number, 1-letter and 3-letters aminoacid codes.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/titration-scheme.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/titration-scheme.png?raw=true" width=700></a>

## Populating Peaklists Dataframes

Farseer-NMR was thought and is designed to analyse series of NMR experiments. Under these lines, Farseer-NMR receives has input peaklists, in the format of *.csv* files, that correspond to a series of experiments that follow an instrisinc logic, where there the first peaklist is the reference spectrum and the others represent the evolution of the sample with the change of a variable. Each every other spectra (data points) is compared to the reference.

# Formatting Peaklits ++++++++++++++++++

NMR peaklists derived from titration experiments greatly deviate from ideality: **1)** not every residue in the protein has a peak entry in the peaklists (*unassigned residues*) and **2)** peaks are lost along the titration experiment which results in peaklists files with different sizes, i.e. number of entries or rows. This difference in size greatly difficults the possibility to directly compare the peaklists files in traditional plotting tools, because rows identity won't match when comparing row by row. The first task of Farseer-NMR is to format all the input peaklists to the same size by adding *dummy* rows to represent the *unassigned* and *lost* peaks and finally sorting them.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/peaklist_completion.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/peaklist_completion.png?raw=true" width=600></a>

## Identifying the *unassigned* and *lost* residues

The first task Farseer-NMR performs is to expand all the peaklists to the same size by adding *dummy* rows corresponding to the *lost* and *unassigned* residues. To achieve this, Farseer-NMR initially creates 4 new columns on the peaklists loaded data tables with the information corresponding to the *residue number*, *1-letter* aminoacid code, *3-letter* aminoacid code and a *Peak Status* column which states whether the peak was *measured*, *lost* or *unassigned*.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/peaklist_adding_columns.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/peaklist_adding_columns.png?raw=true" width=400></a>

Afterwards, *lost* residues are identified by comparing a peaklist with the reference one, while *unassigned* residues are (optionally) identified by comparing all the peaklists to a [.fasta file]().

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_lost.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_lost.png?raw=true" width=600></a>

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_unassigned.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_unassigned.png?raw=true" width=400></a>

# Performing the Calculations

As described in [analysing a titration experiment](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Workflow#the-concept-of-analysing-a-titration-experiment), Farseer-NMR compares each data point (peaklist) to the reference experiment and calculates the user-required restraints. The results are added as columns in the parsed peaklists, which are exported at the end of the calculation altogether. Farseer-NMR can calculate:

*follow the links for further explanation*
1. Chemical shift perturbations (CSP) for each nuclei
2. [Combined Chemical shift perturbations]()
3. [Data Fitting]()
3. Intensity rations
4. [&#916;PRE](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Delta-PRE-case)

# Plotting the results

Farseer-NMR contains a set of publication-quality plotting templates to represent the calculated data. For each titration analysed, the calculated restraints can be plot in any and every template available. Each template is highly customizable and aims at adapting the data representation to the different publication requimerements. 

* Continue reading about the [plotting templates available](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Plotting-templates)
* Continue reading about the [Farseer-NMR complex analysis](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Workflow-for-complex-analysis) algorythm
* Continue reading about [how the Farseer-NMR results are organized](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Reading-the-results).


