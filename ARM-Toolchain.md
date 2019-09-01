# ARM Toolchain

### Installing the Required Tools

A number of tools are required to compile the CU InSpace avionics software, program the microcontroller and debug the code. The toolchain includes:

- A cross compiler and linker to generate a binary which can run on the avionics' Cortex-M0+ processor
- Software to interface with the programming hardware
- A debugger to load the binary onto the microcontroller and allow for in-circuit debugging

In addition to the above software tools, a hardware device known as a programmer is required in order to flash the binary onto the microcontroller's flash memory and to allow in circuit debugging.

#### Installing a Compiler, Linker and Debugger

We use GCC to compile the CU InSpace avionics software. Specifically, we need to use a version of GCC which can generate binaries for the Cortex-M0+ processor in the microcontroller we are using. We also use the debugger which accompanies GCC, GDB.

The easiest way to get a compatible version of GCC and GDB is to download a patched version of the toolchain directly from Microchip (the manufacturer of the microcontroller we are using). The toolchain is available from [this](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers) page: choose the correct version for your operating system from the "Arm GNU Toolchain for 32-bit Devices" section. The toolchain can be installed wherever you would like; just remember what directory it's in. On Linux or macOS  `/opt` is usually a good place to install it .

Alternatively, a version of mainline GCC (without Mircochip patches) which supports the arm-none-eabi target should also work. If you are using Linux you can most likely get the required packages from your distribution's repositories. It will most likely be called `arm-none-eabi-gcc`. In addition, `arm-none-eabi-gdb`, `arm-none-eabi-libc` and `arm-none-eabi-binutils` may need to be installed separately. On macOS you can install the toolchain through Mac Ports or Homebrew.

#### Programmers

We use a couple of different programmers: depending on which one you are using slightly different software may be required. For the J-Link EDU Mini and Atmel ICE debuggers we use a "GDB server" so that we can connect to the microcontroller from GDB. For the MPLAB Snap or PICkit 4 we use Microchip's debugger, MDB.

##### Atmel ICE and Xplained Pro Boards

We use OpenOCD (Open On Chip Debugger) to communicate with the Atmel ICE programmer or the EDBG programmer which is built into Xplained Pro boards. These programmers are compliant with ARM's standard CMSIS-DAP interface for Cortex microcontroller programmers. OpenOCD can be installed from the repositories of your favourite Linux distribution or from Mac Ports or Homebrew on macOS. A Windows version is available at [openocd.org](openocd.org), but I have not tried it. If you are compiling from source, make sure to compile OpenOCD with CMSIS-DAP support enabled.

