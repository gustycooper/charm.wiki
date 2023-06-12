# Charm
Charm defines an Instruction Set Architecture (ISA), and consists of C code that implement a toolchain for programming and running Charm programs. The Charm toolchain can be built and run on Linux or MacOS. If you are a Windows computer user, you can install Windows Subystem for Linux and run the Charm toolchain. This wiki contains documentation describing Charm. If you prefer to read a contiguous document, you can at *[Charm Guide](https://gusty.bike/charm.html)*.
* [CPU - An Introduction](wiki/CPUIntroduction) - An introduction to how a CPU executes instructions stored in memory.
* [Charm Instruction Set Architecture Introduction](wiki/CharmISAIntroduction) - definition of registers, register conventions, instructions, and instruction format.
* Charm Assembly Language - definition of an assembly language programmers can use to write Charm assembly programs.
  * [Charm Assembly Introduction](wiki/CharmAssemblyIntroduction) - An overview of various aspects of Charm Assembly.
  * [Charm Load/Store Instructions](wiki/CharmLoadStore) - description of the various load and store instruction in Charm Assembly.
  * [Charm Move, Shift, Compare Instructions](wiki/CharmMovShfCmp) - description of the move, shift, and compare instructions in Charm Assembly.
  * [Charm Arithmetic and Logic Instructions](wiki/CharmArithmeticLogic) - description of arithmetic and logic instructions in Charm Assembly.
  * [Branch Instructions](wiki/CharmBranch) - description of branch instructions in Charm assembly.
  * [Kernel Mode Instructions](wiki/CharmKernel) - description of kernel mode instructions in Charm assembly.
  * [Instruction Formats](wiki/CharmInstFormats) - description of the instruction formats in Charm assembly. Instruction formats define the bit layout of the binary instructions that correpsond to the assembly instructions.
  * [Charm Interrupt Structure](wiki/CharmInterruptStructure) - description of the interrupt structure defined by the Charm ISA.
  * [Charm Assembly Homework](wiki/CharmAssemblyHomework) - homework questions for Charm Assembly.
* Charm Assembler - chasm - an assembler that translates Charm assembly language to a file format compatible with the Charm Emulator.
  * [Charm Assembly Programming](wiki/CharmAsmProgramming) - description of basic assembly programming in Charm.
  * [Invoking chasm](wiki/InvokingChasm) - description of how to run `chasm` - the Charm assembler.
  * [chasm Homework](wiki/ChasmHomework) - homework questions for `chasm`.
* Charm Emulator - chemu - An emulation of the Charm ISA. The emulation consists of one CPU and main memory. The output of chasm can be loaded into chemu and executed. There are three user interfaces to chemu, each of which has its own executable.  `chemut` is an emulation that uses stdin, stdout, and stderr in a terminal for control and display. As you enter commands the information scrolls in the terminal.  `chemun` is an emulation uses ncurses to create control and display windows in the terminal. It is a quasi-GUI in a terminal window.  `charmweb` embeds the emulator in a browser-based user interface. charmweb consists of a Flask server, HTML, CSS, and Javascript. The Flask server is executed locally and you connect your browser to it.
  * [chemu Introduction](wiki/ChemuIntroduction) - an introduction to the Charm emulator.
  * [chemun Windows](wiki/ChemuWindows) - description and diagram of Charm emulator windwows that are provided by `chemun`.
  * [charmweb Windows](wiki/CharmwebWindows) - description and diagram of Charm emulator windwows that are provided by `charmweb`.
  * [chemu Commands](wiki/ChemuCommands) - description Charm emulator commands. These commands are available in all versions of the emulator user interfaces.
  * [chemu Homework](wiki/ChemuHomework) - homework questions for Charm emulator.
* Assembly Programming
  * [Assembly Loads and Stores](wiki/AssemblyLoadsStores) - load and store instructions are used to move data from and to memory.
  * [Assembly If Statements](wiki/AssemblyIfs) - this section describes how to create if statements using assembly code.
  * [Assembly If Homework](wiki/AssemblyIfHomework) - homework questions for Assembly if statements.
  * [Assembly Loop Statements](wiki/AssemblyLoops) - this section describes how to create loops using assembly code.
  * [Assembly Loop Homework](wiki/AssemblyLoopHomework) - homework questions for Assembly if statements.
  * [Assembly Leaf Functions](wiki/AssemblyLeafFunctions) - this section describes how to define functions and call functions using assembly code. This section defines leaf functions, which are functions that do not call other functions. Simple leaf functions do not require creating a stack.
  * [Assembly Function with Stacks](wiki/AssemblyFunctions) - this section describes how to define functions with a stack on which to allocate local variables and save/restore registers.
  * [Charm Assembly Labs](wiki/AssemblyLabs) - a collection of practice problems you can solve to improve your knowledge of assembly programming. There are labs for loads and stores, if statements, loop statements, and functions.
* [Charm Operating Systems](wiki/CharmOses)
  * [os.s - basic OS](wiki/BasicOs) - Not really an OS, but does provide some services. This is used when learning assembly language programming in a computer architecture class. `os.s` allows programmers to call printf to print variables to the display.
  * [chaos.s - process OS](wiki/ProcessOs) - An OS that manages processes. Has a round-robin scheduler. Also provides a more robust API that `os.s`. Matt Nguyen and I worked together on chaos.s. 
  * [chaos.s API](wiki/ChaosAPI) - API for chaos.s programming.
  * [Chemu -o and -m Options](wiki/ChemuOptions) - When to use -o and -m with Chemu.
  * [Sample chaos.s Session](wiki/SampleChaosSession) - Demonstration of running processes in chaos.s. Shows slow motion of OS context switches.
* [Charm C Compiler](wiki/ChibiCC) - `chibicc` - a compiler that translates C into Charm assembly. I modified [Rui Ueyamm's chibicc](https://github.com/rui314/chibicc) to generate Charm Assembly. For the most part, `chibicc` works, but the generated code follows a stack machine and does not efficiently use the registers. At this time chibicc is more of a novelty. Someday, I may improve the code generator and use it for develop chaos.
* [Charm Linker](wiki/CharmLinker) - a linker that links multiple Charm `.o` files into `a_out.o`. At this time the linker can be used to demonstrate the concepts of linking `.o` files into an executable. I have not used it much. 
* [Charm Object File Format](wiki/CharmLinker#charm-objects)- a description of the Charm object file format.
* [Chasm Design and Implementation Discussion](wiki/ChasmDesign) - a discussion of the high-level design of Chasm.
* [Chemu Design and Implementation Discussion](wiki/ChemuDesign) - a discussion of the high-level design of Chemu.
* [Charmweb Design and Implementation Discussion](wiki/CharmwebDesign) - a discussion of the high-level design of Charmweb.

# [Charm](https://github.com/gustycooper/charm/tree/main) Directory Organization
Charm is organized into a collection of directories.
* [chasm](https://github.com/gustycooper/charm/tree/main/chasm) - contains the source code for the Charm assembler.
* [chemu](https://github.com/gustycooper/charm/tree/main/chemu) - contains the source for the Chemu emulator. This directory has subdirectories. The top-level `chemu` directory contains the source code for `charmweb`.
  * [src](https://github.com/gustycooper/charm/tree/main/chemu/src) - contains the source for the terminal versions of the Chemu emulator. Within this directory, the `make` command makes both `chemut` and `chemun`. The code in the `src` directory is also used by `charmweb`, which reaches down into the `src` directory to get the source code. I would like to create two parallel directories like `charmweb` and `chemusrc` - one for the Flask web code and one the terminal versions - but the build mechanism of `charmweb` do not allow selecting relative paths such as ../chemusrc. The build mechanisms only allow selecting a relative subdirectory.
* [samplecode](https://github.com/gustycooper/charm/tree/main/samplecode) - contains sample Charm assembly code. Files with names like `figisa4.s` correspond to a figure in the Charm wiki.
* [charmos](https://github.com/gustycooper/charm/tree/main/charmos) - contains the source code for the Charm operating systems. There are two versions of the OS. The Charm os.s is not really an OS, but it does provide several services that are executed in Kernel mode. For example, printf and scanf. The Charm chaos.s is an OS manages processes.
* [chibicc](https://github.com/gustycooper/charm/tree/main/chibicc) - contains the source code for the Charm C compiler.
* [chlink](https://github.com/gustycooper/charm/tree/main/chlink) - contains the source code for the Charm linker.

# Installing Charm
Installing Charm consists of several steps - cloning the Charm GitHub repo, installing the Charm Linux Tools, and installing Charmweb.

## Clone the Charm GitHub Repo
Clone the charm repository by entered the following commands. `cd` to your local directory in which to clone Charm.
```
% git clone https://github.com/gustycooper/charm.git
```

After cloning the `charm` git repository, you have the `charm` toplevel directory and several subdirectories. The Charm tools are in the subdirectories: `chasm`, `chemu`, `chibicc`, `chlink`, `charmos`, and `samplecode`. The subdirectories `chasm`, `chemu/src`, `chibicc`, and `chlink` contain source code and makefiles for `chasm`, `chemu`, `chibicc`, and `chlink`. The makefiles build the `chasm`, `chemu`, and `chibicc`, and `chlink` executable programs. Chasm has one executable - `chasm`. Chemu has three executables. Two of the Chemu executables - `chemun` and `chemut` - are Linux programs` . `chemun` is an `ncurses` emulator. `ncurses` provides a quasi GUI interface to `chemu`. Maybe , `chemun` will be your `chemu` of choice. `chemut` is a terminal emulator. As you enter commands in `chemut`, the information scrolls in a terminal window. Chibicc has one executable - `chibicc`. The third Chemu executable is a Flask webserver with HTML that provides a broswer-based interface the the emulator `chemu`. 

## Installing the Charm Linux Tools
You will execute the Charm tools by entering them as commands in a Linux terminal window, just like you enter `ls`, `cd`, `cp`, `pwd`, etc. You must create the Charm executable programs, place the Charm programs in a local `bin` directory and update your the `PATH` environment variable. The followings steps provide details. Steps 1 through 7 establish the Linux / MacOS Charm exectables.

1. `cd` to your home directory (or ~ (squiggle) directory) and create a bin directory.
```
% cd
% mkdir bin
```

2. `% cd` to your `charm/chasm`, make `chasm`, and copy to your `~/bin`.
```
% cd to your charm/chasm
% make
% cp chasm ~/bin
```

3. `% cd ../chemu/src`, make `chemu` executables, and copy to your `~/bin`.
```
% cd ../chemu/src
% make
% cp chemut ~/bin
% cp chemun ~/bin
```

4. `% cd ../../chibicc`, make `chibicc` executable, and copy to your `~/bin`.
```
% cd ../chibicc
% make
% cp chibicc ~/bin
```

5. `% cd ../chlink`, make `chlink` executable, and copy to your `~/bin`.
```
% cd ../chlink
% make
% cp chlinker ~/bin
```

6. Update the `PATH` variable in your `.bash_profile` to contain your `~/bin` directory. The `.bash_profile` is located in your `~` (or home directory). If your `~` directory does not have a `.bash_profile`, create one.
```
% cd
% vim .bash_profile  - mine is .zprofile, add the following lines
PATH="/Users/gusty/bin:${PATH}"
export PATH
```

    Note `/Users/gusty` is my `~/bin` directory. Update `/Users/gusty` to match your `~/bin` directory. It may be `/usr/your_name`.

7. Execute your `.bash_profile` to enable your updated `PATH` variable. You initially do this. Subsequently, your `bash_profile` will be executed when you login.
`% source ~/.bash_profile`

## Running the Charm Linux Tools
After successfully completing steps 1 through 7, you can enter `chasm`, `chemun`, `chemut`, and `chibicc` and your shell will execute them in your `~/bin` directory, just like it executes `ls`, `cat`, `gcc`, etc. from a `bin` directory.

If you use a shell other than Bash, you will have to adjust steps 6 and 7. For example, I use `zshell` on my Macs, and I must edit my `.zprofile` file.


## Installing Charmweb
8. `% cd charm/chemu`
9. If you’re running Ubuntu within Windows, run the following command:  
`sudo ./dependencies.sh`  
This will take about 5 minutes to finish executing.
This downloads and installs binaries required to run the setup script in the next step
10. Run the setup script using the following command  
`./setup.sh`  
This creates a virtual Python environment and installs the necessary Python modules to run chemuw

## Running Charmweb
Steps 8, 9, and 10 installed Charmweb. To run Charmweb, `% cd charm/chemu`, and then enter `% ./run.sh`.
* Navigate to `http://127.0.0.1:5000` in your web browser to use the emulator
* When you’re done, go back to your terminal, hold the CTRL (Control on Mac) key and press C to terminate the web server
