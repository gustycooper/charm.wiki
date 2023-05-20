# Chemu Design and Implementation Discussion

Currently, there are three versions of the `chemu` program - terminal, ncurses, and web. All versions share the underlying C code that emulates the Charm ISA. Each provides a different user interface.

* `chemut` - This is a terminal version. `chemu` runs in a terminal, commands are entered, and the information scrolls up in the terminal window.
* `chemun` - This is an `ncurses` version. `ncurses` provides a pseudo windowing environment in a normal Linux terminal. `ncurses` is available on Linux and Unix systems. `ncurses` is a popular package, which seems to work most everywhere. `chemun` runs on my MacOS, Raspberry Pi OS (a variant of Debian), and Ubuntu running as Windows Subsystem for Linux (WSL).
* `charmweb` - This is a browser-based version. `charmweb` consists of Python code to create a Flask server that calls the underlying `chemu` C code, along with the HTML, CSS, and Javascript required to create the browser interface. Lauren Knight, who was a student at UMW at the time, created the initial version of `charmweb` as an independent study. A detailed design description of `charmweb` is in [Charmweb Design, Installation, and Execution](wiki/CharmwebDesign). 

The directory structure for `chemu` consists of the top-level directory `chemu`, which contains the source code for `charmweb`. The directory `chemu/src` contains the underlying C code that implements the emulator. I wanted to create two parallel directories like `charmweb` and `chemusrc` - one for the Flask web code and one the underlying C code. `charmweb` must access the underlying C code and the mechanism for building a Python program that accesses C code does not support selecting relative paths such as `../chemusrc`. The build mechanisms only allow selecting a relative subdirectory, which is what `chemu/src` is. You build `charmweb`

in the `chemu/` directory and the build mechanism reaches down into the `chemu/src` directory to get the C code.

The `makefile` in `chemu/src` builds both the ncurses version (`chemun`) and the terminal version (`chemut`). The C source code has conditional compilation based on the symbol `NCURSES`. Most of the conditional code is in the file `chemu.c`. The symbol `NCURSES` is defined by the `makefile`.

Chemu C code consists of the following files.

* `chemu.c` - the entry point of `chemu`. `chemu.c` contains the function `main`, and contains conditionally compiled code based on the symbol `NCURSES`. If `NCURSES` is defined, `chemu.c` code builds a `chemun` - `chemu` that uses `ncurses` to create four windows in a terminal. The window must be at least 40 lines by 135 columns to support the `ncurses` windows. The windows are a command window, register, window, instruction window, and a results window. Users type `chemu` commands in the command window and the register, instruction, and results windows are updated based upon the command. If `NCURSES` is undefined, `chemu.c` code builds `chemut` - a `chemu` that runs from a normal terminal window. Commands are read from the terminal and output is placed in the terminal. `chemu.c`’s job is to read a command, pass it to `command.c`, and display the results of the command. The results displayed are in data structures.
    * `registers`, `cpsr`, `mem_changed` - global variables owned and updated by `cpu.c`. `chemun` displays these values in the register window.
    * `instinfo` - a `char*` array that various portions of chemu update by calling `addinst()`. `chemun` displays these values in the instruction window.
    * `resvals` - a `char*` array that various portions of chemu update calling `addresult()`. `chemun` displays these values in the results window.
* `command.c` - processes arguments on the command line that invokes `chemu` and processes `chemu` commands that are read by `chemu.c`. `command.c` calls `cpu.c` and `memory.c` to compute the results of the command.
* `cpu.c`, `cpu.h` - emulates the Charm ISA.
* `memory.c`, `memory.h` - emulates memory
* `isa.c`, `isa.h` - contains functions that decode a 32-bit charm instruction and disassembles as 32-bit charm instruction.
* `dict.c`, `dict.h` - implements a key-value dictionary that is used to store labels and their values. The data structures and algorithms are straightforward.
* `bit_functions.c`, `bit_functions.h` - functions for manipulating bits in a 32-bit integer.
* `charmopcodes.h` - definition of the Charm assembly opcodes. 
