# Chlinker - Charm Linker

Charm has a linker that links multiple `.o` files together in `a_out.o`. When programming in Charm assembly language, .label directives create global identifiers which are denoted in the `.o` file and `.extern` directives reference external identifiers. Instructions that reference external identifiers are denoted in the `.o` file. The Charm linker resolves the external references creating the file `a_out.o`, which can be executed in Chemu. You cannot link `.o` files that result from `.s` files that have either `.data` or `.text` sections with non-contiguous addresses. For example, if your .s file has one `.text` `300` with a function and a second `.text` `700` with another function, you cannot use that `.o` with `chlinker`.

## Invoking Chlinker

NAME 

`chlinker` -- Charm linker

SYNOPSIS

```
chlinker code1.o code2.o
```

DESCRIPTION

`chlinker` links multiple `.o` input files into `a_out.o`, with error messages to standard error.

OPTIONS

* ` -o file : name the resulting a_out.o file` - The input `.o` files are combined into the file `file` instead of the default `a_out.o` file.
* ` -v : turn on verbose more` - The verbose flag is primarily used when debugging `chlinker`. Various extra information is contained in the output, which shows more detail than just the resulting `a_out.o` file.

SAMPLE INVOCATIONS

* Invoke `chlinker` to link two `.o` files and create the “binary” `a_out.o`.

```
 	% chlinker code1.o code2.o
```

* Invoke `chlinker` to link two `.o` files and create the “binary” `gusty.o`.

```
 	% chasm -o gusty.o code1.o code2.o
```

## Charm Object File Format

Chasm and Chlinker generate Charm .o files. Chemu reads Charm .o files so that the programmer can execute them. Invoking `chibicc` `-c` `file.c` generates both a `file.s` and a `file.o` so it appears as if `chibicc` generates a `.o`; however, `chibicc` generates a `.s` and runs `chasm` to generate the `.o`. 

The Charm `.o` file consists of a sequence of lines, where each line is one of the following.

* Hex number (e.g., `0x90000214`, `0x00000100`) - the number is either a 32-bit data item (if in `.data`) or a 32-bit instruction (if in `.text`).
* `.data` `[hex` `number]` - this defines a data section that Chemu loads into memory at the address of the hex number. For example, `.data` `0x100` loads all numbers following the directive into memory addresses `0x100`, `0x104`, `0x108` and so on. The memory addresses are incremented by 4 until another `.data` or `.text` directive with a number is encountered.
* `.text` `[hex` `number]` - this defines a text (code) section that Chemu loads into memory at the address of the hex number. For example, `.text` `0x200` loads all numbers following the directive into memory addresses `0x200`, `0x204`, `0x208` and so on. The memory addresses are incremented by 4 until another `.data` or `.text` directive with a number is encountered.
* Hex number with 5 X’s followed by an identifier. For example, the line  \
`0x101XXXXX` `gusty` is a load register with the external identifier `gusty`.
* `.ymbl` - this defines a symbol section. Symbols are not loaded into memory like code and data, but they are available for use within Chemu. For example, setting breakpoints, dumping memory, and listing memory.
* `identifier` `hex_number` `decimal_number` - this defines the symbol identifier to be located at address `hex_number`, which is in either data (`decimal_number` is 1) or text (`decimal_number` is 2). For example, a line with `cooper` `0x104` `1` defines the identifier `cooper` to be located at address `0x104` and it is in the data section.

## Sample .s, .o files Linked Together

This section shows four files - `f1.s`, `f1.o`, `f2.s`, `f2.o` and `a_out.o`. Chasm created the `f1.o` and `f2.o` files, and Chlinker created `a_out.o`.


```
f1.s					f1.o					a_out.o
.data 0x100				.data 0x100				.data 0x100
.label a									0x0000000a
10					0x0000000a				0x00000014
.label cooper									.data 0x108
20					0x00000014				0x00000100
.extern gusty									0x00000200
.text 0x200				.text 0x200				.text 0x200
ldr r0, a				0x10000100				0x10000100
ldr r1, cooper				0x10100104				0x10100104
add r0, r0, r1				0x50001000				0x50001000
ldr r1, gusty				0x101XXXXX gusty			0x1010010c
add r0, r0, r1				0x50001000				0x50001000
.local end									0x90000214
bal end					0x90000214				.text 0x218
					.ymbl					0x10000108
					a 0x100 1				0x1010010c
					cooper 0x104 1				0x50001000
										0x10100104
										0x50001000
f2.s					f2.o					0x9000022c
.data 0x100				.data 0x100				.ymbl
.label x									a 0x100 1
0x100					0x00000100				cooper 0x104 1
.label gusty									gusty 0x10c 1
0x200					0x00000200				x 0x108 1
.extern cooper
.text 0x200				.text 0x200
ldr r0, x				0x10000100
ldr r1, gusty				0x10100104
add r0, r0, r1				0x50001000
ldr r1, cooper				0x101XXXXX cooper
add r0, r0, r1				0x50001000
.local end
bal end					0x90000214
					.ymbl
					gusty 0x104 1
					x 0x100 1
```

## chare object file form

This is a two word header. I will link to this from another wiki page.
