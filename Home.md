# Charm
Charm consists of several components. The Charm toolchain can be built and run on Linux or MacOS. You can read more at *[Charm Guide](https://gusty.bike/charm.html)*.
* [Charm Instruction Set Architecture](wiki/CharmISA) - definition of registers, register conventions, instructions, and instruction format.
* Charm Assembly Language - definition of an assembly language programmers can use to write Charm assembly programs.
* Charm Assembler - chasm - an assembler that translates Charm assembly language to a file format compatible with the Charm Emulator.
* Charm Emulator - chemu - An emulation of the Charm ISA. The emulation consists of one CPU and main memory. The output of chasm can be loaded into chemu and executed. There are three user interfaces to chemu, each of which has its own executable.
  * chemut - Emulation uses stdin, stdout, and stderr in a terminal for control and display.
  * chemun - Emulation uses ncurses to create control and display windows in the terminal.
  * charmweb - Emulation is embedded in HTML and a Flask server, which runs locally on your computer.
* Charm C Compiler - chibicc - a compiler that translates C into Charm assembly. I modified [Rui Ueyamm's chibicc](https://github.com/rui314/chibicc) to generate Charm Assembly. For the most part, chibicc works, but the generated code follows a stack machine and does not efficiently use the registers. 
* Charm Linker - a linker that links multiple Charm .o files into a_out.o. At this time the linker can be used to demonstrate the concepts of linking .o files into an executable. I have not used it much.
* Charm OS - There are two versions of the OS.
  * os - a simple OS that allows the assembly programs to call printf and scanf.
  * chaos - an OS that supports processes.
