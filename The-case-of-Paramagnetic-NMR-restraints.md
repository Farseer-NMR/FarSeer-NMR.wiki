# DRAFT


#### Analysis of PRE-detected contacts in IDRs using the novel $\Delta$PRE mapping {.unnumbered}

Classic PRE profiles of IDRs are still a valuable tool, but their reach is
limited to quantitative and low resolution information unless painstakingly
modeled as explained in section **??** of the introduction. Such an analysis
would also require more complex experimental set ups and presumably data from
complementary techniques. However, a study like this thesis already requires a
large number of mutants and constructs and hence the amount of experimental work
would scale dramatically. So, there is a trade-off between the model accuracy
and the scope of the study. The optimal point here is to maximize the quality of
the information obtained from relatively simple experiments in a wide variety
of constructs.

As in the previous sub-section, the random coil model is taken as an abstract
but robust featureless reference. The analysis done here many times depends on
comparing low resolution PRE profiles from different samples, with an emphasis
in how they differ from the random coil simulation. Hence, I developed a data
processing method that would permit to focus on the deviations and facilitate
contrast. The approach was to calculate the differences between predicted and
experimental intensity ratios (here termed **$\Delta$PRE**) to focus on bias,
and then apply a smoothing function to reduce noise while keeping the general
trends.

Gaussian smoothing is typically used in image processing to reduce noise at the
cost of detail[^5]. Mathematically, the procedure is a convolution of the
sequence-ordered $\Delta$PRE values with a Gaussian kernel. The advantage of
Gaussian-shaped over other kind of filters such as a box (i.e., a rolling mean
average) is that they have optimal frequency response, therefore noise
elimination is more consistent and high frequency features are preserved. Filter
size and spread are used-defined and permit adjustment of noise elimination and
level of detail left (see figure \ref{plt_DeltaPRE_filters}). I decided to use
the convolution routines included in the Astropy Python package
[@Robitaille2013]. An advantage of this particular implementation is that
missing values can be interpolated (up to certain extent, depending on filter
size), so the curve obtained is more complete than the original set. Although
purely aesthetical, since no new information is introduced, this contributes to
a better visualization.

    Figure 5: A)FT of a box and a kernel filter to show the oscillations using
    the box. http://homepages.inf.ed.ac.uk/rbf/HIPR2/gsmooth.htm B) Effect of
    different kernel sizes and spreads on a dummy set. Mention that chosen
    values are s=7, STD=1

[^5]: Accordingly, the method is also termed Gaussian blurring.

The resulting plots showing the raw $\Delta$PRE values and the smoothed curve
are called **$\Delta$PRE profiles**. These plots directly report on long range
contacts with the paramagnetic tag in the form of conformational bias from the
random coil reference. They can be easily transformed into 1D heat maps that
display the contact sites in a intensity color scale along the sequence. This
representation mode is specially useful when comparing a large collection of
$\Delta$PRE profiles from different constructs. An example on how these plots
are constructed is shown in figure \ref{plt_DeltaPRE_example}.

    Figure 6: Example of how ΔPRE plots and heatmaps are calculated. 
