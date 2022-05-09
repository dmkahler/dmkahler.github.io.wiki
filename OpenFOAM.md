# Installing OpenFOAM on MacOS  
## Apple Silicon/M1/arm64  

### Download and compile  
OpenFOAM is provided as open source software.  You can compile the code on your own computer.  This will require several utilities.  
- Command line tools (part of XCode)
- - `xcode-select install`  
- [XQuartz](https://www.xquartz.org/), which can be downloaded and run as .dmg/.pkg.  
- [Homebrew](https://brew.sh) in the terminal, run the remote shell script: 
- - `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`  
- Use homebrew to install other utilities:  
- - `brew install boost`  
- - `brew install cgal`  
- - `brew install open-mpi`  
- - `brew install metis`  
- - `brew install scotch`  





### Option 2: Docker  
Download and install Docker:  
- https://docs.docker.com/engine/install/  
- https://docs.docker.com/desktop/mac/install/  


