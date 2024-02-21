Mayo requires Qt &#8805; 5.14 and OpenCascade &#8805; 7.3.0

Supported compilers are GCC &#8805; 9 and LLVM/Clang &#8805; 6

Check your Debian-based system provides official packages at least for OpenCascade v7.3.0  
| Debian OS               | Supported OpenCascade  |
| ------------------------|------------------------|
| Ubuntu Focal(20.04LTS)  | OpenCascade v7.3       |
| Ubuntu Groovy(20.10)    | OpenCascade v7.4       |
| Ubuntu Hirsute(21.04)   | OpenCascade v7.5       |
| Ubuntu Impish(21.10)    | OpenCascade v7.5       |
| Ubuntu Jammy(22.04)     | OpenCascade v7.5       |
| Ubuntu Kinetic(22.10)   | OpenCascade v7.6       |
| Ubuntu Lunar(23.04)     | OpenCascade v7.6       |

See https://repology.org/project/opencascade-occt/versions for an overview of available packages.

Install OpenCascade libraries :
```
sudo apt install libocct-data-exchange-dev libocct-draw-dev
```

Install Qt5 libraries :
```
sudo apt install qtbase5-dev libqt5svg5-dev
```

Install Assimp library(optional) :
```
sudo apt install libassimp-dev
```


Get Mayo source code :
```
git clone https://github.com/fougue/mayo.git
```

Build Mayo out-of-source :
```
mkdir mayo-build && cd mayo-build
CASCADE_INC_DIR=`dpkg -L libocct-foundation-dev | grep -i "Standard_Version.hxx" | sed "s/\/Standard_Version.hxx//i"`
CASCADE_LIB_DIR=`dpkg -L libocct-foundation-dev | grep -i "libTKernel.so" | sed "s/\/libTKernel.so//i"`
ASSIMP_INC_DIR=`dpkg -L libassimp-dev | grep -i "version.h" | sed "s/\/version.h//i"`
ASSIMP_LIB_DIR=`dpkg -L libassimp-dev | grep -i "libassimp.so" | sed "s/\/libassimp.so//i"`
qmake ../mayo \
      CASCADE_INC_DIR=$CASCADE_INC_DIR \
      CASCADE_LIB_DIR=$CASCADE_LIB_DIR \
      ASSIMP_INC_DIR=$ASSIMP_INC_DIR   \
      ASSIMP_LIB_DIR=$ASSIMP_LIB_DIR
make -j`nproc`
```

Run Mayo :
```
./mayo
```