# Building PrBoom-Plus on macOS
This is a basic guide for building PrBoom-Plus for a x86_64 or arm64 macOS target using brew. 
## Configure brew
[brew](https://brew.sh) is a package manager for macOS and Linux. we will use it to download everything we need to build PrBoom-Plus.

To install it we need to run:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
On x86_64 machines, brew will be installed in `/usr/local/homebrew`.

On arm64 machines, brew will be installed in `/opt/homebrew`.
## Install Build Dependencies
Install cmake, SDL2 and additional dependencies for PrBoom-Plus:
```
brew install cmake pcre sdl2 sdl2_net sdl2_image sdl2_mixer fluid-synth portmidi mad dumb libvorbis
```
## Build PrBoom-Plus
Make a clone of the PrBoom-Plus Git repository:
```
git clone https://github.com/coelckers/prboom-plus.git
```
Prepare the build folder, generate the build system, and compile:
```
cd prboom-plus/prboom2
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
```
Note: Instead of `make`, consider using `make -j4` or `make -j$(nproc)` to speed up compiling.

The newly built binaries are located in the build folder.

## Collect DYLIB Files
Create a release folder next to the build folder and copy the Binaries and .wad files to it:
```
cd ..
mkdir release
cp ./build/prboom-plus ./release/prboom-plus
cp ./build/prboom-plus-game-server ./release/prboom-plus-game-server
cp ./build/*.wad ./release/
```

Install the "dylibbundler" program and use it to bundle the .dylib files:

```
brew install dylibbundler

cd ./release
dylibbundler -od -b -x ./prboom-plus -d ./libs/ -p @executable_path/libs
```


## Final Steps

Since this is a release build, it's customary to remove symbols from the binaries (and since we are changing the binary file, we will need to codesign it again):

```
strip ./prboom-plus ./prboom-plus-game-server
codesign --force --deep --preserve-metadata=entitlements,requirements,flags,runtime --sign - "./prboom-plus"
```
Finally, add the files to an archive with today's date:
```
zip -r ./prboom-plus-$(date +"%Y%m%d")-mac.zip . -x .\*
```