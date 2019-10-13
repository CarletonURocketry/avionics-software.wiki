A number of tools are required to compile the CU InSpace avionics software, program the microcontroller and debug the code. The toolchain includes:

- A cross compiler and linker to generate a binary which can run on the avionics' Cortex-M0+ processor
- Software to interface with the programming hardware, this is know as a GDB server
- A debugger to load the binary onto the microcontroller and allow for in-circuit debugging

In addition to the above software tools, a hardware device known as a programmer is required in order to flash the binary onto the microcontroller's flash memory and to allow in circuit debugging.

## Compiler, Linker, Debugger and Build System

We use GCC to compile the CU InSpace avionics software. Specifically, we need to use a version of GCC which can generate binaries for the Cortex-M0+ processor in the microcontroller we are using. We also use the debugger which accompanies GCC, GDB.

The build system we use is GNU Make. The makefile in the repository automates the process of compiling the project and programming the microcontroller. While the project is not setup to support any specific IDE, many IDEs have integrated support for makefile based projects. The makefile also makes use of the common command line tools netcat (nc) and sed.

#### Linux and macOS

The easiest way to get a compatible version of GCC and GDB is to download a patched version of the toolchain directly from Microchip (the manufacturer of the microcontroller we are using). The toolchain is available from [this](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers) page. Choose the correct version for your operating system from the "Arm GNU Toolchain for 32-bit Devices" section. The toolchain can be installed wherever you would like; just remember what directory it is in. On Linux or macOS `/opt` is usually a good place to install it .

Alternatively, any version of GCC (without Microchip patches) which supports the arm-none-eabi target should also work, though likely not without some additional work. If you are using Linux you can most likely get the required packages from your distribution's repositories. It will most likely be called `arm-none-eabi-gcc`. In addition, `arm-none-eabi-gdb`, `arm-none-eabi-libc` and `arm-none-eabi-binutils` may need to be installed separately. On macOS you can install the toolchain through Mac Ports or Homebrew.

For macOS, GNU Make is included with Apple's developer tools installation, which comes with Xcode. Xcode is available [on the Mac App Store](https://apps.apple.com/ca/app/xcode/id497799835).

On Linux, Make ships with many distributions. If you do not already have Make it will be available from your distribution's repositories.

#### Windows 10 (Windows Subsystem for Linux)

The easiest way to build the project on Windows is to install the toolchain inside of the Windows Subsystem for Linux. There are more detailed instructions on setting up the toolchain on Windows on [this wiki page](Development-Environment-On-Windows).

#### Windows (without the Windows Subsystem for Linux)

While Make is available on Windows, our makefile does not work on Windows. There are a number of reasons for this including, but not limited too, the difference in path separators and the unavailability of sed on Windows.

If you would like to try building the project on Windows, Microchip does provide a version of their toolchain for Windows on [this](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers) page. Make is also available for Windows from a couple of different sources.

## Programmer

We use a couple of different programmers and depending on which one you are using slightly different software may be required. For the J-Link EDU Mini and Atmel ICE debuggers we use a "GDB server" so that we can connect to the microcontroller with GDB. For the MPLAB Snap or PICkit 4 we use Microchip's debugger, MDB.

### Atmel-ICE and Xplained Pro Boards

The Atmel-ICE debugger and the Atmel Embedded Debugger (EDBG) on the SAMD21 Xplained Pro board can be used with OpenOCD to provide a GDB server. Theses programmers are compliant with ARM's standard CMSIS-DAP interface for Cortex microcontroller programmers.

#### Linux

The best way to get OpenOCD on Windows is through your distributions repositories. In the unlikely event that the version of OpenOCD in your distributions repositories does not come built with CMSIS-DAP support you can build it yourself (see the Building from Source section below).

