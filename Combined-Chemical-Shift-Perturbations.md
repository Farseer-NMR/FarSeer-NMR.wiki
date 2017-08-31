# Introduction

Combined Chemical Shift Perturbations (CSPs) are a well stablished retraint to analyse changes in the structural nature of macromolecules, either derived from a different environment or partner binding. It is not the aim of this page to explain the nature or the information encoded on CSPs, deep reviews can be found elsewhere, here we list some \[[1][1], [2][2], [3][3], [4][4]\].

# How Farseer-NMR Calculates CSPs

Farseer-NMR determines CPSs by calculating the Euclidean distance between peaks according to [Williamson 2013][1]:

![][5]

where, $\Delta$$\delta$X is the chemical shift different for the nuclei observed, in the formula represented 1H and 15N, $\alpha$ is the normalization factor.

## The $\alpha$ normalization factor

There are many flavours discussing which values should $\alpha$ take [1][1], being 0.2 widely accepted or 0.14 for every residue but 0.2 for glycine, the latter is the default configuration of Farseer-NMR. Farseer-NMR allows the user to set individual %\alpha$ values for each residue type.

[1]:http://www.sciencedirect.com/science/article/pii/S0079656513000265
[2]:
[3]:
[4]:
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/CodeCogsEqn.png?raw=true
