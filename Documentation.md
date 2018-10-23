```diff
- Farseer-NMR is under strong development:
- new features will be added and interfaces may change.
- Please expect changes in this Documentation as the program naturally evolves.
+ current version: 1.2.8
```

# Index

1. [Documentation PDF](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Documentation#documentation-pdf)
1. [The Configuration File](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Documentation#the-configuration-file)

# Documentation PDF

We are currently migrating our [documentation PDF](https://github.com/Farseer-NMR/FarSeer-NMR/blob/master/Documentation/Farseer-NMR_Full_Documentation.pdf) to this online wiki page. Find in this page the most updated information and in the PDF file all the information that has not yet been covered here.

# The Configuration File

The Farseer-NMR configuration file is a [JSON](https://en.wikipedia.org/wiki/JSON) file that contains all parameters that setup a run organized in several dictionaries. The file can be edited using the Farseer-NMR user interface (we advise this method), but can be also edited manually using any text editor. Bellow a description of the `default_config.json` file that can be found in the `core` folder (_dictionaries can be found not necessarily in this order_):

## calculation settings

Calculation settings are controlled by the `fitting_settings` dictionary and control the flow of the calculation run and main operations to be performed on the Farseer-NMR Cube:

```
"fitting_settings": {
    "do_along_x": true,  # analyse along Farseer-NMR cube X axis.
    "do_along_y": false,  # analyse along Farseer-NMR cube Y axis.
    "do_along_z": false,  # analyse along Farseer-NMR cube Z axis.
    "expand_missing_yy": false,  # search for missing residues along Y axis.
    "expand_missing_zz": false,  # search for missing residues along Z axis.
    "perform_comparisons": false  # perform stacking comparisons
}
```

## fasta_settings

Configures how FASTA files will be read:

```
"fasta_settings": {
        "FASTAstart": 1,  # the FASTA sequence starting number (can be negative)
        "applyFASTA": false  # if apply FASTA information to the calculation
    },
```

## general_settings

As the name implies sets up general settings of the run `;-)`:

```
"general_settings": {
        "chimera_att_select_format": ":",  # selection format for the Chimera Attribute Files
        "fig_dpi": 300,  # figure plot dpis
        "fig_file_type": "pdf",  # figure plot file type
        "fig_height": 11.69,  # figure plot height
        "fig_width": 8.69,  # figure plot width
        "has_sidechains": false,  # Do your peaklists contain sidechain information?
        "use_sidechains": false,  # Do you wish to analyse the sidechain information in your peaklists?
        "output_path": "",  # where the output will be written
        "spectra_path": ""  # where the spectra folder will be written or loaded
    },
```

## parameter settings

`PosF1_settings`, `PosF2_settings`, `csp_settings`, `Volume_ratio_settings`, `Height_ratio_settings` and `pre_settings` ([10.1016/j.str.2017.02.011](https://linkinghub.elsevier.com/retrieve/pii/S0969-2126(17)30042-4)):

```
"csp_settings": {
    "cs_missing": "prev",  # how missing residues will be represented in Bar plots
    "csp_res4alpha": 0.14,  # the default normalization Alpha value to calculate CSPs
    "csp_res_exceptions": {"G": 0.2},  # exceptions to the general alpha values
    "calccol_name_CSP": "CSP",  # column name to register the output
    "calcs_CSP": true,  # flag true/false to execute calculation
    "yy_label_CSP": "CSPs (ppm)",  # Y axis label in plots
    "yy_scale_CSP": 0.3  # Y axis scale
},
"PosF1_settings": {
    "calccol_name_PosF1_delta": "H1_delta",  # column name to register the output
    "calcs_PosF1_delta": false,  # flag true/false to execute calculation
    "yy_label_PosF1_delta": "ppm",  # Y axis label in plots
    "yy_scale_PosF1_delta": 0.2  # Y axis scale
},
"PosF2_settings": {
    "calccol_name_PosF2_delta": "N15_delta",  # column name to register the output
    "calcs_PosF2_delta": false,  # flag true/false to execute calculation
    "yy_label_PosF2_delta": "ppm",  # Y axis label in plots
    "yy_scale_PosF2_delta": 2  # Y axis scale
},
"Volume_ratio_settings": {
    "calccol_name_Volume_ratio": "Vol_ratio",  # column name to register the output
    "calcs_Volume_ratio": false,  # flag true/false to execute calculation
    "yy_label_Volume_ratio": "Vi/V0",  # Y axis label in plots
    "yy_scale_Volume_ratio": 1.1  # Y axis scale
},
"Height_ratio_settings": {
    "calccol_name_Height_ratio": "Height_ratio",  # column name to register the output
    "calcs_Height_ratio": false,  # flag true/false to execute calculation
    "yy_label_Height_ratio": "Hi/H0",  # Y axis label in plots
    "yy_scale_Height_ratio": 1.1  # Y axis scale
},
"pre_settings": {
    "apply_PRE_analysis": false,  # flag true/false to execute calculation
    "gauss_x_size": 7,  # the Gaussian window size for PRE smoothed curve
    "gaussian_stdev": 1  # the standard deviation for PRE smoothed curve
},
```

## plotting flags

Plotting flags control which plots will be draw for each parameter activated.

```
"plotting_flags": {
    "do_ext_bar": true,  # Extended Bar plot
    "do_comp_bar": false,  # Compacted Bar plot
    "do_vert_bar": false,  # Vertical Bar Plot
    "do_res_evo": false,  # Residue Evolution plot
    "do_cs_scatter": false,  # Chemical Shift Scatter Plot
    "do_cs_scatter_flower": false,  # Chemical Shift Scatter Flower plot
    "do_DPRE_plot": false,  # DeltaPRE plot
    "do_heat_map": false  # DeltaPRE Heatmap plot
    }
```

## plotting settings

Every visual detail in a Farseer-NMR plot can be configured via the config.json file _(and if not let us know to implement `;-)`)_. Bellow you find which dictionaries control which plots. Parameters inside dictionaries are self explanatory.

### Bar Plot Settings

Bar plots are configured by three dictionaries that share the following hierarchy:

```
- series_plot_settings
    - bar_plot_settings
        - extended_bar_settings # Extended Bar plot
        - compact_bar_settings # Compacted Bar plot
        - vert_bar_settings # Vertical Bar Plot
```

### Residue Evolution plots

Residue evolution plots are configured by two dictionaries that share the following hierarchy:

```
- revo_settings
    - res_evo_settings  # Residue Evolution plot
    - cs_scatter_settings  # Chemical Shift Scatter Flower plot
```

### DeltaPRE plots

Delta PRE plots are configured by two dictionaries that share the following hierarchy:

```
- series_plot_settings
    - DPRE_plot_settings
    - heat_map_settings
```

### other plots

Chemical Shift Scatter Flower is configured by `cs_scatter_flower_settings` dictionary.

## experimental setup

The Farseer-NMR experimental setup is configured by the following dictionaries: `peaklists`, `experimental_dataset` and `conditions`. These configure the `Experimental Tree` as displayed in the GUI and are the basis that define how the `spectra` folder will be created. These dictionaries serve only GUI purposes and are not necessary to run Farseer-NMR from the command line; but can, and should, be used for traceability purposes. Find bellow an example:

```
"experimental_dataset": {
        "298K": {
            "protein_1": {
                "reference": "peaklist_1",
                "ligand_1": "peaklist_2"
            }
        }
    },
    "peaklists": {
        "peaklist_1": "/home/user/my_peaklists/peaklist_1.csv",
        "peaklist_2": "/home/user/my_peaklists/peaklist_2.csv"
    },
    "conditions": {
        "x": [
            "reference",
            "ligand_1"
        ],
        "z": [
            "298K"
        ],
        "y": [
            "protein_1"
        ]
    }
```

## fasta file list

Lists the .fasta files that will be used for the calculation run if requested. This dictionaries serves only GUI purposes and are not necessary to run Farseer-NMR from the command line; but can, and should, be used for traceability purposes. Find bellow an example (following the example above):

```
"fasta_files": {
        "protein_1": "home/user/my_fasta/protein_1.fasta"
        }
```

## PRE file list

Lists the .pre files containing the theoretical PRE profile that will be used for the calculation run if requested. This dictionaries serves only GUI purposes and are not necessary to run Farseer-NMR from the command line; but can, and should, be used for traceability purposes. Find bellow an example (following the example above):

```
"pre_files": {
        "protein_1": "home/user/my_pre/protein_1.pre"
        }
```

