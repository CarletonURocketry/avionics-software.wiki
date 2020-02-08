In order to compile the CU InSpace avionics software, download it to a microcontroller and debug it a number of programs are required. If you aren't comfortable with how to install software on Linux or macOS, skip right to the [step by step instructions](#step-by-step-Instructions) further down on this page.

## Required Tools

The following tools are required to compile, download and debug the CU InSpace avionics firmware:

- GCC for arm-none-eabi
- Newlib for ARM
- Binutils for arm-none-eabi
- GDB for arm-none-eabi or a multi-architecture version of GDB
- OpenOCD
- Make
- sed

Additionally, Git is required in order to clone the project from GitHub and make contributions.

### Where to get GCC

There are few different options for where to get GCC. If you are running Linux it is probably easiest to get the toolchain from your distributions repositories, as described below. Similarly, if you are running macOS it is probably easiest to get GCC from MacPorts or Homebrew (also described below).

It is also possible to get the toolchain directly from ARM. The [GNU Embedded Toolchain for Arm](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads) includes GCC, GDB and binutils. Microchip, the vendor of the microcontroller we are using, also provides their own ARM toolchain distribution, which is available [here](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers).

If the binaries for ARM toolchain you wish to use are not on your PATH, you can specify the directory in which they are located by setting the environment variable `CORTEX_TOOLCHAIN_BIN` when building the project.

### Linux

On Linux, all of the required tools should be available from your distribution's repositories. The exact packages required to install all of the toolchain requirements differ, but here are a few examples for popular distributions:

##### _udev_ rule for j-link connector
Some Linux distos do not allow non-root users to connect to the j-link connector. This error looks like this:
```
$ openocd -f openocd-jlink.cfg 
Open On-Chip Debugger 0.10.0
adapter speed: 400 kHz
cortex_m reset_config sysresetreq
Warn : Failed to open device: LIBUSB_ERROR_ACCESS.
Info : No device selected, using first device.
Error: No J-Link device found.
```
To fix this you must add a _udev_ rule:
```
ACTION=="add", SUBSYSTEM=="usb", ATTR{product}=="J-Link", ATTR{manufacturer}=="SEGGER", GROUP="jlink", MODE="0660"
```
to `/etc/udev/rules.d/40-jlink.rules` then creating a group by running `sudo groupadd jlink` that the user can join to gain access to the connector by running `usermod -aG jlink $USER`. You will need to logging out and logging back in to refresh the user groups. You can run `groups` to see if you're part of the group.

#### Debian / Ubuntu

```
apt install gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi gdb-multiarch openocd git build-essential sed
```

#### openSUSE Tumbleweed

```
zypper install cross-arm-none-gcc9 cross-arm-binutils cross-arm-none-newlib-devel gdb openocd git make sed
```

On openSUSE Leap the version available version of GCC will likely be older. For instance on openSUSE Leap 15.1 the package is `cross-arm-none-gcc7`.

