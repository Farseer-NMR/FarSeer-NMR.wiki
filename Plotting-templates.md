# The plots

Farseer-NMR contains a set of plotting templates that represent the calculated data in an organized, simple and **publication-ready** manner. There plots that represent commonly used styles and other which we have specially implemented and developed to improve data representation.

Each generated figure represents the restraint evolution along the whole titration, either in different subplots or concatenated in a single plot.

The structure of the figures, subplots organization in columns and rows, colors, font types and several other plotting style options are highly customizable under the corresponding GUI menu or the farseer_user_variables.py file.

Bellow is represented a dummy example where a randomly generated protein of 100 residues is probed against different concentrations of a ligand (1:0, 1:0.125, 1:0.250, 1:0.5, 1:1, 1:2, 1:4 ratios) which provoke chemical shift perturbations in a specific region.

## Bar Plots

Bar plots represent the evolution of the calculated restraint in configurable and commonly used bar plots. There are three bar plots templates available:  *compacted*, *extended* and *vertical*. 

#### General features
* all text is customizable (font type, size and style)
* X and Y ticks and scales are customizable
* customizable colours for identification of *lost*, *unassigned* and *measured* bars
  * *lost* residues can be represented in three different types ('full', 'prev' or 'zero')
    * 'full', represents full bar
    * 'prev', represents the value of the previously measured point
    * 'zero', represents no value
* customizable bar width
* identification of Proline residues (boolean flag)
* user defined labelling of bars
* user defined colouring of bars
* grid option
* significance threshold line

### Compacted Bar Plot
The compacted bar plots are designed to fit half-page width in a scientific reviewed publication and are generally drawn in an overall figure of cols*rows matrix of subplots.
#### Specific features
* summarized x axis ticks.
* shadowed regions to represent *unassigned* residues.

Compacted Bar Plot | Full Picture in a 3x3 subplot table
------------ | -------------
<a href="https://lh6.googleusercontent.com/N65OrT7LJNJz6DCeBVueVSdRUWZHTrIFHl6Q61J8QOs3ay4H-JAji97VBD6m7bq3mDiCmZMwIKXQQOU=w1680-h905"> <img src="https://lh6.googleusercontent.com/N65OrT7LJNJz6DCeBVueVSdRUWZHTrIFHl6Q61J8QOs3ay4H-JAji97VBD6m7bq3mDiCmZMwIKXQQOU=w1680-h905" width="350"> </a> | <a href="https://lh5.googleusercontent.com/TB9AH0WtGqA3ZIb6grt-2uS_mapAPZyUqhncU0sUipw29RJBx_im2jt-fWjaIVlUrzGuUez7PYdifJY=w1680-h905"><img src="https://lh5.googleusercontent.com/TB9AH0WtGqA3ZIb6grt-2uS_mapAPZyUqhncU0sUipw29RJBx_im2jt-fWjaIVlUrzGuUez7PYdifJY=w1680-h905" width="350"></a>

### Extended Bar Plot
The extended bay plot is designed to fit whole page width in a scientific reviewed publication and are generally drawn in an overall figure of a single column where plots representing the titration evolution are stacked vertically.
#### Specific features
* Bars individually identified by residue labels