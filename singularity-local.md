# Using JETSCAPE in a Singularity Container

### Install Singularity

If you already have Singularity installed on your local system, you can skip this step.
From a stand-alone Ubuntu/Debian Linux terminal (or from an Ubuntu/Debian Linux terminal running through the Windows 10 WSL2), enable the NeuroDebian repository from which Singularity can be installed.  Then install Singularity.  Further details are at: https://sylabs.io/guides/3.0/user-guide/installation.html

```
$ sudo wget -O- http://neuro.debian.net/lists/xenial.us-ca.full | sudo tee /etc/apt/sources.list.d/neurodebian.sources.list && \
    sudo apt-key adv --recv-keys --keyserver hkp://pool.sks-keyservers.net:80 0xA5D32F012649A5A9 && \
    sudo apt-get update

$ sudo apt-get install -y singularity-container

```

To check that Singularity was installed, check the version number with the following command:

```
$ singularity --version
```

### Install JETSCAPE in a Singularity Container

Create a Singularity container of JETSCAPE built from the Docker container available on Docker Hub.  Note that v1.4 does not refer to the version of JETSCAPE.  The versioning on Docker Hub is different.  Using the --sandbox flag creates the JETSCAPE Singularity container as a writable directory.  The directory name chosen here is jetbox.  You can create any directory name you prefer.

This command creates the Singularity container with the required software prerequisites to run JETSCAPE.
```
$ sudo singularity build --sandbox jetbox docker://jetscape/base:v1.4
```

Shell into the newly built container and navigate to the root of the container directory.  You can type pwd to see the path to your current location.
```
$ sudo singularity shell --writable jetbox
$ cd /
```

Create a directory called jetscape.  You can name this directory anything you like.  This is the place where we will install and compile JETSCAPE.  CD into that new directory and clone JETSCAPE.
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

Copy an .xml file used to run JETSCAPE from the config folder inside the container directory to your home folder (or any preferred location) outside the container.  You can rename myTest.xml to whatever you’d like.
```
$ cp jetbox/jetscape/JETSCAPE/config/jetscape_user_PP19.xml myTest.xml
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

### Run JETSCAPE On Your Local Machine

Enter the container without sudo privileges.  Then navigate to the build folder.  Then call the executable, passing in the path to the updated .xml file.
```
$ singularity shell jetbox
$ cd /jetscape/JETSCAPE/build
$ ./runJetscape /<path to your home directory>/myTest.xml
```
The output data file will have been created outside the container in your home directory.

### Optional Steps to Move the Singularity Container to a Remote Machine without Root Privileges

To upload the JETSCAPE Singularity container to a remote system, it would be best to convert the --sandbox directory to a .sif file.  A .sif file is a single compressed Singularity container.  Uploading .sif file will be faster and less cumbersome than uploading every file in the jetbox sandbox directory.  To create a .sif file from the jetbox container, enter the following on your local machine.  You can rename jet.sif to whatever you prefer but keep the .sif extension.
```
$ sudo singularity build jet.sif jetbox/
```

Use whichever FTP client you normally use to upload the jet.sif file to your user directory on the remote system.  Also upload or create the .xml file you’d like to use when executing JETSCAPE.  If your username and directory path is different on the remote system, update that line 7 of the .xml file you will use.
```
<outputfilename>/<path to your home directory on the remote>/test_out</outputFilename>
```

You may shell into the .sif container just as you could shell into the jetbox directory container on your local machine.
```
$ singularity shell jet.sif
$ cd /jetscape/JETSCAPE/build
$ ./runJetscape /<path to your home directory on the grid>/myTest.xml
```


