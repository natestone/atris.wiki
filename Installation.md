## 1 Installation

AtRIS has been tested under arch-linux. It should work equally well with other *nix systems. Windows functionality has not been tested.

## 1.1 Building and installing Geant4

5 years ago, the compilation and installation of Geant4 was rather complicated. Mostly due to the fact that a large number of libraries was necessary. The recent geant4 versions are shipping with most of the required libraries. Here, we describe how you can deploy geant4 so that you can compile and use AtRIS. Consider:

* Commands starting with HOSTNAME# have to be performed with super-user privileges
* Commands starting with HOSTNAME$ should be performed as a regular user
* _pacman_ is a package manager for archlinux and mandjaro, find out what your distribution requires (debian base: apt-get, slackware sbopkg, …)
* We are building geant4 in single threaded mode.
* from optional build options, we will only turn the following on:
   * **GEANT4_USE_GDML**, since AtRIS makes extensive use of the GDML format for the planetary specification.
   * **GEANT4_INSTALL_DATA**, to obtain the relevant interaction data.
   * Additional information about building possibilites can be found here [1)](https://web.archive.org/web/20220810013756/https://et-wiki.physik.uni-kiel.de/atris/installation#refnotes:links:1:note1) and here [2)](https://web.archive.org/web/20220810013756/https://et-wiki.physik.uni-kiel.de/atris/installation#refnotes:links:1:note2)
* To enable use of geometry reading/writing from GDML XML files, the Xerces-C++ headers and library >=3 must be installed, compiled against the C++11 Standard.
* The following is only a suggestion, please modify as necessary.

```
HOSTNAME$ su -                        #become root
HOSTNAME# pacman -S xerces-c          #install xerces-c
HOSTNAME# mkdir /geant4 & cd /geant4  #make /geant4 folder and change in to it. 
HOSTNAME# chown -R user /geant4       #make user the owner of the /geant4 directory
HOSTNAME# exit                        #return to normal user
HOSTNAME$ cd /geant4                  #change in to the new directory
# download the geant4 source code
HOSTNAME$ wget http://geant4.web.cern.ch/geant4/support/source/geant4.10.04.tar.gz #check if there are newer versions!
HOSTNAME$ tar -xf geant               #extract the source code
HOSTNAME$ ln -s geant4.10.04 source   #make a symbolic link from geant4.10.04 to source
HOSTNAME$ mkdir build install         #make build and install directories
HOSTNAME$ cd build                    #change in to the build director
# configure the build process:
HOSTNAME$ cmake -DCMAKE_INSTALL_PREFIX=/geant4/install -DGEANT4_USE_GDML=ON -DGEANT4_INSTALL_DATA=ON /geant4/source/
HOSTNAME$ make -j4                   #build geant4 with 4 threads
HOSTNAME$ make install               #install geant4
HOSTNAME$ source /geant4/install/bin/geant4.sh
```

* The last command is necessary to set up the environment variables so that we can compile and use AtRIS. It must be executed before each use in a new terminal. Alternatively, configure this via your .bashrc file.

**Distribution specific notes**
* The above instructions were made using the current branch of slackware 14.2
* On manjaro and arch, you need to install cmake and xerces-c. Both come with an AUR script for geant4 compilation. Make sure to enable **gdml** if you are using this script.


