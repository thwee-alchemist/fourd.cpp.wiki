# Building
Follow the steps below to build fourd.cpp:

1. git clone https://github.com/emscripten-core/emsdk.git
1. cd emsdk
1. git pull
1. emsdk install latest
1. emsdk activate latest
1. ./emsdk_env.bat
1. cd ..
1. git clone https://github.com/thwee-alchemist/fourd.cpp.git
1. cd fourd.cpp
1. pip install scons
1. git clone https://github.com/vancegroup/gmtl.git
1. cd gmtl
1. scons install --prefix=C:\path\to\fourd.cpp\gmtl_folder
1. cd ..
1. Install gnu make
1. Download https://astuteinternet.dl.sourceforge.net/project/gnuwin32/make/3.81/make-3.81.exe
1. Run make-3.81.exe (This should work with any other version, it's just the one I used)
1. Add the Gnu32Win bin folder to your path. 
1. emmake make from_scratch

The necessary files will be in the build folder.

May 19, 2019