#### Arch Linux
Arch Linux need a _udev_ rule to run openocd with the j-link connector without root access. See [adding a _udev_ rule for j-link connector](#udev-rule-for-j-link-connector-udev)

```
pacman -S arm-none-eabi-gcc arm-none-eabi-binutils arm-none-eabi-gdb arm-none-eabi-newlib openocd git make sed
```

#### Other Distributions

Other distributions will have similarly named packages. It is a good idea to search the repositories for 'arm-none' to find all of the toolchain components which are available. You might need to [add a _udev_ rule for j-link connector](#udev-rule-for-j-link-connector-udev) to work without root.

### macOS

On macOS all of the required software can be installed through MacPorts. To do so, you can use the following command:

```
port install arm-none-eabi-gcc arm-none-eabi-binutils arm-none-eabi-gcc openocd +cmsis
```

macOS ships with sed. Git and Make are included with the Xcode command line tools.

### Windows

While all of the required software is available natively, our makefile does not currently support Windows. The recommended way to setup a development environment on Windows is by using the Windows Subsystem for Linux. All of the tools except for OpenOCD should be installed inside the Windows Subsystem for Linux and the repository should be cloned somewhere that is accessible to the subsystem, it generally works best to clone the repository somewhere that is also accessible to Windows software so that the OpenOCD configuration files can be used.

A binary release of OpenOCD for Windows is available [here](http://www.freddiechopin.info/en/download/category/4-openocd). An OpenOCD server can be run on Windows and connected to by an instance of GDB running within the Windows Subsystem for Linux.

## Step by Step Instructions

### Windows

In order to get all of the required tools working under Windows we use the Windows Subsystem for Linux, which allows Windows to run Linux software.

Follow the instruction from Microsoft [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to install the Windows Subsystem for Linux. After the feature is enabled, you will be able to install a Linux distribution from the Microsoft store, searching for "Linux" should bring you to a page that shows all of the avaliable distributions, you can choose any Linux distribution you want. If you are not sure which distribution to use, Ubuntu is usually a good option for beginners.

##### Git and Make

Git and Make will be available in the repositories of the distribution you choose. How exactly to install them will differ slightly by distribution, here's how to do it for some of the more common ones:

openSUSE or SUSE Linux Enterprise:

```
sudo zypper install git make
```

Debian, Ubuntu, Kali or Pengwin:

```
sudo apt install git make
```

Fedora:

```
sudo dnf install git make
```

Alpine Linux:

```
sudo apk add git make
```

##### ARM Toolchain

ARM provides a suitable toolchain which can be downloaded [here](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers). Once downloaded, the tar archive can be extracted from within the Windows Subsystem for Linux and the toolchain folder can be moved to a convenient location. Note that the Windows `C` drive is accessible from within Linux as `/mnt/c`.

To quickly downloading and instal the toolchain you can run the following commands from within the Windows Subsystem for Linux:

```sh
cd ~/Downloads
wget https://armkeil.blob.core.windows.net/developer/Files/downloads/gnu-rm/9-2019q4/RC2.1/gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2
tar -xf gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2
sudo mv gcc-arm-none-eabi-9-2019-q4-major /opt/cortex-toolchain
rm gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2
```

This will install the toolchain to `/opt/cortex-toolchain`, the tools will be located in the folder `/opt/cortex-toolchain/bin`. You can check that the toolchain is installed properly by running `/opt/cortex-toolchain/bin/arm-none-eabi-gcc --version`. 

##### OpenOCD

You can find a Windows binary of OpenOCD [here](Software/openocd-0.10.0.zip). Once downloaded and extracted, OpenOCD can be placed anywhere you wish.

### USB Driver for Segger J-Link

On Windows, it is necessary to ensure that the J-Link adapter is using the WinUSB driver before it can be used with OpenOCD. This can be done with a tool called Zadig, which is available [here](https://zadig.akeo.ie/). When the J-Link device is connected it is possible to open Zadig, select "J-Link" from Zadig's menu (it may be necessary to check "List All Devices" in the Options menu) and click the "Replace Driver" button to switch to the WinUSB driver. OpenOCD will then be able to communicate with the J-Link device.

### macOS

The toolchain for macOS can be installed with MacPorts, which is a package manager and software repository for macOS. To install MacPorts follow the [instructions from the MacPorts website](https://www.macports.org/install.php).

Once MacPorts is installed, to install the required tools run the following command:

```
sudo port install arm-none-eabi-gcc arm-none-eabi-binutils arm-none-eabi-gcc openocd +cmsis
```

Git and Make are available for macOS as part of the Xcode command line tools. The process for installing the Xcode command line tools is detailed [here](https://guide.macports.org/#installing.xcode) as part of the process for installing MacPorts.

## Other Tools

There are a couple of other tools which you may want, depending on what programmer you are using.

### Segger J-Link Software

Sometimes Segger J-Link debuggers can be unreliable when used with OpenOCD (particularly on Windows). If is possible to use Segger's own GDB server instead of OpenOCD, which works better in some circumstances. The J-Link GDB server is available as part of the "J-Link Software and Documentation Pack" at [this](https://www.segger.com/downloads/jlink/) site.

Note that on Window if you switch the driver used for the J-Link, as described [above](#usb-driver-for-segger-j-link), the Segger J-Link GDB serve will not work. To get the J-Link GDB server working you will need to run its installer again.

### MDB

Microchip PICkit 4 and MPLAB snap debuggers can be used to program the microcontroller, but are not compatible with OpenOCD. This means that it is not currently possible to use the Microchip debuggers with GDB. Instead, we use Microchip's MDB, which is modelled after GDB. MDB is available as part of Microchip's MPLAB X IDE, which can be found [here](https://www.microchip.com/mplab/mplab-x-ide). When installing MPLAB X, you may want to install the MPLAB IPE (Integrated Programming Environment) as well as the IDE, the IPE provides a graphical user interface over MDB for programming chips with Microchip tools.

### GitHub Desktop

If you are not comfortable with using Git from the command line and would prefer a graphical interface, you can try GitHubs graphical Git client, [GitHub Desktop](https://desktop.github.com).

### Remote - WSL for VS Code

If you are familiar with VS Code on Windows and would like to use it for the CU InSpace avionics software, you can use the [Remote - WSL](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) extension to access the Windows Subsystem for Linux's shell from within VS Code.