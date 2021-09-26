## Getting the Required Tools

There are a number of software tools required to work on the avionics firmware. We have a wiki page [here](Installing-The-Toolchain) that describes how to get them.

## Cloning the CU InSpace Avionics Software Repository

We collaborate on our avionics software using this git repository. We have a guide to using git which you can find [here](https://github.com/CarletonURocketry/guides-and-manuals/blob/master/git-guide.md). The rest of this section is a higher level overview of how to clone the project and a few graphical interface options for git. I highly recommend reading through the git guide for much more detailed information on how to use git to contribute the CU InSpace code. If you are already familiar with git go ahead and skip this section.

The best way to clone the repository is to use git directly, which is as simple as running `git clone https://github.com/CarletonURocketry/avionics-software.git`. Of course running a command isn't necessarily all that simple depending on your operating system. If you are running Linux or macOS using git from the command line is a good approach. On Windows you may need to use git from inside of WSL or install [git for Windows](https://gitforwindows.org) to get the git bash command line.

You can clone the repository wherever you would like on your computer. The above command will create a folder called `avionics-software` which contains our repository. If you are running Windows cloning the repository to a location inside of the WSL filesystem can make building the project a little bit faster, but our tools will all still work whether you clone inside WSL or not.

For those who are less comfortable with a command line interface, this is a great opportunity to practice! If you really insist on having a graphical interface for git there are a few options though. First off, many IDEs have git integration build in. If you are using and IDE it is a very good idea to check is documentation to see if it has a convenient way of managing git repositories built in. If you aren't using your IDE or your IDE does not have good git support you may want check out [GitHub Desktop](https://desktop.github.com) which is a graphical git client that also has many GitHub specific features.

## Compiling, Uploading and Debugging

Once you have the toolchain installed and the repository cloned the next step is to compile the avionics firmware. We have a wiki page [here](Using-The-Toolchain) that describes that process in detail as well as discussing how to upload the compiled firmware to a board and perform on chip debugging.

## Working on Changes

Before starting to write any code for CU InSpace, please read our [coding standard](https://github.com/CarletonURocketry/guides-and-manuals/blob/master/coding-standards.md).

We have a guide on the workflow for making changes the CU InSpace code [here](https://github.com/CarletonURocketry/guides-and-manuals/blob/master/how-to-do-work.md). In summary, we use issues on our GitHub repo to track who is working on what, we create a new branch for each feature we work on and we create pull request so that features can be reviewed before they are merged into mainline. We also have a small continuous integration pipeline on GitHub which makes sure the project builds without errors and runs our unit tests for every pull request or commit.

One thing that is worth mentioning explicitly here is that things work a lot more smoothly if you ensure that your code compiles cleanly without any warnings before you push it the GitHub. Ideally, every commit should compile without warnings and work properly.

## VS Code

[Visual Studio Code](https://code.visualstudio.com) seems to be the editor all the kids are using these days. I much prefer Vim, but since VS Code is so popular I have create come VS Code configuration files that allow you to easily build and debug our project.

You can download an archive [here](Other/cuinspace-vscode.tar.gz) which will unpack to reveal a folder called `vscode`. If you move this folder into your local copy of the repository and rename it `.vscode` VS Code will use the configuration in it when you open the repository folder.

#### Setting up VS Code

There are a few extensions required to get everything working, and some hoops to jump through if you are using Windows since you will need to configure VS Code to run the project inside of the Windows Subsystem for Linux.

Here is a rough set of steps for what needs to be done to setup VS Code:

1. Install the "Remote - WSL" extension
2. Open your WSL installation as a remote in VS Code
3. Install the "C/C++" extension
4. Install the "Cortex-Debug" extension
5. Download the archive from [here](Other/cuinspace-vscode.tar.gz) which contains our VS Code configuration
6. Unpack the archive and move the resulting `vscode` folder to `.vscode` inside your checkout of our repository
7. Open your checkout of our repository as a folder in VS Code

After completing the above step you should be able to build the project from within VS Code by using clicking "Run Build Task" in the "Terminal" menu. You can also clean the project by clicking "Run Task..." in the same menu then selecting clean. You should also be able to do on-chip debugging inside of VS Code, though you may need to modify some the configuration files a little bit to match the board and debugger hardware you are using.

#### Modifying the VS Code Configuration Files

You will need to modify the VS Code configuration files if you are using a setup other than Windows with WSL or you want to build the avionics firmware for something other then the test variant on the revision B SAMD21 MCU board.

You can select the board and variant you wish to build for as well as the type of debugger hardware (CMSIS-DAP or J-Link) you are using with OpenOCD by changing the environment variables specified near the top of `tasks.json`.

If your toolchain is installed in a location other than `/opt/cortex-toolchain` you will need to edit compiler path in `c_ccp_properties.json` as well as the ARM toolchain path in `launch.json`. `c_ccp_properties.json` also has a number of include paths and preprocessor macros that you may wish to change to reflect whether you are working on code for the SAMD21 or the SAME54. In `launch.json` you may need to modify the `serverpath` field if your OpenOCD executable is something other than `/mnt/c/Program Files/openocd/bin/openocd.exe` and you may want to change the `svdFile` field to have `ATSAME54P20A` instead of `ATSAMD21J18A` if you are using the Big MCU board.
