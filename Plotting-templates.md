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
<a href="https://lh6.googleusercontent.com/yxlaPoMPETkZHmPZ9AKeIY0d22JZSd2zgfw-1pHvPaYTGhRV0Zdls5BcPQ_nU4hY-iQV8-u0Rs9Catw=w1680-h905"> <img src="https://lh6.googleusercontent.com/yxlaPoMPETkZHmPZ9AKeIY0d22JZSd2zgfw-1pHvPaYTGhRV0Zdls5BcPQ_nU4hY-iQV8-u0Rs9Catw=w1680-h905" width="350"> </a> | <a href="https://lh3.googleusercontent.com/dYPKJRoTZbxor2CVLSmw8UkzOGe8ygtMvyy1Yq97DEBRqlowpIGmceJiG3dY8WIByzc-QKtNI7mt9po=w1680-h905"><img src="https://lh3.googleusercontent.com/dYPKJRoTZbxor2CVLSmw8UkzOGe8ygtMvyy1Yq97DEBRqlowpIGmceJiG3dY8WIByzc-QKtNI7mt9po=w1680-h905" width="350"></a>

### Extended Bar Plot
The extended bay plot is designed to fit whole page width in a scientific reviewed publication and are generally drawn in an overall figures vertically stacked subplots representing the titration evolution.
#### Specific features
* bars individually identified by residue labels up to 100 labels (larger proteins get progressively summarized ticks)
* customizable x ticks colours

Extended Bar Plot | Full Picture of vertically stacked subplots
------------ | -------------
<a href="https://lh5.googleusercontent.com/jYou7yvYhWCVkYETqnJE3znlqZrQhL0mvreZFlnAhmt8mk6K1RsgYEZahj_8dBqk-geJYSbljgd2scU=w1680-h905"> <img src="https://lh5.googleusercontent.com/jYou7yvYhWCVkYETqnJE3znlqZrQhL0mvreZFlnAhmt8mk6K1RsgYEZahj_8dBqk-geJYSbljgd2scU=w1680-h905" width="350"> </a> | <a href="https://lh6.googleusercontent.com/VPV1L_YeVho8ajtl09hI5U-3QVdWAwA2K8MDhL6pP9DHqdk8PQ5GrpUHPFwZXpWi8AUxHb0JCT2J248=w1680-h905"><img src="https://lh6.googleusercontent.com/VPV1L_YeVho8ajtl09hI5U-3QVdWAwA2K8MDhL6pP9DHqdk8PQ5GrpUHPFwZXpWi8AUxHb0JCT2J248=w1680-h905" width="350"></a>

### Vertical Bar Plots
The vertical bar plot is designed to fit narrow spaces and column organization styles in a scientific reviewed publication and are generally drawn in an overall figures of horizontally stacked subplots representing the titration evolution.

Vertical Bar Plot | Full Picture of horizontally stacked subplots
------------ | -------------
<a href="https://lh6.googleusercontent.com/cXY3umuJcG7LdLIAK4ZLIq_okeh2zQZcEBt5etD2-EIl4NFJ_cXZcnnhB8Co5AwUKL6Y2CZR6Nd2ujE=w1680-h905"> <img src="https://lh6.googleusercontent.com/cXY3umuJcG7LdLIAK4ZLIq_okeh2zQZcEBt5etD2-EIl4NFJ_cXZcnnhB8Co5AwUKL6Y2CZR6Nd2ujE=w1680-h905" height="500"> </a> | <a href="https://lh3.googleusercontent.com/LbLmclWr3UAHBaWVEGn7CYvR3jNPY7CizDdI05Bm1hYbUaCff1b2Z0BiOoI6v9kEKvfjINgyN0HLzg0=w1680-h905"><img src="https://lh3.googleusercontent.com/LbLmclWr3UAHBaWVEGn7CYvR3jNPY7CizDdI05Bm1hYbUaCff1b2Z0BiOoI6v9kEKvfjINgyN0HLzg0=w1680-h905" width="350"></a>

## Residue Evolution Plots
Residue evolution plots represent the evolution of a given restraint over the whole titration for each individual residue. The generated figure is amasses one subplot for each residue in a *mxn* matrix. It is designed to fit a page width under the *Supporting Information* of a scientific manuscript. Individual plots can be cropped externally and used in specific figures of the main article body. The data represented this manner can be fit to a given equation.

