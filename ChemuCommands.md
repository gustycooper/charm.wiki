## Chemu Commands

All versions of Chemu accept the same commands. Most commands are one letter. I think you will enjoy the brevity of the commands once you have used them a bit. The Chemu command interpreter examines the first letter for most commands and ignores the rest. This means you can enter the word `break` as a command and it is processed as a `b` command to set a breakpoint. When using numbers as command arguments, the numbers can be decimal or hex. Hex numbers have a `0x` prefix. Memory is a sequence of bytes. The term word is a 32-bit quantity or sequence of 4 consecutive bytes. For example, if you dump words from memory location 100, you will see 32-bit quantities.


### Running Charm Code - Step and Breakpoint Commands

The step, step over, slow motion, and breakpoint commands allow you to execute Charm code. When you run a C or Java program, you usually just run the code. You often have some `printf` and `scanf` calls in your code that provide indications that it is running. You typically do not run Charm code like running a C program. Charm programs are smaller where you are learning the basics of assembly programming. You may want to execute one (or a few) assembly instructions at a time.  After executing some Charm instructions, you examine registers and memory to see the state of Chemu to determine if your code executed correctly. You can execute a single Charm instruction or you can execute multiple Charm instructions. The `pc` (or `r15`) contains the address where execution begins. A single step command (`s`) executes one Charm instruction. A single step command performs the Fetch-Decode-Execute cycle for one Charm instruction. A multiple step command (`s <n>`) executes the next `n` instructions, where `n` is a number. For example, you can execute the next 22 instructions by entering 

```
> s 22
```

Chemu does have a `run` command, but it is used after you have verified your program executes correctly using `s`(tep) commands. The Chemu `run` command is used for system level testing. For example, you may have a Charm program that calls Charm OS `printf`. You have tested your program using steps and breakpoints. You want a complete run that demonstrates the entire program. When doing this, you place a branch to self at the end of your `main` function. The following is a sample branch to self. All of the Figures in this module with Charm assembly code are terminated with branches to self.


```
.label end
bal end
```

When Chemu loads your `.o` file, the `pc` is set to the address in the last `.text` directive. If you have formatted your `.s` file correctly, this means your program is ready to execute after loading the `.o` file into Chemu. Otherwise, you must set the `pc` to the start address of your program. Chemu has a step (`s`) command, step over (`so`) command, `run` command, and a slow motion (`sm`) command.


* `s` - This is the **step** command, and it executes one Charm instruction. The step command does a fetch, decode, and execute of one Charm instruction
* `s <n>` - This **step** command executes `<n>` instructions, where `<n>` is a number. For example, the command `s` `100` executes 100 instructions. If an instruction to be executed has a breakpoint set, `step` `<n>` returns without executing that instruction because you have hit the breakpoint. `step` `<n>` also returns before executing `<n>` instructions if an Chemu encounters an illegal instruction, accesses memory that does not exist, or executes an instruction that branches to itself. The maximum number on the step command is 30000. 
* `so` - This is the **step over** command. If the current instruction is a `blr` instruction, you can issue the `so` command to step over the function call. This means the entire function is executed and you stop at the instruction immediately following the `blr` instruction.
* `run` - Runs a program until you have hit a breakpoint, encounters an illegal instruction, accesses an invalid memory address, or encounters a branch to self. When learning to program in Charm assembly, use `s`(tep) commands to verify your program is correct before using a `run` command.
* `sm n <m>` - The **slow motion** command. `sm` executes `n` instructions in slow motion. The slow motion command allows you to watch your program as it executes. You can watch the instructions execute, the registers change, and memory change. The default is to execute one instruction per second. The `<m>` parameter changes the period to be between 1 and 5 seconds. For example, `sm` `25` `4` executes 25 instructions with a gap of four seconds between each instruction. The first instruction is executed, then Chemu waits 4 seconds and the second instruction is executed, then Cheum waits 4 seconds and the third instruction is executed, and so on.
* `s`, `so`, `run`, and `sm` results - The results of executing a `s` (step), `so` (step over), `run`, or `sm` (slow motion) command is one of the following. 
    * One instruction is executed and the PC points to the instruction following the current instruction.
    * `breakpoint: <addr of breakpoint>` - indicates you have hit a breakpoint. The address of the breakpoint is displayed.
    * `branch to self:` - indicates you have encountered a branch to self instruction. A branch to self is a tight loop and looks like the following.

        ```
        .label self
        bal self             // branch to self
        ```

    * `Instruction mem access error: pc: <addr>, inst: <inst>` - indicates your program attempted to access an illegal memory address. The address of the instruction and the hex value of the instruction is displayed.
    * `Illegal instruction: pc: <addr>, inst: <inst>` - indicates your program attempted to execute an illegal instruction. The address of the instruction and the hex value of the instruction is displayed.
    * `waiting on input from scanf:` - indicates your program has executed a `scanf` call and is waiting on input from `scanf`. After entering your input, you must resume execution by entering a `s` (step), `so` (step over), `run`, or `sm` (slow motion) command.
