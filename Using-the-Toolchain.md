### Building the Project

To compile the avionics software, from within the repository folder run:

```sh
make build CORTEX_TOOLCHAIN_BIN=<location_of_toolchain_binaries>
```

Replace `<location_of_toolchain_binaries>` with the path to the `bin` folder of your arm-none-eabi-gcc toolchain installation from earlier in the document.

This command will create an obj folder. In this folder an object file and assembly listing for each source file will be created as well as a file called main.elf, which is the binary to be loaded onto the microcontroller.

In order to speed up the build process, especially when building the entire project from scratch, you can use the `-j <number of threads>` flag with `make build` to compile multiple files concurrently. A good rule of thumb for how many threads to use is twice the number of CPU cores that your computer has.

To delete everything in the object folder in order to do a fresh build, you can run:

```sh
make clean
```

### Programming the Microcontroller

#### Atmel ICE, Segger J-Link and Xplained Pro

The makefile is able to automatically start GDB and OpenOCD when using a CMSIS comparable programmer or a Segger J-Link programmer. To do this, from the avionics repository folder run:

```sh
make debug CORTEX_TOOLCHAIN_BIN=<location_of_toolchain_binaries> OPENOCD_PATH=<path_to_openocd_binary> OPENOCD_INTERFACE=<cmsis/jlink>
```

Replace `<location_of_toolchain_binaries>` with the path to the `bin` folder of your arm-none-eabi-gcc toolchain installation (e.g. `/opt/sam-toolchain/bin`).

 `<path_to_openocd_binary>` must be replaced with the complete path to the OpenOCD program. On Windows this path should end in `openocd.exe` and must not contain any spaces (remember that from the Windows Subsystem for Linux your C drive is located at `/mnt/c`). If when you open a terminal you can run `openocd` without seeing a command not found message, which is quite likely if you are using Linux or macOS, you can leave out the `OPENOCD_PATH` section out of the command entirely.

Finally, `<cmsis/jlink>` should be replaced by either `cmsis` or `jlink`. If you are using a Segger J-Link programmer replace `<cmsis/jlink>` with `jlink`, otherwise replace it with `cmsis`. If  `OPENOCD_INTERFACE` is not specified the makefile will not start OpenOCD automatically, instead it will attempt to connect to a GDB server running on port 2331.

After you run the make command you will be at the GDB prompt. Once in GDB, it is possible to run the following commands to program the microcontroller and start running the software:

```
monitor reset halt
load
continue
```

To exit GDB, press Ctrl+C to halt the microcontroller and run the `quit` command. The microcontroller will remain halted after GDB exits.

#### Segger J-Link GDB Server

Sometimes the Segger J-Link tools can be unstable when used with OpenOCD. It may be worthwhile to try using Segger's own GDB server. The J-Link GDB server is available as part of the "J-Link Software and Documentation Pack" at [this](https://www.segger.com/downloads/jlink/) site.

After starting the J-Link GDB server application, in the Config window choose the option to connect to the J-Link device over USB. The target device is an ATSAMD21J18 and is Little Endian. The target interface is SWD. The command line options should look like this:

```
-select USB -device ATSAMD21J18 -endian little -if SWD -speed 4000 -noir -LocalhostOnly
```

Once the J-Link GDB Server is running, start GDB with the following command:

```sh
make debug CORTEX_TOOLCHAIN_BIN=<location_of_toolchain_binaries>
```

Replace `<location_of_toolchain_binarys>` with the path to the `bin` folder of your arm-none-eabi-gcc toolchain installation (e.g. `/opt/sam-toolchain/bin`).

Once in GDB, it is possible to run the following commands to program the microcontroller and start running the software:

```
monitor reset
load
continue
```

To exit GDB, press Ctrl+C to halt the microcontroller and run the `quit` command. The microcontroller will remain halted after GDB exits.

#### MPLAB Snap and PICkit 4

The MPLAB Snap or PICkit 4 programmers can be used to program the microcontroller through Microchip's MDB tool, which is part of MPLAB X.

Launch MDB by running the script appropriate for your operating system:

| Platform         | MDB path                                                     |
| ---------------- | ------------------------------------------------------------ |
| Linux            | `/opt/microchip/mplabx/vn.nn/mplab_ide/bin/mdb.sh`           |
| macOS            | `/Applications/microchip/mplabx/vn.nn/mplab_platform/bin/mdb.sh` |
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

```sh
arm-none-eabi-objcopy -O ihex <path to main.elf> <path to main.hex>
```

arm-none-eabi-objcopy will be included in the bin folder of your arm-none-eabi-gcc installation.

### In-Circuit Debugging

The project can be debugged while running with GDB. To halt the program while it is running, use Ctrl+C. Some useful GDB commands are listed in the table below.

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