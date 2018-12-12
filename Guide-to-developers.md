```
Updated: December 2018
Farseer-NMR version: +1.2.10
```

# Hello

The Farseer-NMR team salutes and thanks you for showing interest in contributing to the Farseer-NMR project!  
You may wish to read the [CONTRIBUTING](https://github.com/Farseer-NMR/FarSeer-NMR/blob/master/CONTRIBUTING.md) file before proceeding.  
  
Farseer-NMR was developed to be as modular as our imagination reaches. The core of the Farseer-NMR consists of a workflow that orchestrates the operations to be performed. At the end of each workflow operation line, a list of available routines is presented and, depending on the active flags from user configuration, those routines are executed.

The idea behind this implementation is such that, if a developer wants to add a new routines to that workflow line she/he just needs to add the new function call to the that list of routines.

Many of our workflow lines comply to such strategy, but not all of them do it yet. As the Farseer-NMR code evolves this documentation page will be updated accordingly to provide the guides for developers in the different parts of Farseer-NMR architecture.

# General considerations

## Keep updated to the latest

Be not afraid to update your code to the latest versions within the Python community. But keep an eye not to break backwards compatibility.

## Dependencies

Farseer-NMR opts for long-term stability, yet it is completely open for new methodologies. In this regard, rely as much as possible on larger and well stablishes projects for dependencies, and avoid those that are prone to change quickly and drastically in the future. For example:

- use  Python standard libraries whenever possible
- use `numpy` instead of `pandas` whenever possible, even if that requires more lines of code
- use `matplotlib` instead of other plotting libraries unless you are seeking for an exclusive feature

_page in pareparation_
