# Requirements
* gcc/g++
* cmake 2.6+
* SDL2-devel
* SDL2_ttf-devel
* libpng-devel
* SDL2_mixer-devel
* libjpeg-devel

To install/update these requirements (using apt, which is easier to use on Debian and Ubuntu-based systems), run the following in your Terminal:

```
sudo apt install build-essential libpng-dev libjpeg-dev make cmake cmake-data git libsdl2-dev libsdl2-doc libsdl2-gfx-dev libsdl2-gfx-doc libsdl2-image-dev libsdl2-mixer-dev libsdl2-net-dev libsdl2-ttf-dev -y -qq
```

# Building
```
git clone https://github.com/nxengine/nxengine-evo
cd nxengine-evo
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make
```

Look in the `/bin` folder for the compiled binaries, and the `/data` folder for additional data files.

Then, extract the assets from [Doukutsu.exe](https://www.cavestory.org/downloads/cavestoryen.zip) (Aeon Genesis version). Copy all contents of the `data` folder into the `nxengine-evo/data` and put
Doukutsu.exe into the project directory (`nxengine-evo`). Finally, in the project directory run
```
./build/nxextract
cd build
sudo make install
```