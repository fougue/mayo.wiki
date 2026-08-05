## Dependencies
The following tools are required:
* [Git for Windows](https://gitforwindows.org)
* [CMake](https://cmake.org/download)
* C++ 17 compiler(eg [Visual Studio](https://visualstudio.microsoft.com/fr/downloads))

The following libraries are required:
* [Qt](https://www.qt.io/download-qt-installer) &#8805; 5.14  
Note: Qt5 and Qt6 are both supported
* [OpenCascade](https://dev.opencascade.org/release) &#8805; 7.4.0  

The following libraries are optional:
* Assimp &#8805; 5.0  
  Assimp provides support of more mesh formats in Mayo(eg FBX, Collada, 3MF, ...)  
  See [Assimp Install instructions](https://github.com/assimp/assimp/blob/master/Build.md)  

## Preparation
Get latest Mayo source code from GitHub repository(command prompt):
````
git clone https://github.com/fougue/mayo.git
mkdir build-mayo
````

## Configuration process

On Windows the recommendation is to use *cmake-gui*, the cross-platform GUI tool provided by CMake:

![cmake-gui](https://github.com/fougue/mayo/blob/develop/doc/win_cmake_01.png)

Once Mayo source and build directories are entered then click on the **Configure** button to start configuration process. First step is to select the cmake generator further used to build Mayo. In this example "*Visual Studio 2022*" is selected:

![cmake-gui-generator](https://github.com/fougue/mayo/blob/develop/doc/win_cmake_02.png)

Click on **Finish** button. CMake then runs the first pass of configuration process and should report an error for Qt not being found:

![cmake-gui-Qt-error](https://github.com/fougue/mayo/blob/develop/doc/win_cmake_03.png)

Specify a value for the `QT_DIR` variable which is the path to Qt cmake config files:

![cmake-gui-QT_DIR](https://github.com/fougue/mayo/blob/develop/doc/win_cmake_04.png)

Click on **Configure** button. CMake runs the configuration process again, this time an error for OpenCascade location is reported:

![cmake-gui-OpenCascade-error](https://github.com/fougue/mayo/blob/develop/doc/win_cmake_05.png)

Specify a value for the `OpenCASCADE_DIR` variable. On Windows this is the base path to OpenCascade(the folder containing file `env.bat`):

![cmake-gui-OpenCASCADE_DIR](https://github.com/fougue/mayo/blob/develop/doc/win_cmake_06.png)

Click on **Configure** button, CMake now can finish the configuration process(there should be no error)

Click on **Generate** button so CMake creates(generates) the files to build Mayo. If some "Visual Studio" generator was selected then simply click on **Open Project** button to open `mayo.sln` in Visual Studio.

Make sure in Visual Studio to enable the "Multi-processor Compilation" flag for the mayo project:

![msvc-multiprocessor-build](https://github.com/fougue/mayo/blob/develop/doc/win_msvc_mp.png)
