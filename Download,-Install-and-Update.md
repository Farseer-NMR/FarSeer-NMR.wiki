_Farseer-NMR runs on [Unix based systems](https://en.wikipedia.org/wiki/Unix). Attempting to run the current version under Windows machines will fail. Farseer-NMR has been built in its entirety using [Python](https://www.python.org/) libraries and we try to keep it up-to-date with the Python community. We expect to expand Farseer-NMR to other platforms soon, stay tunned :-)_ 

# Download and Updating

There are three different ways to keep the Farseer-NMR installation up do date. You can also choose between a daily build or a stable release.

## Cloning the daily build from the GitHub repository

The easiest way to access the latest version of Farseer-NMR (current daily build) is to directly clone it from the GitHub repository, that is, copying the Farseer-NMR project repository to a folder in your computer.

1. [Install Git in your computer](https://gist.github.com/derhuerst/1b15ff4652a867391f03) (if not yet).
1. Clone the repository.
    1. In your `Terminal` window, navigate to a folder of your choice and execute the command bellow to copy the current version of Farseer-NMR to your computer:
        1. `git clone https://github.com/joaomcteixeira/FarSeer-NMR`
1. Install the required Python libraries according to this tutorial.
1. To keep Farseer-NMR updated to the current version simply navigate to the Farseer-NMR folder and execute `git pull`, this will download the latest version.

## Download the daily build manually

1. Download and extract the compressed file of the latest daily build [here](https://github.com/joaomcteixeira/FarSeer-NMR.git).
1. Unpack the file in a folder of you convenience
1. Install the required Python libraries according to this tutorial.
1. To keep Farseer-NMR updated simply download the compressed file again and *replace* the old files in the Farseer-NMR folder on your computer. Do not delete the previous folder, instead replace the files, otherwise you will have to reconfigure the Python libraries again.

## Download the stable version

1. Download and extract the compressed file of the latest stable version [here](https://github.com/joaomcteixeira/FarSeer-NMR/releases).
1. Unpack the file in a folder of you convenience.
1. Install the required Python libraries according to this tutorial.
1. To keep Farseer-NMR updated simply download the compressed file again and *replace* the old files in the Farseer-NMR folder on your computer. Do not delete the previous folder, instead replace the files, otherwise you will have to reconfigure the Python libraries again.

# Installation

The installation of Farseer-NMR is simply a step to configure the required Python packages and is, therefore, independent of the Download and Updating steps. We provide ready-to-run scripts that will step up the Python environment for you.

To install Farseer-NMR firstly:

1. Follow the Download instructions.
1. In your Terminal emulator, navigate to the unpacked Farseer-NMR folder.
1. There are three different ways to install Farseer-NMR according to your system setup, choose the one that is more appropriate for you (see bellow).
1. After the installation step a `run_farseer.sh` script will be generated, [launch it to run Farseer-NMR](https://joaomcteixeira.github.io/FarSeer-NMR/#Running_Farseer-NMR).

### Setting up a Miniconda for Farseer-NMR

The easiest way to setup Farseer-NMR is to install a dedicated Miniconda distribution inside the Farseer-NMR main folder. This setup demands extra disk space (approximately 3GBs) but ensures that you can run Farseer-NMR independently from your Python installation setup. Do this with the following steps:

1. Give execution permissions to Linux_install_Miniconda.sh
```
chmod u+rwx Linux_install_Miniconda.sh
```
2. Run Linux_install_Miniconda.sh. This will install a Miniconda distribution with all libraries required to run Farseer-NMR.
```
./Linux_install_Miniconda.sh
```

### Creating a dedicated Anaconda environment

If you use [Anaconda](https://www.anaconda.com/download/) as your Python distribution you can try to run Farseer-NMR directly, most likely all the required libraries are already installed. Alternatively, if you do not want to change your main Anaconda Python environment, you can create a secondary [Anaconda environment](https://conda.io/docs/user-guide/tasks/manage-environments.html) dedicated to Farseer-NMR:

1. Give execution permissions to Linux_install_env.sh
```
chmod u+x Linux_install_env.sh
```
2. Run Linux_install_env.sh. This will create an Anaconda environment with all the required libraries to run Farseer-NMR inside the `envs` directory of your Anaconda installation.
```
./Linux_install_env.sh
```

### Installation for advanced users

If you are an advanced user who is proficient in manually managing your own installed Python libraries, you can get a list of the libraries required to run Farseer-NMR in the architecture respective `spec-files` in the [Documentation folder](https://github.com/joaomcteixeira/FarSeer-NMR/tree/master/Documentation). Afterwards, to create the run_farseer.sh file run:

```
./Linux_install_manual.sh
```

## Running Farseer-NMR

Before running Farseer-NMR, please read carefully the Installation section.

1. To run Farseer-NMR:
```
./run_farseer.sh
```

### Running without the GUI

A Farseer-NMR calculation run can be launched without the GUI interface. Nevertheless we advocate the use of the GUI version for all users, advanced and beginners. All implemented and functional features are available through the GUI. We advice the use of the command line version only for developers. Read further in section *III.d* of the [Documentation Manual](https://github.com/joaomcteixeira/FarSeer-NMR/blob/master/Documentation/Farseer-NMR_Documentation.pdf).