* `st` - Control the total number of instructions (or steps) before stopping. The default total number of instructions is 500. If you enter a `run`, `s <n>`, or `sm <n>` command and your program executes 500 instructions, Chemu will stop. Establishing a total number of instructions is handy when you are testing loops, which can get hung iterating. This allows you to see where your program is hung.
    * `st` `<n>` - The total steps command establishes the total number of instructions (or steps) Chemu executes before stopping. 
    * `st` - display the total number of instructions executed - equivalent to the total number of steps. The total begins at 0. Each time you use a register command set `r15` (`pc`), the total is reset to 0.
* `smb`, `smu` , and `smt` - Control how slow motion executes. 
    * `smb` - Enable slow motion in **both** kernel and user mode. Slow motion in both kernel and user mode is default.
    * `smu` - Enable slow motion in user mode only. This disables slow motion on code that executes in kernel mode, which is part of the operating system (`chaos`). This allows you to slowly watch the instructions of your procs, but zip through the OS code that processes interrupts and service calls by your procs.
    * `smt` - Enable a timer interrupt in slow motion. By default a timer interrupt is generated after executing 10 user mode instructions.
    * `smt <n>` - Enable a timer interrupt in slow motion after executing `<n>` instructions.

Chemu has two breakpoints - breakpoint 0 and breakpoint 1.

* `b <addr>` - the `b` command (or Breakpoint 0 command) sets a breakpoint at address `<addr>`. For example, `b` `0x748` sets a breakpoint at address `0x748`. You can use Charm symbols for the breakpoint address. For example, you can set a breakpoint on the label `else` in the following code, by entering the `b` `else` command. You clear a Breakpoint 0 by entering `b -1`

    ```
    ldr r0, a
    cmp r0, 10
    bne else
    mov r0, 2
    bal endif
    .label else      > b else sets a breakpoint at this address
    mov r0, 1
    .label endif
    str r0, b
    ```

* `b1 <addr>` - the `b1` command (or Breakpoint 1 command) sets a second breakpoint at address `<addr>`. You clear Breakpoint 1 by entering `b1 -1`
* `b`  - display the breakpoint addresses

### Register Commands

The register commands allow you to view and modify the contents of registers. 

* `r` - show all Charm registers. When running `chemun` or `charmweb` the registers are always displayed in the register window so this command does not show new information. When running `chemut`, this command shows all registers and their values.
* `r 1` - show one Charm register. For example, `r` `1` shows register 1. The number after `r` is the register to show, and it can be 0 to 15. For example, `r` `14` shows register 14. This command is more useful in `chemut` than `chemun` and `charmweb`, where you see all registers in the register window.
* `r 1 0x10` - modify a Charm register. `r 1 0x10` puts 16 into register 1 (`r1`). The first number after `r` is the register to be modified, and the second number after `r` is the value to put in the register. The register number can be 0 to 15.  The value is a number - decimal (positive or negative) or hexadecimal.
* `rk` - show the meanings of several Charm kernel registers. The `rk` command displays the kernel register numbers that map to the kernel status register, kernel stack pointer, kernel link register, interrupt status register, interrupt stack pointer, and the interrupt link register. For example, kernel register 1 maps to the kernel status register. The following is displayed by the `rk` command.

```
r0:cpsr, r1:kpsr, r2:kr13, r3:kr14, r4:irsr, r5:ir13, r6:ir14
```

