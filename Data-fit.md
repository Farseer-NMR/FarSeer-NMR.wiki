# Available Fits

At the current version, Farseer-NMR allows chemical shift perturbation data to be fit to the [Hill Equation][1], data will be fit for each residue indenpendently:

![][2]

where,  
**&#948;** is the chemical shift difference for a given nuclei (or [combined CS Perturbations][3])  
**&#948; max** is the maximum chemical shift perturbation possible in saturation conditions  
**[S]** it the substrate, ligand or condition variable in its specific units  
**K** the value of **S** where **&#948;** is half **&#948; max**.  
**n** the Hill coefficient [wikipedia][9].  

# Axes restrictions

As described in the [Axes Restrictions wiki page][6], the fitting routine operates only along the [**X** axis][4] of the [Farseer-NMR Cube][5]. Therefore, to fit data along a peaklist series, those should be logically organized along the **X** axis.

# Exported Results

The fitting results are conviniently represented in different ways:

1. the fitting curve is plot over each subplot of the [Residue Evolution Template][7], the style of this curve can be completetly configured under the [corresponding menu][10].
1. full fitting details for each residue are exported in the *fit_report.log* file stored inside each [calculated restraint folder][8].
1. a summary table of the fitting results, calculated **&#948; max**, **&#948; half**, **K** and **n** values, is stored in the *fit_data.csv* file inside each [calculated restraint folder][8].

[1]:http://www.physiologyweb.com/calculators/hill_equation_interactive_graph.html
[2]:https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/images/CodeCogsEqn_hill.png?raw=true
[3]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Combined-Chemical-Shift-Perturbations
[4]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Multidimensional-Analysis-Workflow#evolution-along-the-x-axis
[5]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/The-Farseer-NMR-Datastructure#the-farseer-nmr-cube
[6]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Axes-restrictions
[7]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Plotting-templates#residue-evolution-plots
[8]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/Reading-the-results
[9]:https://en.wikipedia.org/wiki/Hill_equation_(biochemistry)
[10]:https://github.com/joaomcteixeira/FarSeer-NMR/wiki/
