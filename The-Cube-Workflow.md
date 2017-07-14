![](https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/cube.gif?raw=true)

# A practical example
### Experimentally...
A protein receptor was screened against 4 different ligands over a concentration range of 5 crescent ratios and at three different temperatures. Experimentally, this example translates to a **set** of 4*3=12 independent titration experiments, corresponding to the different temperature/ligand combinations:
* 298K 
  * L1 
  * L2  
  * L3  
  * L4 
* 288K 
  * L1 
  * L2 
* ... 
 

Where each titration experiment contains 5 spectra, corresponding to the different ligand ratios probed.  
In total 60 NMR spectra are considered.

## Analysing the titrations *as are*
Farseer-NMR can take as input an hierarchic tree of the experiments and analyse these 12 titrations altogether in *one-click*. This means following the [Farseer-NMR workflow](https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Workflow) separately for each of the 12 titrations that combine temperature and ligand. This analysis answers **Question #1: How the system evolves with the increasing in ligand concentration?** *(considering temperature and ligand nature constants)*. In Farseer-NMR terminology this is called *analysing condition 1*.


**Farseer-NMR can analyse this set of experiments along the three different probed conditions**, considering all possible combinations and thus, generating two *in silico* titration additionally to the *experimental* titrations.

### Analysing
Farseer-NMR is able to anlyse all the 12 independent titrations altogether. 



## Combining the different conditions
However, though experimentally titrations have been performed separately, at the level of analysis, these can be compared altogether.

# The Farseer-NMR Cube
We use to make a visual representation of this experimental scheme by drawing a 3-dimensional cube, where each dimension corresponds to a condition variable, that, in this case, are the temperature, the different ligands and the ligand concentration.



Visualizing the Farseer-NMR Cube is important to understand later the **Comparative Analysis**.

