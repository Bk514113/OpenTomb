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
- This environment does not have cmake installed, so the automated build here could not be executed. Run the steps above on an Apple Silicon mac with Xcode command-line tools and Homebrew-provided cmake available.
- If dependencies (SDL2, OpenAL, libpng, zlib) are not found, install them via Homebrew: brew install sdl2 openal-soft libpng zlib freetype bullet

