_Farseer-NMR runs on [Unix based systems](https://en.wikipedia.org/wiki/Unix). Attempting to run the current version under Windows machines will fail. Farseer-NMR has been built in its entirety using [Python](https://www.python.org/) libraries and we try to keep it up-to-date with the Python community. We expect to expand Farseer-NMR to other platforms soon, stay tuned :-)_

1. [Downloading and Updating](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#download-and-updating)
    1. [Cloning](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#cloning-the-running-build-from-the-github-repository-preferred-practice)
    1. [Manual Download](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#download-the-running-build-manually)
    1. [Download Release](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#download-the-stable-version)
1. [Installation](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#installation)
    1. [Anaconda Environment](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#creating-a-dedicated-anaconda-environment)
    1. [Miniconda](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#setting-up-a-miniconda-for-farseer-nmr)
    1. [For advanced users](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#installation-for-advanced-users)
1. [Running](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#running-farseer-nmr)
    1. [without the GUI](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Download,-Install-and-Update#running-without-the-gui)


# Download and Updating

There are two types of versions of Farseer-NMR that you can use: 1) the current build, that has the latest bug corrections and improvements and 2) the regular release, that is published periodically after a given amount of changes are produced. Both types are production ready and all Farseer-NMR versions are tagged with a version number from which the user can refer to.

## Cloning the running build from the GitHub repository (preferred practice)

The easiest way to access the latest version of Farseer-NMR (current running build) is to directly clone it from the GitHub repository, that is, copying the Farseer-NMR project repository to a folder in your computer.

1. [Install Git in your computer](https://gist.github.com/derhuerst/1b15ff4652a867391f03) (if not yet).
1. Clone the repository.
    1. In your `Terminal` window, navigate to a folder of your choice and execute the command bellow to copy the current version of Farseer-NMR to your computer:
        1. `git clone https://github.com/Farseer-NMR/FarSeer-NMR`
1. Install the required Python libraries according to the tutorial bellow.
1. To keep Farseer-NMR updated to the latest version simply navigate to the Farseer-NMR folder and execute `git pull`, this will download the latest version.

## Download the running build manually

1. Download and extract the compressed file of the latest daily build [here](https://github.com/Farseer-NMR/FarSeer-NMR.git).
1. Unpack the file in a folder of you convenience.
1. Install the required Python libraries according to the tutorial bellow.
1. To keep Farseer-NMR updated simply download the compressed file again and *replace* the old folders in the Farseer-NMR main folder in your computer. Do not delete the additional folders and files that are created during the Python library installation.

## Download a release

Regular releases are published everytime after a certain amount of corrections or improvements are performed; normally, each release denotes a milestone achievement.

1. Download and extract the compressed file of the latest published release [here](https://github.com/Farseer-NMR/FarSeer-NMR/releases).
1. Unpack the file in a folder of you convenience.
1. Install the required Python libraries according to the tutorial bellow.
1. To keep Farseer-NMR updated simply download the compressed file again and *replace* the old folders in the Farseer-NMR main folder in your computer. Do not delete the additional folders and files that are created during the Python library installation.

# Installation

The installation of Farseer-NMR is simply a step to configure the required Python packages, environment and path and is, therefore, independent of the Download and Updating steps. We provide ready-to-run scripts that perform this tasks automatically.

**To install Farseer-NMR firstly:**

1. Follow the Download instructions.
1. In your Terminal emulator, navigate to the Farseer-NMR folder.
1. We provide different installation scripts and instructions, simply, execute the one that is more appropriate to you and your system.


### Creating a dedicated Anaconda environment

If you use [Anaconda](https://www.anaconda.com/download/) as your Python distribution you can easily install a dedicated [Anaconda environment](https://conda.io/docs/user-guide/tasks/manage-environments.html) for Farseer-NMR - this is the easiest way to configure the required Python libraries. Using environments ensures the integrity of the software and its dependencies.

1. Give execution permissions to Linux_install_env.sh
```
chmod u+x Linux_install_env.sh
```
2. Run Linux_install_env.sh. This will create an Anaconda environment with all the required libraries to run Farseer-NMR inside the `envs` directory of your Anaconda installation.
```
./Linux_install_env.sh
```

### Setting up a Miniconda for Farseer-NMR

If you do not use Anaconda as your Python package manager or you do not want to alter it anyhow, then you can download and install a dedicated Miniconda distribution inside the Farseer-NMR main folder. This setup demands extra disk space (approximately 3GBs) but ensures that you can run Farseer-NMR independently from your Python installation setup. Do this with the following steps:

1. Give execution permissions to Linux_install_Miniconda.sh
```
chmod u+rwx Linux_install_Miniconda.sh
```
2. Run Linux_install_Miniconda.sh. This will install a Miniconda distribution with all libraries required to run Farseer-NMR.
```
./Linux_install_Miniconda.sh
```

### Installation for advanced users

If you are an advanced user proficient in manually managing your own installed Python libraries, you can get a list of the libraries required to run Farseer-NMR in the `spec-files` inside the [Documentation folder](https://github.com/Farseer-NMR/FarSeer-NMR/tree/master/Documentation). Afterwards, to create the Farseer-NMR execution files simply run:

```
./Linux_install_manual.sh
```

You may wish to manually edit the execution scripts afterwards according to your system preferences.

## Running Farseer-NMR

Before running Farseer-NMR, please read carefully the Installation section. After the installation step two files will be generated: the `run_farseer.sh` (GUI interface) and the `exec_farseer_commandline.sh` (command line based). We strong encourage you to used the GUI interface, try `./run_farseer.sh` first ;-)

### Running without the GUI

You can run a Farseer-NMR calculation without using the GUI from a previously configured `config.json` file and `spectra` folder. Nevertheless, we advocate the use of the GUI version for all users, advanced and beginners. To execute Farseer-NMR from the command line, proceed as follows:

1. Setup your configuration file manually.
    1. copy the `default_config.json` file from the `core` folder to the folder where you wish to perform your calculation.
    1. edit the file with your favourite text editor, the file contains several dictionaries with all the options possible to set up. Find a full description of the `default_config.json` file [here](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Documentation#the-configuration-file) and alter it accordingly to your needs.
1. Setup the `spectra` folder according to [these instructions](https://github.com/Farseer-NMR/FarSeer-NMR/wiki/Documentation#the-spectra-folder).
1. Execute Farseer-NMR with the following command `./exec_farseer_commandline.sh <CONFIG.JSON> [PATH_TO_SPECTRA_FOLDER]`, where:
    1. `<CONFIG.JSON>` is the path to your configuration file
    1. `[PATH_TO_SPECTRA_FOLDER]` is an optional parameter to identify the path to the `spectra` folder. If not giving Farseer-NMR will look for `spectra_path` parameter in the configuration file, if not present will take the current folder.
   

