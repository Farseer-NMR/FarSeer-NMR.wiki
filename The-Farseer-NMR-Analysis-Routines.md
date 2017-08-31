# The Schematic representation

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer-workflow.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/farseer-workflow.png?raw=true" width=700></a>

The Farseer-NMR routines workflow can be summarized in three main steps:
1. Series of two-dimensional NMR peaklists are extracted from the [Farseer-NMR's Cube][1] according to the [Multidimensional Analysis Workflow][2].
2. For each series, NMR restraints are calculated from the NMR observables which evolve along the series.
3. Results are conveniently plotted and exported in user-friendly parsed data tables organized in dedicated folders.

# The different routines stepwisely

## Reading Assignment Information

NMR peaklists are simply tables were rows represent residues and columns contain all the information regarding residue identifications, NMR observables and notes.
In the Farseer-NMR prefered peaklist format ([CCPNMR v2 format][10]), the assigned information is concatenated in a single column (*Assign F1* in the format *1MetH*), it is therefore necessary to split this information first. Three additional columns are created (*Res#*, *1-letter*, *3-letter*) to store information on the residue number, 1-letter and 3-letters aminoacid codes, this information is used to index all the data and resulting calculations.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/peaklist_adding_columns.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/peaklist_adding_columns.png?raw=true" width=400></a>

## Identifying the *lost* residues

Along experimental series, it is common that peaks desappear either because of linewidth broadening or because tracking becomes impossible due to overlap, in consequence, peaklists along series differ in size, i.e. different number of rows. We commonly designate desappearing peaks as *lost* peaks, and those are important to identify as they are information rich.   

**Technical note:** The difference in peaklists size greatly difficults the direct and straightforward analysis of the peaklists files in traditional plotting tools, *because rows identity won't match when comparing row by row*. This issue had previously to be handled mannually, while now Farseer-NMR does it automatically.

The second task of Farseer-NMR is to identify *lost* residues and consequently format all the input peaklists to the same size by comparing the peaklist datapoints to the reference. New rows are added for each *lost* residue found and a newly generated *Peak Status* column tags residues by *measured* or *lost* accordingly to their nature. Other columns are filled with user defined default values or numpy.nan values.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_lost.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_lost.png?raw=true" width=600></a>

## Identifying the *unassigned* residues

This feature is optional and is performed similarly to the identification of the *lost* residues with the exception that all the peaklist in the series (reference included) are compared to a previously loaded [FASTA file][7] containing the protein's full primary structure. New rows identify the *unassigned* residues.

<a href="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_unassigned.png"><img src="https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/add_unassigned.png?raw=true" width=400></a>

## Performing the Calculations

Farseer-NMR compares each series data point (peaklist) to the reference experiment and calculates the user-requested restraints. The results are added to newly generated columns in the peaklists pandas.DataFrames, which are exported altogether at the end of the run. Farseer-NMR can calculate:

*follow the links for further explanation*
1. Chemical shift differences for each nuclei
2. [Combined Chemical Shift Perturbations (CSP)][8]
3. Intensity rations
3. [Data Fitting][9]
4. [&#916;PRE][4]

## Plotting the results

Farseer-NMR contains several [publication-quality plotting templates][5] to represent the calculated data. For each series analysed, the calculated restraints can be plot in any and every template available. Each template is highly customizable and aims at adapting the data representation to the different publication requimerements.

##### Continue reading...

* [Plotting templates][5]
* [Output organization][6]

[1]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure#the-farseer-nmr-cube
[2]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Multidimensional-Analysis-Workflow#how-are-experimental-series-analysed
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Multidimensional-Analysis-Workflow#how-are-experimental-series-analysed
[4]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Delta-PRE-case
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Plotting-templates
[6]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Reading-the-results
[8]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Combined-Chemical-Shift-Perturbations
[9]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Data-fit
[10]:http://www.ccpn.ac.uk/v2-software/downloads/stable
