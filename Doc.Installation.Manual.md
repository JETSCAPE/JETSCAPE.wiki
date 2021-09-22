### Prerequisites

If you prefer to manually install the pre-requisites, please see the instructions for [macOS](https://github.com/JETSCAPE/JETSCAPE/wiki/Manual-installation:-macOS-prerequisites)
or [Linux](https://github.com/JETSCAPE/JETSCAPE/wiki/Manual-installation:-Linux-prerequisites).

### Building JETSCAPE

Clone JETSCAPE:

    git clone https://github.com/JETSCAPE/JETSCAPE.git

Build JETSCAPE:

    cd JETSCAPE
    mkdir build
    cd build
    cmake ..
    make -j4     # Builds using 4 cores; adapt as appropriate