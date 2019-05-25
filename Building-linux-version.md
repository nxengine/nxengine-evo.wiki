# requirements
* gcc/g++
* cmake 2.6+
* SDL2-devel
* SDL2_ttf-devel
* libpng-devel
* SDL2_mixer-devel

The following should be run in terminal to install/update the software and libraries needed for building (using apt, which is easier to use on Debian and Ubuntu based systems):
```
sudo apt install build-essential libpng-dev make cmake cmake-data git libsdl2-dev libsdl2-doc libsdl2-gfx-dev libsdl2-gfx-doc libsdl2-image-dev libsdl2-mixer-dev libsdl2-net-dev libsdl2-ttf-dev -y -qq
```

# building
```
git clone https://github.com/nxengine/nxengine-evo
cd nxengine-evo
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make
```

Produced binaries are in /bin folder of sourcetree
The additional /data files are compiled to the /data folder of sourcetree