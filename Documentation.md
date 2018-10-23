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

We are currently migrating our [documentation PDF](https://github.com/Farseer-NMR/FarSeer-NMR/blob/master/Documentation/Farseer-NMR_Full_Documentation.pdf) to this online wiki page. Find in this page the most updated information and in the PDF file those that have not yet been migrated here.

# The Configuration File

The Farseer-NMR configuration file is a [JSON](https://en.wikipedia.org/wiki/JSON) file that contains all parameters that setup a run organized in several dictionaries. The file can be edited using the Farseer-NMR user interface but can be also edited manually using any text editor. Bellow a description of the `default_config.json` file that can be found in the `core` foder (_dictionaries can be found not necessarely in this order_):

```json
"fitting_settings": {
    "do_along_x": true, #trying
    "do_along_y": false,
    "do_along_z": false,
    "expand_missing_yy": false,
    "expand_missing_zz": false,
    "perform_comparisons": false
}
```
