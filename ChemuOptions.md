## Chemu -o and -m Options

The `-o` and `-m` Chemu options are used to load an OS in addition to the users `.o` program. The `-o` option is used to load `os.s` and the `-m` option is used to load `chaos.s`.

When Chemu is invoked with the `-o` option, the file `os.o` (located in the current working directory) is loaded before loading the users `.o` program, which establishes the environment. When the users `.o` program is loaded, the PC is set to the user’s program’s start address and the CPU begins execution in user mode. The initial lines of `os.s` are the following, which establish the addresses described above.

```
// r13 set to 0x5000
.stack 0x5000
// Base address of interrupt vector table
.data 0x7ff0
0x6000        // address of OS for ker instruction
// OS base address
.text 0x6000
// OS code is placed here
```

When Chemu is invoked with the `-m` option, the file `chaos.o` (located in the current working directory) is loaded after loading the users `.o` program. This sets the PC to the start address of `chaos.s` and the CPU begins execution in kernel mode.
