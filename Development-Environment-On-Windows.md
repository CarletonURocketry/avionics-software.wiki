# Setting up a Development Environment on Windows

## Using the Windows Subsystem for Linux

The Windows Subsystem for Linux is a way to run a full Linux environment within Windows. This is the easiest way to use our build system on Windows.

### Installing the Required Tools

##### Windows Subsystem for Linux

Follow the instruction from Microsoft [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to install the Windows Subsystem for Linux. In summary, run the following command in Power Shell (as an administrator) to enable WSL:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

You may need to reboot. After the feature is enabled, you will be able to install a Linux distribution from the Microsoft store, searching for "Linux" should bring you to a page that shows all of the avaliable distributions, you can choose any Linux distribution you want. If you are note sure which distribution to use, Ubuntu is usualy a good option option for beginners. Don't pay for a distribution, the free ones are just as capable.

##### Git and Make

Git and Make will be available in the repositories of the distribution you choose. How exactly to install them will differ slightly by distribution, here's how to do it for some of the more common ones:

openSUSE or SUSE Linux Enterprise:

```bash
zypper install git make
```

Debian, Ubuntu, Kali or Pengwin:

```bash
apt install git make
```

Fedora:

```bash
dnf install git make
```

Alpine Linux:

```bash
apk add git make
```

You may need to run these commands with `sudo` since they require root privileges to install software. To do this, simply type `sudo` in front of the command (e.g. `sudo zypper install git make`). You will be prompted to enter root the password which you configured when running the Windows Subsystem for Linux for the first time.

##### ARM Toolchain

Microchip provides a suitable ARM toolchain which can be downloaded [here](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers). Make sure to download "Arm GNU Toolchain 6.3.1 - Linux 64-bit". Once downloaded, the tar archive can be extracted from within the Windows Subsystem for Linux and the toolchain folder can be moved to a convenient location. Note that the Windows `C` drive is accessible from within Linux as `/mnt/c`.

Downloading and installing the toolchain looks something like this:

```bash
cd ~/Downloads
wget http://ww1.microchip.com/downloads/en/DeviceDoc/arm-gnu-toolchain-6.3.1.508-linux.any.x86_64.tar.gz
tar -xf arm-gnu-toolchain-6.3.1.508-linux.any.x86_64.tar.gz
mv arm-none-eabi /opt/sam-toolchain
rm arm-gnu-toolchain-6.3.1.508-linux.any.x86_64.tar.gz
```

This will install the toolchain to `/opt/sam-toolchain`, the tools will be located in the folder `/opt/sam-toolchain/bin`. You can check that the toolchain is installed properly by running `/opt/sam-toolchain/bin/arm-none-eabi-gcc --version`. The toolchain can also be installed in any other directory you would like. Just remember where it is.

In order to get GDB to work, it may be necessary to install libncurses5. This package should be available in the repositories for your distribution, though it may have a slightly different name. 

It is also possible to use an ARM toolchain installed through your distributions package manager, though it probably won't work as easily as the Microchip toolchain. More information on this is available on the  [ARM Toolchain](ARM-Toolchain) page of the wiki.

##### OpenOCD

The GNU MCU Eclipse project provides a Windows build of OpenOCD which can be found at [this](https://github.com/gnu-mcu-eclipse/openocd/releases) page. Once downloaded and extracted, OpenOCD can be placed anywhere you wish.

### Building the Project

To build the project, within the Windows Subsystem for Linux navigate to the root directory of the repository and run the following command:

```bash
make build CORTEX_TOOLCHAIN_BIN=/path/to/toolchain/bin/folder
```

Where `/path/to/toolchain/bin/folder` is replaced to the path to the bin folder of the ARM toolchain, e.g. `/opt/sam-toolchain/bin`.

### Programming and Debugging the Microcontroller

If you are using OpenOCD, you can launch it by opening a Windows command line, navigating to the CU-InSpace avionics project directory and running the OpenOCD executable (which is in the bin folder of the OpenOCD directory, wherever you installed it earlier).

To launch GDB you can run the following command:

```bash
make debug CORTEX_TOOLCHAIN_BIN=/path/to/toolchain/bin/folder
```

If you are not using OpenOCD, look at the instruction [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

### Using the Serial Interface

It is possible to connect to the debugging interface with Putty. When the MCU board is connected, it is possible to find out which COM port it is on by opening device manager and looking for devices which have CU InSpace in their name.
