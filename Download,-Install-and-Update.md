```
Updated: December 2018
Farseer-NMR version: +1.3.0
```

# Index

1. [Support](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#support)
1. [Download](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#download)
1. [Install](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#install)
1. [Update](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#update)
1. [Troubleshooting](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#troubleshooting)
1. [Running Farseer-NMR](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#running-farseer-nmr)

# Support

Farseer-NMR is fully supported for GNU/Linux 32 and 64-bits and MacOS 64-bits with high resolution screens, and partially for Windows 64-bits.

_Note for Windows users:_ after installation you may wish to read [here](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Documentation#running-on-windows) to understand how to run Farseer-NMR on Windows. It's very easy but non-obvious.

Farseer-NMR has been built in its entirety using [Python](https://www.python.org/) libraries and we try to keep it up-to-date with the Python community. For additional support please contact us at farseer-nmr@googlegroups.com.

# Download

- **Download the latest version of Farseer-NMR [here](https://github.com/Farseer-NMR/FarSeer-NMR/archive/master.zip)**.
- View the GitHub repository [here](https://github.com/Farseer-NMR/FarSeer-NMR) - __for developers__.
- If you specifically require an older version, please go through the **release** page [here](https://github.com/Farseer-NMR/FarSeer-NMR/releases) - older versions may not necessarily follow this installation tutorial.

# Install

The installer of Farseer-NMR is compatible with Python 2.7 and 3.x series - it is expected to work in any system with one of these Python versions installed. *Avoid using space named paths:* use `my_folder` instead of `my folder`, this can hinders Farseer-NMR installation.

Simply run the command bellow and follow the given instructions:

```
python install_farseernmr.py
``` 

There are two installation routines: _automatic_ and _manual_.  
- The **automatic** (recommended) option will install a [Miniconda](https://conda.io/miniconda.html) distribution in the Farseer-NMR folder with all the required Python libraries, this Miniconda installation will not conflict with your system's Python installation. Also, the executable files will be configured accordingly.
- The **manual** installation will create TEMPLATE executable files. You should manually configure all the required Python libraries for Farseer-NMR as well as the compatibility between the executable files and those Python libraries, for example via _shebangs_. You can use the `farseernmr.yml` file inside the `install` folder to guide you in the required Python dependencies.

The installation option will create an `install.log` file. If you have doubts to not hesitate in contacting us to farseer-nmr@googlegroups.com and provide the `install.log` file.

# Update

If the installation process completes successfully, a `farseer_update` file will be created inside the `bin` folder. Simply run this executable file to update Farseer-NMR to the latest version.

If the updater fails please mail us (farseer-nmr@googlegroups.com) with the `update.log` file. At any time you can remove the Farseer-NMR folder and reinstall Farseer-NMR again following the [Download](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#download) and [Installation](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#instal) sections.

# Troubleshooting

## GUI displaying badly

The current GUI was optimized to high resolution screens. It will fail to display properly on low resolution screens.

Some MacOSX users have experienced bad GUI display on small sized yet high resolution retina screens.

We are very thankful for your patient and we are working hard to solve this GUI issue as soon as possible.

## PyQt GUI not launching

Some Linux users have experienced the following error:

```
This application failed to start because it could not find or load the Qt platform plugin "xcb"
in "".

Available platform plugins are: minimal, offscreen, xcb.

Reinstalling the application may fix this problem.
```

**Solution:** add the following to the beginning of your `.bashrc` file or terminal env: 

```
"LD_LIBRARY_PATH=/usr/lib"
```

# Running Farseer-NMR

Now that you have installed Farseer-NMR, checkout [here](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Documentation#running-farseer-nmr) how to run it `;-)`.

