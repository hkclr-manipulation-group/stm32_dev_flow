# STM32 Development Environment Setup

This guide provides step-by-step instructions to set up a development environment for STM32 microcontrollers using VSCode, STM32CubeMX, Arm GNU Embedded Toolchain, CMake, Ninja, and SEGGER Ozone in HKCLR.

## Windows (amd64)

### VSCode
1. Download and install Visual Studio Code from [code.visualstudio.com](https://code.visualstudio.com/). Select the system installer instead of the user installer so command-line tools are available consistently from VSCode terminals.
2. Recommend installing the following extensions:
   - C/C++ (by Microsoft)
     - For IntelliSense and code completion.
   - CMake Tools (by Microsoft)
     - For configuring, building, and debugging CMake-based STM32 projects.

### Toolchain and Build Tools (winget)
Use Windows Package Manager (`winget`) to install Git, CMake, Ninja, and the Arm GNU Embedded Toolchain. MSYS2 is no longer required for the Windows STM32 workflow.

1. Open PowerShell or Windows Terminal.
2. Install the required tools:
   ```powershell
   winget install --id Git.Git -e
   winget install --id Kitware.CMake -e
   winget install --id Ninja-build.Ninja -e
   winget install --id Arm.GnuArmEmbeddedToolchain -e
   ```
3. Close and reopen PowerShell, Windows Terminal, and VSCode so the updated PATH is loaded.
4. Verify the installation:
   ```powershell
   git --version
   cmake --version
   ninja --version
   arm-none-eabi-gcc --version
   ```

### CMake and Ninja Build
STM32 projects should use CMake instead of Makefile. In STM32CubeMX, select **CMake** as the Toolchain / IDE option so the project is generated with `CMakeLists.txt`.

STM32CubeMX-generated CMake projects include `CMakePresets.json`, which already configures Ninja, the build directory, and the Arm GNU toolchain file. To build a generated project from the project root:
```powershell
cmake --preset Debug
cmake --build --preset Debug
```

For a release build:
```powershell
cmake --preset Release
cmake --build --preset Release
```

The generated `compile_commands.json` is under `build/Debug` or `build/Release`, so `compiledb` is no longer needed for IntelliSense support.

### STM32CubeMX
Download and install STM32CubeMX from [st.com](https://www.st.com/en/development-tools/stm32cubemx.html). When creating or regenerating a project, choose **CMake** instead of **Makefile** in the Toolchain / IDE setting.

### SEGGER Ozone & J-Link
1. Download and install SEGGER Ozone from [segger.com](https://www.segger.com/downloads/jlink/#Ozone).
2. Download and install the J-Link software and documentation pack from [segger.com](htthttps://www.segger.com/downloads/jlink).