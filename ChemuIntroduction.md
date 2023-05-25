# Chemu - Charm Computer Emulator

Chemu is a computer emulator that executes Charm binaries. Charm binaries are created by assembling Charm assembly code with Chasm. For example, the command

```
% chasm file.s
```

creates a Charm binary (`file.o`) from the Charm assembly code in `file.s`. The `.o` files created by `chasm` are Chemu executables. The term binary file is somewhat of a misnomer because the `.o` file are text files that can be edited and displayed on a terminal with `cat` or `more`. The `.o` files contain hex numbers that correspond to the assembly code, along with other information that is processed by Chemu. Chemu loads these `.o` files into memory, and you use the Chemu commands to run your program. 

There are three versions of Chemu. 

## Chemu Options

* `chemun` - This version of Chemu uses `ncurses` to provide “windows” in a Linux terminal. To run `chemun`, the Linux terminal window has minimal height (lines) and width (characters) requirements. If the terminal window does not satisfy the minimum requirements, `chemun` states the minimum and exits. You may have to reduce the font size to get a window large enough for `chemun`. The current version of `chemun` requires a window with 41 lines and 136 columns.
* `chemut` - This version of Chemu runs directly in a Linux terminal.
* `charmweb` - This version of Chemu runs in the context of HTML and a Flask server. The flask server runs locally in the Linux environment on your computer. You access it by entering `http://127.0.0.1:5000` in your browser.

All versions accept the same commands. The `chemut` version is useful for copying / pasting the results of testing. The `chemun` version is a more appealing programming experience. The `charmweb` version is nice for those who enjoy a browser-based interface.

Running Chemu requires a Charm `.o` file as an argument. Chemu loads the .o file into memory, and awaits commands from you. You invoke `chemun` or `chemut` as follows, where `file.o` is a Charm `.o` file. `charmweb` includes a file picker interface.

```
% chemun file.o
% chemut file.o
```

`chemu` has several options that can be applied when it is invoked.

* `-o` - This option loads the operating system in the file `os.o` located in the current working directory. The `-o` option is equivalent to the `--os` option. The file `os.o` is a simple OS that contains functions like `printf` so `-o` option is needed to call `printf`. The OS is loaded first so the PC is set to the start address of the user’s program.
* `-fosfilename` - this option loads the operating system in the file `osfilename`. Placing `os.o` in your directory with your `.o` programs is a simpler option. The `-f` option is equivalent to the `--OS` option. The OS is loaded first so the PC is set to the start address of the user’s program.
* `-m` - This option loads the operating system in the file `chaos.o` located in the current working directory. The `-m` option is equivalent to the `--ms` option. The file `chaos.o` is an OS that manages processes, with `struct` `proc`, scheduler, interrupt handlers, etc. The OS is loaded second so the PC is set to the start address of the OS.
* `-gosfilename` - this option loads the operating system in the file `osfilename`. Placing `chaos.o` in your directory with your `.o` programs is a simpler option. The `-g` option is equivalent to the `--MS` option. The OS is loaded second so the PC is set to the start address of the OS.
* `-sscriptfilename` - this option executes the Chemu script in `scriptfilename`. A Chemu script file is a text file that contains Chemu commands. Chemu executes the script after loading your `.o` file. The `-s` option is equivalent to the `--script` option.
* `-w` - this option is applicable to `chemun`, and it creates a window with a white background and black letters. By default `chemun` creates a window with a black background and white letters. The `-w` option is equivalent to the `--white` option.

Once `chemun/chemut/charmweb` is running, you control the execution of your using Chemu commands.