* `rk 1` - show the value of a Charm kernel register. For example, `rk 5` shows kernel register 5, which is the interrupt stack pointer. The number after r is the register to show, and it can be 0 to 15. For example, `rk 14` shows kernel register 14.
* `rk 1 0x10` - modify a Charm kernel register. `rk 1 0x10` puts 16 into kernel register 1 (kr1), which is the kernel status register. The first number after r is the register to be modified, and the second number after r is the value to put in the register. The register number can be 0 to 15.  The value is a number - decimal (positive or negative) or hexadecimal.

The next two register commands generate random numbers and place them into registers. I thought these commands would be useful in generating test cases; however, they are not as useful as I originally thought. The commands exist for now. They may be deprecated in the future.

* `r 1 r` - modify reg 1 with a random 32-bit number
* `r 1 rN` - modify reg 1 with a random number
    * `N=1`, random number between 0 and 100. E.g., `> r 4 r1`
    * `N=2`, random number between 0 and 200. E.g., `> r 4 r2`
    * `N=-1`, negative random number between 0 and -100. E.g., `> r 4 r-1`
    * `N=-2`, negative random number between 0 and -200. E.g., `> r 4 r-2`

### Memory Commands

The memory commands allow you to view and modify the contents of memory. Dumping memory displays the values of memory locations as hex numbers. You can dump memory words (32-bit quantities) using the `d` command or bytes (8-bit quantities) using the `db` command. Listing memory, using the `l` command, displays the values of memory locations as Charm instructions. Listing memory disassembles memory words. Using dump and list commands without an address operand, continues from where the previous dump or list command finished. The number of words/bytes dumped/listed is sticky, which means it stays the same until it is changed by including a length on a dump/list command. Then it sticks to that value until it is changed again. 

* `d` - dump 32 words of memory, starting at the address where the last dump ended. Display each word as an 8-digit hex number that is a 32-bit Big-Endian value. The first time you enter a `d` command without a number, the dump begins at address 0 and the number of words to dump is 32. The number of words remains 32 until you change it with a `d` `address` `length` command.
* `d 500` - dump 32 words of memory starting at memory address 500 as 32-bit quantities. The number of words dumped depends on your use of a `d` `address` `length` command.
* `d 500 0x30` - dump 48 (0x30 is 48) words of memory as a sequence of words, starting at address 500. The first number, 500, is the address at which to begin dumping. The second number, 0x30, is the number of words to dump. The 0x30 is sticky, which means subsequent `d` or `db` commands without a length dumps 48 units - `d` dumps 48 words and `db` dumps 48 bytes..
* `db` - dump 32 bytes of memory, starting at where the last dump ended. Display each byte as a 2-digit hex number.
* `db 500` - dump 32 bytes of memory starting at 500 as 8-bit quantities.
* `db 500 0x30` - dump 48 (0x30 is 48) bytes of memory as a sequence of bytes, starting at address 500. The first number, 500, after `db` is the address at which to begin dumping. The second number, 0x30, is the number of bytes to dump. The 0x30 is sticky, which means subsequent `d` or `dw` commands without a length dumps 48 units.
* `l` - list 16 instructions (words) of memory, starting at where the last list ended. list disassembles 32-bits (4 bytes) from numbers back to their Charm instructions. The first time you enter a `l` command without a number, the list begins at address 0 and the number of instructions listed is 16. 
* `l 500` - list 16 instructions (words) of memory starting at 500
* `l 500 32` - list 32 instructions (words) of memory starting at 500. The first number, 500, after `l` is the address at which to begin listing. The second number, 32, is the number of instructions to list. The 32 is sticky, which means that subsequent `l` commands without a length lists 32 instructions.
* `m 100 606` - modify memory address word 100 with 606. The first number, 100, after `m` is the address to modify. The second number, 606, is the value to place in memory locations 100, 101, 102, and 103.
* `mb 100 0x10` - modify memory address byte 100 with 0x10. The first number, 100, after `m` is the address to modify. The second number, 0x10, is the value to place in memory location 100. The second number can be a letter, in which case the ASCII value of the letter is placed in the byte, e.g., `m 100 a`, places the number 0x61 in memory location 100.
* `cp 500 abc` - copy `abc` to address 500, null terminated. Note that you cannot copy a string with spaces in it. You would have to enter `cp` `500` `gusty_cooper`, where the `_` serves as a space. The resulting string in memory is null terminated. The size of the string is rounded up to be multiple of 4 bytes. 

