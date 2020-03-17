To run JETSCAPE, you will need to install several software pre-requisites, and then build JETSCAPE.

### Recommended Installation

We recommend to [install JETSCAPE](https://github.com/JETSCAPE/JETSCAPE/tree/master/docker) and its pre-requisities using Docker.

### Manual Installation (not recommended)

Please see the instructions [here](https://github.com/JETSCAPE/JETSCAPE/wiki/Manual-Installation).

### External packages

To run certain external software (MUSIC, CLVisc, SMASH), you will need to explicitly download them, 
and you may need to re-run `cmake` with specific command-line options.
Scripts to download and install the external packages are provided in `external_packages/`. 
Please see [external packages](https://github.com/JETSCAPE/JETSCAPE/tree/master/external_packages) for full details.

The available cmake options are:
```
cmake .. -DUSE_MUSIC=ON -DUSE_ISS=ON -DUSE_FREESTREAM=ON -DUSE_SMASH=ON -DUSE_CLVISC=ON
```