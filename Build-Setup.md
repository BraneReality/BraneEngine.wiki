Hi there! If you're reading this you must want to help us work on Brane Engine. Happy to have you!

# Setting up
"_Download it and then fix bugs until it works_"
## Prerequisites 
It's recommended to install a python interpreter, as well as the LunarG Vulkan SDK. <br/>
https://www.python.org/downloads/ <br/>
https://www.lunarg.com/vulkan-sdk/ <br/>
## Downloading
To clone the project, first, navigate the git bash to the directory that you want to put the project in, and then run these commands:
```
git clone https://github.com/WireWhiz/BraneEngine/
cd BraneEngine
git submodule update --init --recursive
```
This will download the project and external libraries. 
## Building 
Currently, we use CMake as a build system so most modern IDEs will be able to detect that and configure themselves automatically. 
### Visual Studio
First, make sure that you have the "Desktop development with C++" package installed, with "C++ CMake tools for Windows" checked. As the project is a native CMake project this means that we don't have a visual studio project file. <br> To open the project, use the open local folder option from the launcher or File->Open->Folder from the main menu bar. VS should automatically detect the CMakeLists.txt and load in the build targets. 
You can then select them using the dropdown menu built into the run button.<br><br>
IMPORTANT when selecting a build target to run, make sure you chose the install version. The regular build version will not work as it won't have the required file structure.
### Clion
You will need to manually set the executable file for each of the four main targets, as we need to run the "installed" executables rather than the built executables. <br>
```
AssetServer:   $CMakeCurrentGenerationDir$\install\assetServer\AssetServer.exe
RuntimeServer: $CMakeCurrentGenerationDir$\install\runtimeServer\RuntimeServer.exe
BraneSurfer:   $CMakeCurrentGenerationDir$\install\braneSurfer\BraneSurfer.exe
BraneEditor:   $CMakeCurrentGenerationDir$\install\braneEditor\BraneEditor.exe
```
You will only need to set the executable directory as the installation command is automatically run on the building of a target.