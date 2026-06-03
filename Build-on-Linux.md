# How to build Reone on Linux

## 1. Install dependencies
### Debian or Ubuntu
```
sudo apt install --no-install-recommends -y \
  git cmake build-essential g++ \
  libboost-all-dev libsdl2-dev libsdl3-dev libglew-dev libopenal-dev libmad0-dev libwxgtk3.2-dev libgmock-dev \
  libavcodec-dev libavformat-dev libavutil-dev libswresample-dev libswscale-dev
```

### Fedora
```
sudo dnf group install "Development Tools"
sudo dnf install cmake boost-devel SDL3-devel glew-devel openal-soft-devel libmad-devel gmock-devel gtest-devel wxGTK3-devel ffmpeg-free-devel
```

## 2. Download repository **`reone`**
```
git clone https://github.com/modawan/reone
```

## 3. Run **`CMake`**
```
cd reone
cmake . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
```

## 4. Build
```
cmake --build build -j8
```

## 5. Run `launcher`
```
cd build/bin
./launcher
```
Choose the KOTOR game directory, then "Save Configuration".

<img alt="launcher window" src="Build-on-Linux/launcher.png" />

## 6. Run `engine`
```
cd build/bin
./engine
```
<img alt="engine window" src="Build-on-Linux/engine.jpg" />