#### General features
* Allows data fitting!
* all text and labels are customizable (font type, size and style)
* X and Y ticks and scales are customizable
* customizable colours:
  * shades
  * plot colour
  * fit colour
* customizable lines width
* identification of unassigned and 'lost' residues
  * 'lost' residues have no data point in plots

Residue Evolution Plot | Full Picture representing the whole protein
------------ | -------------
<a href="https://lh4.googleusercontent.com/YCD6ELbaHAB-B8NH4GOZ90MMmnBriStYqC9E82BT6W1LVfXfqSBfFMjIPmJceeXlqG6Magr2S72E5No=w1680-h905"> <img src="https://lh4.googleusercontent.com/YCD6ELbaHAB-B8NH4GOZ90MMmnBriStYqC9E82BT6W1LVfXfqSBfFMjIPmJceeXlqG6Magr2S72E5No=w1680-h905" width="350"> </a> | <a href="https://lh3.googleusercontent.com/dGpn6hAgccx7UCFOg3uSw3pisuWcsa--C3B4Npkkjjn5eE9U29rUaO0CtrtCQ4dA9rDsYL0FMB5xpaY=w1680-h905"><img src="https://lh3.googleusercontent.com/dGpn6hAgccx7UCFOg3uSw3pisuWcsa--C3B4Npkkjjn5eE9U29rUaO0CtrtCQ4dA9rDsYL0FMB5xpaY=w1680-h905" height="500"></a>

## Chemical Shift Scatter Plot
One of the most innovative plots of Farseer-NMR is the Chemical Shift Scatter plot: it translates to a plot the chemical shift evolution in the two observed dimensions (general 1H and 15N) for every residue separately. The generated figure is amasses one subplot for each residue in a *mxn* matrix. It is designed to fit a page width under the *Supporting Information* of a scientific manuscript. Individual plots can be cropped externally and used in specific figures of the main article body.

### General features
* all text and labels are customizable (font type, size and style)
* customizable colours:
  * colour of gradients
  * colour of shapes
  * colour of missing data points ('lost' residues')
* customizable points styles: list of ordered shapes or colour gradient circle.
* identification of unassigned and 'lost' residues
* external configurable rule (default to 0.01 ppm) that is centred at the origin

CSPs Scatter Plot | Full Picture representing the whole protein
------------ | -------------
<a href="https://lh6.googleusercontent.com/bsDtvBh5TbwN6Q3NHGQtuLMZOXWBIXhlY7zzoLCMD8x4avrIFPGoEflQSxYmvrmvgqfLiius5II17f4=w1680-h905"> <img src="https://lh6.googleusercontent.com/bsDtvBh5TbwN6Q3NHGQtuLMZOXWBIXhlY7zzoLCMD8x4avrIFPGoEflQSxYmvrmvgqfLiius5II17f4=w1680-h905" width="350"> </a> | <a href="https://lh6.googleusercontent.com/RSfRsGRnxoq3nc1Xf-9VwntyGJD15GAiEmaBNmdPMgLr0_z1I6QL_wSakQLu6GRvShVvKwwuPHKSNBo=w1680-h905"><img src="https://lh6.googleusercontent.com/RSfRsGRnxoq3nc1Xf-9VwntyGJD15GAiEmaBNmdPMgLr0_z1I6QL_wSakQLu6GRvShVvKwwuPHKSNBo=w1680-h905" height="500"></a>

## Chemical Shift Scatter Flower Plot
Following the idea of the Chemical Shift Scatter Plot, the *Flower* plot amasses all that information on a single plot. The spreading of the chemical shifts away from the centre resemble a flower petals, allowing to easily discriminate those affected residues and to group them according to their changing nature.

<a href="https://lh3.googleusercontent.com/SJR2ghYO2KgGAU-2pTqMx6Pr79BpF67YimQbQpWpJbUQW7psLtcWxQ4mU4KvyUdT2NJsvwNftbEO5Ps=w1680-h905"><img src="https://lh3.googleusercontent.com/SJR2ghYO2KgGAU-2pTqMx6Pr79BpF67YimQbQpWpJbUQW7psLtcWxQ4mU4KvyUdT2NJsvwNftbEO5Ps=w1680-h905" height="500"></a>