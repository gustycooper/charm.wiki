# Assembly Programming - Chasm

Chasm is the Charm assembler. When performing assembly programming, you create algorithms and data structures just like regular programming; however, you must think at a low-level to create assembly programs. We work primarily with 32-bit integers for our data. We create simple integer variables and integer arrays. We create both static variables and variables on a function’s stack. Chasm has several directives that allow you to define data sections, define code sections, define the program’s start address that Chemu places in the `pc` as a program is loaded, define the start address of the stack that Chemu places in the `sp` as a program is loaded, and define the addresses of functions that are in ChOS.

You create Charm assembly code with a text editor. By convention, assembly code is placed in a file with a `.s` extension. Your assembly code consists of a sequence of Chasm lines, which are defined in the next subsection. Chasm translates the `file.s` to a `file.o`, which is executed in Chemu.


## Chasm Lines

A `chasm` program is a text file with a sequence of lines. By convention, assembly code is placed in a file with a `.s` extension. A chasm line can be a maximum of 128 characters. Keep lines under 128 characters. Be careful with lengthy comments. Each line is one of the following.



* `.text` directive - informs `chasm` that lines following are code. `chemu` sets `r15` to the address on the last `.text` directive processed in the `.s` file, which becomes the entry point of your program.
    * `.text` `address` - Marks a text section with an address, where `address` is a positive chasm number. Subsequent assembly instruction lines are located at `address`, `address+4`, `address+8` and so on.
    * `.text` - Marks a text section without an address. The address from the previous section is continued.
    * The lines following a `.text` directive typically contain Charm instructions and `.label` directives, which comprise your program.
    * `chasm` translates the Charm instructions into their corresponding binary into the resulting `.o` file. When `chemu` loads the `.o` file, the code is placed into the addresses defined on `.text` directives.
* `.data` directive - informs `chasm` that lines following are static data.
    * `.data` `address` - Marks a data section with an address, where `address` is a positive chasm number. Subsequent lines with data are located at `address`, `address+4`, `address+8` and so on.
    * `.data` - Marks a data section without an address. The address from the previous section is continued.
    * The lines following a `.data` directive typically contain Charm numbers, `.label` directives, and `.string` directives, which comprise the static data of your program.
    * `chasm` translates the Charm numbers and strings into their corresponding binary into the resulting `.o` file. When `chemu` loads the `.o` file, the data is placed into the addresses defined on `.data` directives.
* `.stack` `address` directive - informs `chasm` that the stack pointer (`sp`, `r13`) is to be initialized with `address`, where `address` is a positive `chasm` number. `chasm` translates the `.stack` information into the resulting `.o` file such that `chemu` sets `r13` to `address` when a program is loaded into memory.
* `.label` `identifier` directive - Defines a chasm identifier that can be used on load, store, branch, and `mva` instructions. The address of the line following the `.label` directive is associated with the identifier provided on the `.label` directive. The `identifier`s defined with `.labe`l are global. The identifier and its address are part of the `chasm` output file. These symbols are recognized by `chemu`. You can use them as addresses on the `chemu` commands `d`, `db`, `l`, and `m`. The `chemu` command `y` shows all symbols.
* Alternative ways to create identifiers. Identifiers are used for variables, arrays, structures, functions, and destination labels for branches. You can use the .label directive for all variables, arrays, structures, functions, and destination labels. You can alternatively use directives that may make your assembly code more readable. There is no difference in these alternatives other than what you read. The alternative directives are `.variable`, `.array`, `.structure`, `.pointer`, `.float`, and `.function`
* `.local` `identifier` directive - Defines a chasm identifier that can be used on load, store, branch, and `mva` instructions. The address of the line following the `.local` directive is associated with the identifier provided on the `.local` directive. The `identifier`s defined with `.local` are local. The identifier and its address are not part of the `chasm` output file. 
* `.extern` `identifier` directive - Defines a chasm identifier that is external to the .s file. The `identifier` can be used on load, store, branch, and `mva` instructions. The `identifier` is defined in another .s file using a `.label` directive. When the `.o` file referencing `identifier` is linked with the `.o` file defining `identifier`, the correct address is placed in the resulting `a_out.o` file.
* `.string //This is a string` - Defines a chasm string. The ASCII characters are generated in the resulting code. Blanks at the end of the string and in front of the `\n` on the line are included in the string. Generated strings in the code are null terminated and allocated a multiple of four bytes. For example the string `Gusty` is allocated 8 bytes, the last three bytes are null. The string `four` is allocated 8 bytes - 4 bytes for the letters `f` `o` `u` `r`, 1 byte for null termination, and 3 bytes for a multiple of 4.  \
 \
The directive `.string` is not the ideal way to implement strings, but it was easy to add to `chasm`. In the future, I may replace the `.string` directive with double quoted `"strings"` that are used in most programming languages.
* number - is a 32-bit number, which is either an integer or a floating point. Integers can be decimal or hexadecimal. Numbers are formally defined in the section **Chasm Numbers**. Sample numbers are the following. When placing a number on a line, you do not use the `#` prefix. You can only use floating point numbers on a line. When using a number in an instruction, the prefix of `#` is optional. 
    * `123` or `#123`
    * `-123` or `#-123`
    * `0x123` or `#0x123`
    * `3.4`
    * `234.56E-3`
