# Building SonoBus for Windows on ARM64

SonoBus can be built as a native Windows ARM64 application (Standalone and VST3).
The same CMake project is used for x64, x86 and ARM64; the differences for ARM64 are handled automatically:

- **opus** – `deps/windows` only contains prebuilt x64/x86 libraries, so for ARM64 libopus 1.5.2 is
  downloaded and built from source with NEON enabled (CMake `FetchContent`, needs network access during
  configure). Pass `-DSONOBUS_BUILD_OPUS=ON` to do the same on x64/x86.
- **ASIO** – the Steinberg ASIO SDK is optional on every Windows architecture. If it is found at
  `../asiosdk` (or wherever `-DASIO_SDK_PATH=...` points) ASIO support is built in, otherwise SonoBus
  uses WASAPI only.
- **VST3** – ARM64 plugin binaries are placed in `Contents/arm64-win` inside the `.vst3` bundle.

## Requirements

- Visual Studio 2022 or 2026 (or the Build Tools) with the *MSVC ARM64 build tools* component and a Windows SDK
- CMake 3.22 or newer (the copy that ships with Visual Studio is fine)

## Build

The commands are the same on an ARM64 machine (native build) and on an x64 machine (cross-compile):

```
cmake -A ARM64 -S . -B build-arm64
cmake --build build-arm64 --config Release --parallel --target SonoBus_Standalone SonoBus_VST3 SonoBusInst_VST3
```

When cross-compiling on x64, the VST3 `moduleinfo.json` step is skipped because it needs to run the
freshly built ARM64 plugin; hosts scan the plugin without it.

Results:

- `build-arm64/SonoBus_artefacts/Release/Standalone/SonoBus.exe`
- `build-arm64/SonoBus_artefacts/Release/VST3/SonoBus.vst3`
- `build-arm64/SonoBusInst_artefacts/Release/VST3/SonoBusInstrument.vst3`

## CI

`.github/workflows/windows-arm64.yml` builds ARM64 packages on GitHub Actions, natively on a
`windows-11-arm` runner and cross-compiled on `windows-latest`. Pushing a tag attaches the native
package to a GitHub release.