On Linux, you may encounter the error `Error: unable to open CMSIS-DAP device`: this is likely caused by a permissions problem. To test, you could try running OpenOCD as root. It is also possible (and a good idea) to set up udev rules so that the CMSIS-DAP device can be accessed without root privileges. It is easiest to use the udev rules supplied by the OpenOCD project, which are available in their repository [here](https://sourceforge.net/p/openocd/code/ci/master/tree/contrib/60-openocd.rules). The rules file should be placed in `/etc/udev/rules.d` and you may need to reboot or run  `udevadm control --reload-rules` and reconnect the debugger before the new rules take effect. Your user may need to be in the group `plugdev` in order to make use of OpenOCD without root.

##### Segger J-Link

The J-Link EDU Mini works best with Segger's own GDB server. The J-Link GDB server can be downloaded as part of the "J-Link Software and Documentation Pack" at [this](https://www.segger.com/downloads/jlink/) site.

If you are worried about incurring the wrath of Richard Stallman by sullying your GNU+Linux installation with non-free software, it is also possible to use OpenOCD with a J-Link debugger. To do this, replace `interface CMSIS-DAP` with `interface jlink` in `openocd.cfg` and then run OpenOCD as if you are using an Atmel ICE, as described below. Please do not commit this change (or any changes to openocd.cfg) to the repository. Using OpenOCD with the J-Link EDU Mini is not always as reliable as using the J-Link GDB server. 

##### MPLAB Snap and PICkit 4

The Microchip debuggers are not CMSIS-DAP compatible, nor are they compatible with OpenOCD. This means that it is not currently possible to use the Microchip debuggers with GDB. Instead, we use Microchip's MDB, which is "modelled after" GDB. MDB is available as part of Microchip's MPLAB X IDE, which can be found [here](https://www.microchip.com/mplab/mplab-x-ide). When installing MPLAB X, you may want to install the MPLAB IPE (Integrated Programming Environment) as well as the IDE, the IPE provides a graphical user interface over MDB for programming chips with Microchip tools.

### Building the Project

The repository contains a Makefile which can be used to build the project. If you are using Linux or macOS, chances are that you already have GNU make installed. If you are using Windows you will need to install it through some kind of POSIX compatibility layer. You might consider using MSYS2, Cygwin, MinGW or possibly the Windows Subsystem for Linux (using WSL would require installing the arm-none-eabi-gcc toolchain in WSL, but that might be worth it).

To build the project from within the repository folder, run:

```bash
make build CORTEX_TOOLCHAIN_BIN=<location_of_toolchain_binarys>
```

Replace `<location_of_toolchain_binarys>` with the path to the `bin` folder of your arm-none-eabi-gcc toolchain installation from earlier in the document.

This command will create an obj folder. In this folder an object file and assembly listing for each source file will be created as well as a file called main.elf, which is the binary to be loaded onto the microcontroller.

In order to speed up the build process, especially when building the entire project from scratch, you can use the `-j <number of threads>` flag with `make build` to compile multiple files concurrently. A good rule of thumb for how many threads to use is twice the number of CPU cores that your computer has.

To delete everything in the object folder in order to do a fresh build, you can run:

```bash
make clean
```

### Programming the Microcontroller

##### Atmel ICE and Xplained Pro Boards

To program the microcontroller with a CMSIS-DAP device OpenOCD must be running in the background. Navigate to the repository folder and run `openocd`. OpenOCD will use the openocd.cfg in the current directory by default.

Once OpenOCD is running, start GDB with the following command:

```bash
<location_of_toolchain_binarys>/arm-none-eabi-gdb -q -iex "target extended-remote localhost:<server-port>" obj/main.elf
```

Replace `<location_of_toolchain_binarys>` with the path to the `bin` folder of your arm-none-eabi-gcc toolchain installation from earlier in the document. Replace `<port>` with the port of the OpenOCD GDB server, this is port 3333 by default. If you wanted to, you could run OpenOCD on a different computer than GDB, in this case you would replace `locahost` in the above command with the hostname or IP address for the computer on which OpenOCD is running.

Once in GDB, run the following commands to program the microcontroller and start running the software:

```
monitor reset halt
load
continue
```

To exit GDB, press Ctrl+C to halt the microcontroller and run the `quit` command. The microcontroller will remain halted after GDB exits.

##### Segger J-Link

Start the J-Link GDB server, in the Config window choose the option to connect to the J-Link device over USB. The target device is an ATSAMD21J18 and is Little Endian. The target interface is SWD. The command line options should look like this:

```
-select USB -device ATSAMD21J18 -endian little -if SWD -speed 4000 -noir -noLocalhostOnly
```

Once the J-Link GDB Server is running, start GDP with the following command:

```bash
<location_of_toolchain_binarys>/arm-none-eabi-gdb -q -iex "target extended-remote localhost:<server-port>" obj/main.elf
```

Replace `<location_of_toolchain_binarys>` with the path to the `bin` folder of your arm-none-eabi-gcc toolchain installation from earlier in the document. Replace `<port>` with the port of the J-Link GDB Server, this is port 2331 by default.

Once in GDB, run the following commands to program the microcontroller and start running the software:

```
monitor reset
load
continue
```

To exit GDB, press Ctrl+C to halt the microcontroller and run the `quit` command. The microcontroller will remain halted after GDB exits.

##### MPLAB Snap and PICkit 4

The MPLAB Snap or PICkit 4 programmers can be used to program the microcontroller through Microchip's MDB tool, which is part of MPLAB X.

Launch MDB by runing the script appropriate for your operating system:

| Platform         | MDB path                                                     |
| ---------------- | ------------------------------------------------------------ |
| Linux            | `/opt/microchip/mplabx/vn.nn/mplab_ide/bin/mdb.sh`           |
| macOS            | `/Applications/microchip/mplabx/vn.nn/mplab_ide.app/`<br />`Contents/Resources/mplab_ide/bin/mdb.sh` |
| Windows (64 bit) | `c:\Program Files (x86)\Microchip\MPLABX\vn.nn\mplab_ide\bin>mdb.bat` |
| Windows (32 bit) | `c:\Program Files\Microchip\MPLABX\vn.nn\mplab_ide\bin>mdb.bat` |

Replace `vn.nn` with the version number of your MPLAB X installation, for example `v5.25`. Note that on Linux the installer will place a symlink to MDB on your PATH so you can simply run `mdb` from a command line.

Once MDB is running, to program the microcontroller, launch MDB and run the following commands:

```
device ATSAMD21J18A
hwtool <tool>
program "<path to main.elf>"
run
```

Replace `<tool>` with the name of the tool you are using, `snap` or `PICkit4`. Replace `<path to main.elf>` with the path to main.elf, which will be generated by the Makefile in the obj directory of the avionics project.

It is also possible to program the board with the MPLAB X IPE (Integrated Programming Environment), which is essentially a graphical frontend for MDB. The IPE does not accept elf files though, so you have to convert the binary to a hex file. This can be done with the following command:

```bash
arm-none-eabi-objcopy -O ihex <path to main.elf> <path to main.hex>
```

`arm-none-eabi-objcopy` will be included in the bin folder of your arm-none-eabi-gcc installation.

### In-Circuit Debugging

The project can be debugged while running with GDB. To halt the program while it it running, use Ctrl+C. Some useful GDB commands are listed in the table below.

| Command                       | Usage                                                        |
| ----------------------------- | ------------------------------------------------------------ |
| `load`                        | Load the program onto the target                             |
| `continue` or `c`             | Continue running the program on the target                   |
| `bt` or `bt full`             | Print out the call stack, optionally including the values of local variables |
| `break <file>:<line_number>`  | Insert a breakpoint                                          |
| `info break`                  | List all breakpoints                                         |
| `disable <breakpoint_number>` | Disable a breakpoint                                         |
| `delete <breakpoint_number>`  | Delete a breakpoint                                          |

Note that the SAM D21 microcontroller only has support for four hardware breakpoints and two hardware watchpoints. If you need more, a software breakpoint can be inserted anywhere in the code with the following inline assembly:

```c
__asm__ __volatile__ ("bkpt #0");
```

It is important that software breakpoints are removed as soon as one is done with them and they should not be committed to the repository, as a breakpoint instruction which is left in the code and is executed when a debugger is not attached to the microcontroller will result in a hard fault.

It is also theoretically possible to debug with MDB. In practice this is very difficult and many features do not work at all. If you want to try it you can find the documentation for MDB [here](http://ww1.microchip.com/downloads/en/DeviceDoc/50002102D.pdf).