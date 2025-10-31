# Build & Run (detailed)

This page lists more detailed build instructions and common troubleshooting steps.

1) Install dependencies
- On Ubuntu (example placeholders — replace with your project's actual libs):
```bash
sudo apt update
sudo apt install build-essential cmake libasound2-dev libportaudio2 libportaudio-dev libglfw3-dev
```

- On macOS (Homebrew):
```bash
brew install cmake portaudio glfw
```

2) Dependency manager (optional)
- Using vcpkg:
```bash
git clone https://github.com/microsoft/vcpkg.git
./vcpkg/bootstrap-vcpkg.sh
./vcpkg/vcpkg install <list-of-deps>
cmake .. -DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake
```

3) Build tips
- Use Ninja generator for faster incremental builds:
```bash
cmake -G Ninja .. -DCMAKE_BUILD_TYPE=Debug
ninja
```

4) Running with sanitizers (Linux/macOS)
- To detect UB and memory errors:
```bash
cmake .. -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined" -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined"
cmake --build .
```

5) Packaging & release
- Add brief packaging instructions (e.g., create zip/tar, Windows .exe installer, macOS .dmg) when you have a release pipeline.

Common errors
- "Could not find PortAudio": ensure headers and libraries are installed and CMake find_modules are configured.
- "Undefined symbol at run": check library linkage order and runtime library search paths (LD_LIBRARY_PATH/DYLD_LIBRARY_PATH on macOS).