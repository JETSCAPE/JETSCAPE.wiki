# Instructions for Installing and Running JETSCAPE on a HPC Grid

These instructions are specifically for installing JETSCAPE using Singularity on an HPC grid where the user does not have root privileges.  It is assumed that Singularity is already installed and available on the HPC and that the user has logged into an interactive Linux shell.

### Load the Singularity Module
This step might not be necessary if Singularity is loaded by default on your specific HPC system.
```
$ module load singularity
```

To check that Singularity is available, check the version number with the following command:
```
$ singularity --version
```

### Install JETSCAPE Using a Singularity Container

This command creates the Singularity container with the required software prerequisites to run JETSCAPE.
```
$ singularity build jet.sif docker://jetscape/base:v1.4
```

Shell into the newly built container and navigate to your HPC account home directory.  You can type pwd to see the path to your current location. The command **cd /** brings you to the root level of your HPC account folder structure.  From there, you can navigate to your HCP account home folder. 
```
$ singularity shell jet.sif
$ cd /<path to your HPC account home folder>
```

Your HPC account home directory is automatically mounted and reachable from inside the Singularity container.  However, since your home directory is a location outside the container, you can clone the JETSCAPE code to a folder in your home directory. 
```
$ mkdir /jetscape
$ cd jetscape
git clone https://github.com/JETSCAPE/JETSCAPE.git
```

CD into the cloned repository.  Create a directory called build.  CD into the build directory and build JETSCAPE.
```
$ cd JETSCAPE
$ mkdir build
$ cd build
$ cmake ..
$ make -j4  # Builds using 4 cores; adapt as appropriate
```

When the build is complete, exit the Singularity container.
```
$ exit
```

### Prepare A Sample Configuration File

Copy an .xml file used to run JETSCAPE from the config folder inside the JETSCAPE directory to your home folder (or any preferred location) outside the container.  You can rename myTest.xml to whatever you’d like.
```
$ cp <path to config folder>/config/jetscape_user_PP19.xml myTest.xml
```

Use whichever text editor you like to change line 7 of the .xml file.
The original line is:
```
<outputfilename>test_out</outputFilename>
```

Update this to include the path of your home directory (outside of the container).  Save and close the updated .xml file.
```
<outputfilename>/<path to your home directory>/test_out</outputFilename>
```

### Run JETSCAPE 

Enter the container.  Then navigate to your JETSCAPE installation’s build folder.  Then call the executable, passing in the path to the updated .xml file.
```
$ singularity shell jet.sif
$ cd /<path to your JETSCAPE installation’s build folder>
$ ./runJetscape /<path to your home directory>/myTest.xml
```

The output data file will have been created outside the container in your home directory.