The next two memory commands generate random numbers and place them into memory. I thought these commands would be useful in generating test cases; however, they are not as useful as I originally thought. The commands exist for now. They may be deprecated in the future.

* `m 100 r` - modify memory address 100 with a random 32-bit number
* `m 100 rN` - modify memory address 100 with a random number
    * N=1, random number between 0 and 100
    * N=2, random number between 0 and 200
    * N=-1, negative random number between 0 and 100
    * N=-2, negative random number between 0 and 200

### Miscellaneous Commands

* `q` - quit - exit Chemu.
* `0x54` - Entering a hex number results in the corresponding decimal number being displayed, which for this sample is `decimal: 84`.
* `0d84` - Entering a decimal number prefixed with `0d` results in the corresponding hexadecimal number being displayed, which for this sample is `hex: 0x54`. Note that this command requires you to prefix the decimal number with `0d`.
* `pl` - show pipeline. The pipeline is 11 instructions with the instruction to be executed in position 5. The 5 previous instructions and the 5 next instructions are displayed. When the instruction to be executed is a branch instruction, 10 next instructions are displayed - the 5 immediately after the current and the 5 of the branch destination address. When running `chemun`, the Instructions window shows the pipeline on each step command; however, the `pl` command can be used. The following is a sample pipeline.

    ```
    0x00000700: sub r13, r13, #100
    0x00000704: str r14, [r13, #84]
    0x00000708: str r12, [r13, #80]
    0x0000070c: mov r12, r13
    0x00000710: str r6, [r13, #76]
    0x00000714: str r7, [r13, #72]<- pc
    0x00000718: str r10, [r13, #68]
    0x0000071c: mov r6, #0
    0x00000720: str r6, [r13, #48]
    0x00000724: mov r7, #4
    0x00000728: str r7, [r13, #-4]!
    ```

* `y` - display symbols in the `.o` file and their corresponding addresses. Symbols (or identifiers) are defined with `.label`, `.variable`, `.array`, `.structure`, `.pointer`, `.float`, `.function.`, `local`, and `.extern` directives. These symbols are available in `chemu` and can be used on `d`, `db`, `l`, `b`, and `b1` commands.
* `ld file.o` - load `file.o` into memory. Most of the time, we simply load a `file.o` when we invoke Chemu. The `ld` command allows multiple loads, but you must be careful to not overwrite a previous load.
* `< chemu.txt` - run the script `chemu.txt`, which is a text file containing Chemu commands. A Chemu script file can be handy when running test cases. You can create a collection of commands that establish test parameters and easily execute them as a script.
* `v` - Turn verbose off (off by default). This is useful for seeing more information as the Chemu computer executes. The verbose flag is used by me when I need to see more information - like for testing and debugging the Chemu emulator code. 
    * `v` anything - Turn verbose on
    * `v` by itself - Turn verbose off
* `.ls` - run the `ls` command as a child process. The . prefixes Linux commands. Using this command is not as useful as I originally envisioned. It is better to simply use another terminal window. Using this command in `chemun` does not work well because Linux commands write to `stdout`, which messes up the look of the ncurses windows. The . prefixes may be deprecated in the future.

### Process Commands

Process commands are applicable when running `chaos`, the Charm Operating System that manages processes. See the section `chaos` Operating System for more information on chaos. Timer interrupts are needed for chaos to perform context switches between processes. Chemu and `chaos` do not have a hardware timer that generates and interrupts. Instead, a timer interrupt is generated after executing a specific number of instructions. Timer interrupts are generated in slow motion mode.

* `smt` - Control how timer interrupts are generated. 
    * `smt` - This causes timer interrupts to be generated when running in slow motion. The default is to generate a timer interrupt every 10 instructions that are executed in user mode.
    * `smt <n>` - This changes the slow motion timer interrupt to be generated every <n> instruction.
    * `smt 0` - This turns off the slow motion timer interrupt and resets the period to be 10 instructions.
* `ps` - Display the processes.
* `ps <pid>` - Display information about the process with `pid`.
* `ps <pname>` - Display information about the process with `pname`.
