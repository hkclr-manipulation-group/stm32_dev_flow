# STM32 Development Environment Setup

This guide provides step-by-step instructions to set up a development environment for STM32 microcontrollers using VSCode, STM32CubeMX, GCC, Makefile, and SEGGER Ozone in HKCLR

## Windows (amd64)

### VSCode
1. Download and install Visual Studio Code from [code.visualstudio.com](https://code.visualstudio.com/). Select the system installer instead of the user installer to allow access when using `make` in terminal.
2. Recommend installing the following extensions:
   - C/C++ (by Microsoft)
     - For IntelliSense and code completion.
   - Makefile Tools (by Microsoft)

### Git
Download and install Git from [git-scm.com](https://git-scm.com/).
### MSYS2 (for GCC, ARM-GCC, Make)
1. Download and install MSYS2 from [msys2.org](https://www.msys2.org/).
2. Open the MSYS2 terminal (MSYS2 MinGW 64-bit).
3. Update the package database and core system packages:
   ```bash
   pacman -Syu
   ```
   Close the terminal and reopen it.
4. Install the required packages:
   ```bash
   pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-arm-none-eabi-gcc make
   ```
   MSYS2 server may be laggy sometimes. Make sure there is **no** error during whole process, otherwise try again.
5. Add the MSYS2 `mingw64/bin`,`usr/bin` directory to your Windows PATH environment variable: (If you installed MSYS2 in `C:\msys64`, if not, change the path **accordingly**)
   - Go to Control Panel > System and Security > System > Advanced system settings > Environment Variables.
   - Under System Variables, find the `Path` variable, select it, and click Edit.
   - Click New and add the following paths:
        ```
        C:\msys64\mingw64\bin
        ```
        ```
        C:\msys64\usr\bin
        ```
    - Click OK to close all dialog boxes and reboot your computer to refresh the environment variables for VSCode.



### Compiledb
Install compiledb from [here](https://github.com/nickdiego/compiledb) to generate `compile_commands.json` for better IntelliSense support and code navigation & completion in VSCode.

### STM32CubeMX
Download and install STM32CubeMX from [st.com](https://www.st.com/en/development-tools/stm32cubemx.html).

### SEGGER Ozone & J-Link
1. Download and install SEGGER Ozone from [segger.com](https://www.segger.com/downloads/jlink/#Ozone).
2. Download and install the J-Link software and documentation pack from [segger.com](htthttps://www.segger.com/downloads/jlink).