* instruction - is a valid `chasm` instruction - see previous sections that describe Charm Instructions. Sample instructions are
    * `add r0, r1, r2`
    * `orr r7, r8, 0xaa`
    * `ldr r2, [r4, r5]`
    * `ldr r1, [r2], r2`
    * `mov r0, r1`
    * `mov r5, 25`
    * `ldr r4, var_a`
* comment - A pair of slashes `//` introduce a comment. A comment can be the entire line or a continuation comment on a line.
    * `// This is a comment on a line`
    * `mov r5, #3 // this is a continuation comment`
* Include statements - Used to include the contents of another file within the assembly stream. The format of an include statement is the following, where the # is in column 0 of the line and the space following include is in column 8, and the filename begins in column 9, and the filename does not contain spaces. \
`Column: 0123456789`

    ```
            #include filename
    ```


* Macros - Macros have two parts to them. The first part is defining a macro. The second part is invoking a macro. Macros are defined with #define. Macro definitions equate an identifier with a number, a register, or another identifier, or a parameterized macro. Macros are invoked by using the identifier or parameterized macro in your assembly code. The following demonstrates the use of macros.

    ```
    #define PROC_SIZE 64
    #define push[X] str X, [sp, -4]!

    push[r1]                      // push3 proc's start addr on stack
    mul r1, r0, PROC_SIZE         // mul by sizeof ptable entry

    ```



## Chasm Identifiers

An identifier begins with a letter and is followed by a sequence of letters, numbers or underline. `.label`, `.variable`, `.array`, `.structure`, `.pointer`, `.float`, `.function.`, `local`, and `.extern` directives create identifiers. Identifiers are referenced by load, store, branch, and `mva` instructions.


## Chasm Numbers

Chasm has decimal, hexadecimal, and floating point numbers. Decimal and hexadecimal numbers can be on a line or part of an instruction. Floating point numbers can only be on a line.



* Decimal digits are `0 1 2 3 4 5 6 7 8 9`
* Hexadecimal digits are decimal digits plus `a b c d e f`
* Decimal Number: A decimal number begins with a decimal digit, `#`, `-`, or `#-`, and is followed by a sequence of decimal digits. You create negative decimal numbers using the prefixes `-` and `#-`.
* Hexadecimal Number: A hexadecimal number begin with `0x` or `#0x` and is followed by a sequence of hexadecimal digits. You cannot use the `-` to negative hexadecimal numbers. Of course, you can create negative numbers such as `-1` as `0xffffffff`.
* Floating Point Number: The parts of a floating point number from left to right are the optional minus sign, followed by the whole number part, followed by the decimal point, followed by the fractional part, followed by the exponent part. All digits in a floating point number are decimal digits. A sample floating point number with all parts is `-54.96E-2`, which is equivalent to `-.5496`. Floating point numbers must include a decimal point. Floating point numbers typically have both a whole number part and a fractional part, but you can omit either the whole number part or the fractional part. Floating point numbers may begin with an optional minus sign. The exponent part begins with E, followed by an optional minus sign, followed by a number.


## Chasm Separators

Chasm separators appear on lines and primarily separate components of Chasm instructions. You naturally use separators when creating Charm assembly code. Chasm separators are mostly a chasm assembler item, but they are listed here for completeness.



* Whitespace - spaces, tabs, and line feeds
* `,`
* `[`
* `]`
* `!`
* `//`


## Creating Chasm Source Code

Figure ISA-14 shows sample chasm source code. The left side of Figure 1 is free formatted, source code without any consistent style. The right side is the same code with better style. By convention, place source code in a file with a `.s` extension.



* By convention, `chasm` programming is done using lowercase. 
    * You write `add r0,r1,r2` and not `ADD R0,R1,R2`.
    * You can use uppercase, but `chasm` converts uppercase to lowercase, except for characters that are part of comments and strings.
* You may use whitespace (spaces and tabs) to format your code. Spaces are preferred because tabs vary among editors. I always use spaces.
* You create a text file with a sequence of lines as described in the section **Chasm Lines**.
* `chasm` processes one input file (`file.s`), along with any associated include files, and generates the “binary” equivalent of the assembly code in the output file (`file.o`). I place “binary” in quotes because the file is a text file with a sequence of hexadecimal numbers along with other information. The `file.o` may be loaded in `chemu`. By convention the input file has a `.s` extension. `chasm` appends `.o` to the base name of the input file. The base name is the name in front of the `.s` extension. Error messages are directed to `stderr`, which by default is connected to the terminal. Error messages point to the offending line, but at this time error messages are not descriptive.
    * `$ chasm code.s # generates the "binary" file code.o`
    * `% chasm code.s`

        ```
        +++ Error +++ Line number: 5
        ldr r3 , a


        .data 0x100					.data 0x100
        .label vara					.label vara
        10						 10
        .label varb					.label varb
        29						 29
        .text						.text
        ldr r2, vara					 ldr r2, vara
        ldr r3, varb					 ldr r3, vara
         cmp r2   ,   r3				 cmp r2, r3
        beq label2					 beq label2
        .label label1				.label label1
             mov r1  , #1				 mov r1, #1
        bal end					 bal end
        .label label2				.label label2
        mov    r1 , #2				 mov r1, #2
        	.label end				.label end
            str r1, vara				 str r1, vara
        ```



#### Figure ISA-14. Sample `chasm` Code

