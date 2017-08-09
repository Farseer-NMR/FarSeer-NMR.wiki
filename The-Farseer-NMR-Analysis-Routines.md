# The Schematic representation

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer-workflow.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer-workflow.png?raw=true" width=700></a>

The Farseer-NMR routines workflow can be summarized in three main steps:
1. Series of two-dimensional NMR peaklists are extracted from the [Farseer-NMR's Cube][1] according to the [Multidimensional Analysis Workflow][2].
2. To each series, the progression of the NMR observables is calculated by comparing each peaklist to the reference experiment - [previous reading][3].
3. Results are conveniently plotted and exported in user-friendly parsed data tables. To each analysed series, a specific folder is assigned.

# The different routines stepwisely

## Reading Assignment Information

All Farseer-NMR calculations are based on the residue information encoded along rows, each row contains all the information for a given residue. In the input format (CCPNMR version 2), the residue number and type informations are concatenated in a single column (*Assign F1*), it is therefore necessary to split this information first. Prior to any operation, Farseer-NMR creates three additional columns (*Res#*, *1-letter*, *3-letter*) to store information on the residue number, 1-letter and 3-letters aminoacid codes.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/peaklist_adding_columns.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/peaklist_adding_columns.png?raw=true" width=400></a>

## Identifying the *lost* residues

Along experimental series, it is common that peaks desappear due to broadening or tracking them becomes impossible due to overlap, in consequence, derived peaklists along a series differ in size, i.e. different number of rows. We commonly designate desappearing peaks as *lost* peaks.  

This difference in peaklists size greatly difficults the direct and straightforward analysis of the peaklists files in traditional plotting tools, *because rows identity won't match when comparing row by row*.

The second task of Farseer-NMR is to format all the input peaklists to the same size by adding *dummy* rows that represent the *lost* peaks. Measured and *dummy* rows are identified in a newly generated column, *Peak Status*, where residues (rows) are tagged either by *measured* or *lost*, accordingly to their nature. *Lost* residues are identified by comparing the peaklist with the reference. Other information fields (columns) are filled with default values or numpy.nan.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_lost.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_lost.png?raw=true" width=600></a>

## Identifying the *unassigned* residues

This feature is optional and is performed similarly to the identification of the *lost* residues with the exception that all the peaklist in the series (reference included) are compared to a previously loaded [FASTA file][] containing the protein full primary structure. New *dummy* rows identify the *unassigned* residues.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_unassigned.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_unassigned.png?raw=true" width=400></a>

## Performing the Calculations

[As described](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Workflow#analysing-an-experimental-series), Farseer-NMR compares each data point (peaklist) to the reference experiment and calculates the user-requested restraints. The results are added to newly generated columns in the peaklists pandas.DataFrames, which are exported altogether at the end of the calculation. Farseer-NMR can calculate:

*follow the links for further explanation*
1. Chemical shift differences for each nuclei
2. [Combined Chemical Shift Perturbations (CSP)][]
3. Intensity rations
3. [Data Fitting][]
4. [&#916;PRE][4]

## Plotting the results

Farseer-NMR contains a [set of publication-quality plotting templates][5] to represent the calculated data. For each titration analysed, the calculated restraints can be plot in any and every template available. Each template is highly customizable and aims at adapting the data representation to the different publication requimerements. 

##### Continue reading...

* [Plotting templates][5]
* [Output organization][6]

[1]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure#the-farseer-nmr-cube
[2]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Multidimensional-Analysis-Workflow#how-are-experimental-series-analysed
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Multidimensional-Analysis-Workflow#how-are-experimental-series-analysed
[4]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Delta-PRE-case
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Plotting-templates
[6]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Reading-the-results
