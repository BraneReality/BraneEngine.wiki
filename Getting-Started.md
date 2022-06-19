Hi there! If you're reading this you must want to help us work on Brane Engine. Happy to have you!

# Setting up
_Download it and then fix bugs until it works_ - What I want to say
## Cloning 
To clone the project, first, navigate the git bash to the directory that you want to put the project in, and then run these commands:
```
git clone https://github.com/WireWhiz/BraneEngine/
cd BraneEngine
git submodule update --init --recursive
```
This should download the project and external libraries.
## Building 
Currently, we use CMake as a build system so most modern IDEs will be able to detect that and configure themselves automatically. But if you want to build manually here are the windows commands. (If you're using Linux I assume you already know how to do this):
```
// For debug
mkdir debug-build 
cd debug-build
cmake -DCMAKE_BUILD_TYPE=Debug ..
// For release
mkdir debug-build 
cd debug-build
cmake -DCMAKE_BUILD_TYPE=Release ..
```