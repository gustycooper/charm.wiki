<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 0; ALERTS: 1.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Chemu - Charm Computer Emulator

Chemu is a computer emulator that executes Charm binaries. Charm binaries are created by assembling Charm assembly code with Chasm. For example, the command


```
% chasm file.s
```


creates a Charm binary (`file.o`) from the Charm assembly code in `file.s`. The `.o` files created by `chasm` are Chemu executables. The term binary file is somewhat of a misnomer because the `.o` file are text files that can be edited and displayed on a terminal with `cat` or `more`. The `.o` files contain hex numbers that correspond to the assembly code, along with other information that is processed by Chemu. Chemu loads these `.o` files into memory, and you use the Chemu commands to run your program. There are two versions of Chemu. 



* `chemun` - This version of Chemu uses `ncurses` to provide “windows” in a Linux terminal. To run `chemun`, the Linux terminal window has minimal height (lines) and width (characters) requirements. If the terminal window does not satisfy the minimum requirements, `chemun` states the minimum and exits. You may have to reduce the font size to get a window large enough for `chemun`. The current version of `chemun` requires a window with 41 lines and 136 columns.
* `chemut` - This version of Chemu runs directly in a Linux terminal.

Both versions accept the same commands; however, I think you will discover `chemun` to be a more appealing programming experience.

Running Chemu requires a Charm `.o` file as an argument. Chemu loads the `.o` file into memory, and awaits commands from you. You invoke `chemun` or `chemut` as follows, where `file.o` is a Charm `.o` file.


```
% chemun file.o
% chemut file.o
```


`chemu` has several options that can be applied when it is invoked.



* `-o` - This option loads the operating system in the file `os.o` located in the current working directory. The `-o` option is equivalent to the `--os` option. ChOS contains the function `printf` so `-o` option is needed to call `printf`.
* `-fosfilename` - this option loads the operating system in the file `osfilename`. Placing `os.o` in your directory with your `.o` programs is a simpler option. The `-f` option is equivalent to the `--OS` option.
* `-sscriptfilename` - this option executes the Chemu script in `scriptfilename`. A Chemu script file is a text file that contains Chemu commands. Chemu executes the script after loading your `.o` file. The `-s` option is equivalent to the `--script` option.
* `-w` - this option is applicable to `chemun`, and it creates a window with a white background and black letters.. By default `chemun` creates a window with a black background and white letters. The `-w` option is equivalent to the `--white` option.

Once `chemun/chemut` is running, you control the execution of your using Chemu commands.


## Chemun Windows

Figure ISA-14.5 shows the windows when running `chemun`. The Registers sub window shows all registers and their values in the Registers portion of the sub window. The values change as you step through your program. The Registers sub window also shows a memory address that was just changed by a store instruction in the Memory Changed portion. The previous and new values are shown. When a store instruction is not executed, the Memory Changed displays hex f’s. The Instructions sub window shows a 11 instruction pipeline with the instruction pointed to by the `pc` highlighted in red. The five previous instructions and the five next instructions are shown. As you step through your program the displayed instructions are updated. When the instruction pointed to by the `pc` is a branch instruction, the 5 next instructions and the 5 instructions of the branch’s destination are displayed. The Commands sub window is where you type Chemu commands. The results of Chemu commands are displayed in the Results window. `Chemut` displays the same information, but it scrolls in the terminal window. 


![alt_text](images/chemuwindows.png "image_tooltip")



#### Figure ISA-14. Chemun Windows

