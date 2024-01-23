Mayo requires Qt &#8805; 5.14 and OpenCascade &#8805; 7.3.0

Supported compilers are GCC ≥ 9 and LLVM/Clang ≥ 6

Check your macOS system provides official packages at least for OpenCascade v7.3.0

Install OpenCascade libraries :
```
brew install opencascade
```

Install Qt5 libraries :
```
brew install qt@5
brew link qt@5 --force
```

Install Assimp library(optional) :
```
brew install assimp
```

Get Mayo source code :
```
git clone https://github.com/fougue/mayo.git
```

Build Mayo out-of-source :
```
mkdir mayo-build
cd mayo-build
CASCADE_BASE_DIR=`brew info opencascade | grep -E -i --only-matching --max-count=1 "^(/[a-z\.\-_0-9]+)+"`
ASSIMP_BASE_DIR=`brew info assimp | grep -E -i --only-matching --max-count=1 "^(/[a-z\.\-_0-9]+)+"`
qmake ../mayo \
      CASCADE_INC_DIR=$CASCADE_BASE_DIR/include/opencascade \
      CASCADE_LIB_DIR=$CASCADE_BASE_DIR/lib \
      ASSIMP_INC_DIR=$ASSIMP_BASE_DIR/include/assimp \
      ASSIMP_LIB_DIR=$ASSIMP_BASE_DIR/lib
make -j2
```

Run Mayo :
```
./mayo.app/Contents/MacOS/mayo
```