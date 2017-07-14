# The motivation
Farseer-NMR aims at reaching beyond the simplicity of analysing a titration experiment. The Farseer-NMR project acknowledges the needs of today's Biomedicine-related NMR projects: dedicated to the study of cellular mechanisms, protein biophysics, or compound screening. We know that to acquire vast knowledge of a system it is necessary to test it against several experimental conditions, this translates to analyse different titration experiments where, for example, a protein receptor can be screened against a library of compounds, or a protein-membrane interaction can be investigated over a range of temperatures and pH. With this in mind, Farseer-NMR was developed to be able to analyse simultaneously multiple titration experiments where different conditions vary. Above that, Farseer-NMR was devised to perform complex comparative analysis between the input titration sets. Let's see how...

# A practical example
A protein receptor was screened against 4 different ligands over a concentration range of 5 ratios and at three different temperatures. Experimentally, this example translates to a set of 4*3=12 independent titration experiments, corresponding to the different temperature/ligand combinations, and where each contains 5 spectra, corresponding to the 5 different concentrations probed. In total 60 NMR spectra were acquired.

## Analysing the titrations *as are*
Farseer-NMR can receive as input an hierarchic tree of the experiments and analyse these 12 titration altogether in *one-click*. This means following the [Farseer-NMR workflow](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Workflow) separately for each of the 12 titrations that combine ligand and temperature.

## Combining the different conditions
However, though experimentally titrations have been performed separately, at the level of analysis, these can be compared altogether.

# The Farseer-NMR Cube
We use to make a visual representation of this experimental scheme by drawing a 3-dimensional cube, where each dimension corresponds to a condition variable, that, in this case, are the temperature, the different ligands and the ligand concentration.



Visualizing the Farseer-NMR Cube is important to understand later the **Comparative Analysis**.

