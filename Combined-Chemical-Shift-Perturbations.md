# Introduction

Combined Chemical Shift Perturbations (CSPs) are a well stablished retraint to analyse changes in the structural nature of macromolecules, either derived from a different environment or partner binding. It is not the aim of this page to explain the nature or the information encoded on CSPs, deep reviews can be found elsewhere, here we list some \[[1][1], [2][2], [3][3], [4][4]\].

# How Farseer-NMR Calculates CSPs

Farseer-NMR determines CPSs by calculating the Euclidean distance between peaks according to [Williamson 2013][1]:

![][5]

where, &#916;&#948;X is the chemical shift different for the nuclei observed, in the formula 1H and 15N are represented, &#945; is the heteronuclear normalization factor.

## The &#945; normalization factor

There are many flavours discussing which values should &#945; take \[[1][1]\], being 0.2 widely accepted or 0.14 for every residue but 0.2 for glycine, the latter is the default configuration of Farseer-NMR. Farseer-NMR allows the user to set individual &#945; values for each residue type.

[1]:http://www.sciencedirect.com/science/article/pii/S0079656513000265
[2]:gg
[3]:gg
[4]:gg
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/CodeCogsEqn.png?raw=true
