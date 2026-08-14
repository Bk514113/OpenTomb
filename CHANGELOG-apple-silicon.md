Apple Silicon (arm64) build support

What changed
- Added an option TARGET_APPLE_SILICON to the top-level CMakeLists.txt
- When building on macOS or when TARGET_APPLE_SILICON is set, CMAKE_OSX_ARCHITECTURES is set to arm64
- Ensures CMAKE_OSX_DEPLOYMENT_TARGET defaults to 10.14 if not provided

How to build (locally on macOS with CMake installed):

1. Configure and build (out-of-source):
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=arm64
   cmake --build build --config Release

2. Verify architecture of the built binary (example):
   file build/OpenTomb
   # or
   lipo -info build/OpenTomb

Notes / Known limitations
- Initial attempt to run CMake here succeeded after downloading a portable CMake, but configuration failed due to missing dependencies on this host.

Configuration error summary
- CMake reported: Could NOT find SDL2 (missing: SDL2_LIBRARY SDL2_INCLUDE_DIR)
- This environment lacks Homebrew; SDL2 and other dependencies (sdl2, openal, libpng, freetype, bullet) must be installed on the build machine.

Recommended local steps (Apple Silicon Mac)
1) Install prerequisites (Homebrew + Xcode CLT):
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   xcode-select --install
2) Install libraries via Homebrew:
   brew install cmake sdl2 openal-soft libpng zlib freetype bullet
3) Configure & build:
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=arm64
   cmake --build build --config Release
4) Verify artifact architecture:
   file build/OpenTomb
   lipo -info build/OpenTomb

If Homebrew cannot be used, obtain SDL2 frameworks from libsdl.org and point CMake to SDL2_LIBRARY and SDL2_INCLUDE_DIR via -DSDL2_LIBRARY=... -DSDL2_INCLUDE_DIR=...