On Linux, you may encounter the error `Error: unable to open CMSIS-DAP device`. This is likely caused by a permissions problem. To test, you could try running OpenOCD as root. It is also possible (and a good idea) to set up udev rules so that the CMSIS-DAP device can be accessed without root privileges. It is easiest to use the udev rules supplied by the OpenOCD project, which are available in their repository [here](https://sourceforge.net/p/openocd/code/ci/master/tree/contrib/60-openocd.rules). The rules file should be placed in `/etc/udev/rules.d` and you may need to reboot or run  `udevadm control --reload-rules` and reconnect the debugger before the new rules take effect. Your user may need to be in the group `plugdev` in order to make use of OpenOCD without root.

#### macOS

OpenOCD is available through MacPorts and Homebrew. If you are installing it through MacPorts make sure to specify the `cmsis` variant so that OpenOCD will be compiled with support for CMSIS-DAP devices included (install with `port install openocd +cmsis`). If you do not have MacPorts or Homebrew it is possible to build from source (see the Building from Source section below).

#### Building From Source

The OpenOCD source can be downloaded [here](https://sourceforge.net/projects/openocd/files/latest/download). Once the archive is downloaded, run the following commands from the folder that the archive is in to build and install OpenOCD.

```bash
tar -xf openocd-0.10.0.tar.bz2
cd openocd-0.10.0
./configure --enable-cmsis_dap --enable-jlink
make
sudo make install
```

At the end of the configure script a table is printed out. Make sure that there is a "yes" beside "CMSIS-DAP Compliant Debugger" and "SEGGER J-Link Programmer". If there isn't, there is probably a library missing, you may need to look back through to output of the configure script to find out what it is.

#### Windows

The GNU MCU Eclipse project provides a Windows build of OpenOCD which can be found at [this](https://github.com/gnu-mcu-eclipse/openocd/releases) page. Once downloaded and extracted, OpenOCD can be placed anywhere you wish as long as there are no spaces in the path to `openocd.exe`. This means that the `OpenOCD` folder in the provided archive must be moved somewhere outside of the `GNU MCU Eclipse` folder that it comes in.

### Segger J-Link

Segger J-Link debuggers can be used with OpenOCD, which is can be installed by following the instructions in the above section on the Atmel-ICE and Xplained Pro boards (including adding the correct udev rules if using Linux).

On Windows, it is necessary to ensure that the J-Link adapter is using the WinUSB driver before it can be used with OpenOCD. This can be done with a tool called Zadig, which is available [here](https://zadig.akeo.ie). When the J-Link device is connected it is possible to open Zadig, select "J-Link" from Zadig's menu (it may be necessary to check "List All Devices" in the Options menu) and click the "Replace Driver" button to switch to the WinUSB driver. OpenOCD will then be able to communicate with the J-Link device. Note that the J-Link device will no longer work with the original Segger J-Link software. To make the programmer work with the J-Link software again the J-link software must be reinstalled (at which point the programmer will no longer work with OpenOCD).

Sometimes the Segger J-Link tools can be unreliable when used with OpenOCD (particularly on Windows). If is also possible to use Segger's own GDB server, which works better in some circumstances. The J-Link GDB server is available as part of the "J-Link Software and Documentation Pack" at [this](https://www.segger.com/downloads/jlink/) site.

### MPLAB Snap and PICkit 4

The Microchip debuggers are not compatible with OpenOCD. This means that it is not currently possible to use the Microchip debuggers with GDB. Instead, we use Microchip's MDB, which is "modelled after" GDB. MDB is available as part of Microchip's MPLAB X IDE, which can be found [here](https://www.microchip.com/mplab/mplab-x-ide). When installing MPLAB X, you may want to install the MPLAB IPE (Integrated Programming Environment) as well as the IDE, the IPE provides a graphical user interface over MDB for programming chips with Microchip tools.

## Git

#### Linux

Git will be available in your distributions repositories.

#### macOS

Git is included with Apple's developer tools installation, which comes with Xcode. Xcode is available [on the Mac App Store](https://apps.apple.com/ca/app/xcode/id497799835).

There are also graphical frontends available for Git such as [GitHub Desktop](https://desktop.github.com).

#### Windows

Git is available for Windows [here](https://git-scm.com/downloads).

There are also graphical frontends available for Git such as [GitHub Desktop](https://desktop.github.com).