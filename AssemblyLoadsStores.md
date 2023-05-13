# Loads and Stores - moving data between CPU and Memory

## Load/Store, Assignment, Arithmetic, Charm, and RISC

Assignment statements are fundamental to programming. The basic format of an assignment statement is C is `&lt;variable>` `=` `&lt;expression>;` An assignment statement has a left and right side. The right side uses the values of constants and variables. The left side uses the address of a variable - this means the result of the expression is placed into the address of the variable. Suppose the integer variables `x` and `y` are located at addresses `0x100` and `0x104`. Also suppose the variable `y` contains the value `10`. Now consider the following simple assignment statement.

```
x = y;
```

The value of the right side expression is `10,` and the address of the left side variable is `0x100`. From an assembly programming perspective, we have to move the contents of memory locations `0x104`, `0x105`, `0x106`, and `0x107` to memory locations `0x100`, `0x101`, `0x102`, and `0x103`. Charm is a reduced instruction set (RISC) ISA so it does not have an instruction that moves the contents of one memory location to another. For example, Charm does not have an instruction to move the variable `y` into `x`. Complex instruction set (CISC) ISA’s have such instructions. Instead, Charm requires you to use a load instruction to load the contents of y into a register followed by a store instruction to store the value of y (now in a register) into the memory location of x. The following demonstrates this concept.

```
ldr r0, y  // put the value of y into r0
str r0, x  // put the contents of r0 into x
```

Often the right side expression of an assignment statement has various arithmetic operations. Consider the following assignment statement.

```
x = y + z * 2;
```

Charm requires you to put the variables into registers in order to perform arithmetic operations. The following demonstrates Charm assembly for the previous assignment statement.

```
ldr r0, z       // put the value of z into r0
mul r0, r0, 2   // r0 gets r0 * 2, which is z * 2
ldr r1, y       // put the value of y into r1
add r0, r0, r1  // r0 get r0 + r1, which is y + z * 2
str r0, x       // store the contents of r0 into x
```

## Load and Store Address Modes

Load instructions move data from memory into registers and store instructions move the contest of registers to memory. The simplest load and store instructions contain a 20-bit address in the instruction. The following demonstrates this concept.

```
.data 0x100
.label x
0  // x is at address 0x100
.label y
10 // y is at address 0x104
.code 0x200
// assembly code for x = y
ldr r2, y  // hex value of inst: 0x10200104 - address underlined
str r2, x  // hex value of inst: 0x30200100 - address underlined
```

This style of load/store is perfect for learning how to write assembly code; however, a 20-bit address is limited as it can only address 1 megabyte of memory. Of course, in our learning we never write programs larger than 1 megabyte. A more useful style is to place an address in a register, use that register as a base address, and access variables using an offset from the base register. Suppose we place the address `0x100` into register 13. We can access the previous variables `x` and `y` as follows.

```
ldr r2, [r13, 0] // r13 + 0 is address 0x100, which is x
str r2, [r13, 4] // r13 + 4 is address 0x104, which is y
```

## Charm Load versus Move

The Charm instructions `ldr` and `mov` place values into registers. The key difference can be understood by comparing their fetch-decode-execute cycles. The `ldr` instruction requires two trips to memory (one for fetch and one for execute), whereas the `mov` instruction requires one trip to memory (one for fetch and zero for execute). The following describes the fetch-decode-execute cycle for `ldr r3, 100` (hex value: `0x10300100`) and  \
`mov r3, 100` (hex value: `0x80300100`)

```
ldr r3, 100					mov r3, 100
```

**Fetch**: place `0x10300100` into instr reg		**Fetch**: place `0x80300100` into instr reg

**Decode**: Determine <code>0x<strong><span style="text-decoration:underline;">10</span></strong>300100</code> is <code>ldr</code>		<strong>Decode</strong>: Determine <code>0x<strong><span style="text-decoration:underline;">80</span></strong>300100</code> is <code>mov</code>

**Decode**: Determine <code>0x10<strong><span style="text-decoration:underline;">3</span></strong>00100</code> is <code>r3</code>		<strong>Decode</strong>: Determine <code>0x80<strong><span style="text-decoration:underline;">3</span></strong>00100</code> is <code>r3</code>

**Decode**: Determine <code>0x103<strong><span style="text-decoration:underline;">00100</span></strong></code> is <code>addr</code>		<strong>Decode</strong>: Determine <code>0x803<strong><span style="text-decoration:underline;">00100</span></strong></code> is <code>imm</code>

**Execute**: Fetch contents from memory addr	**Execute**: Place `0x00100` into `r3`

	    `0x00100` and place into `r3`

## File asmlab1ldrstr.s

The file `asmlab1ldrstr.s` contains a collection of load and store instructions. The instructions contain several assignment statements and use various addressing formats. Assemble and run `asmlab1ldrstr.s`. When doing this, take your time, study the code, single step through the code using Chemu, observe the registers/memory memory changing as you step through the code, observe the different ways to access memory. Then re-run the code. This time set a breakpoint and use the run command (or step with a number like 100) to hit the breakpoint. The breakpoint command accepts an address or a symbol as its argument. Use both in your experimentation. You must edit the code to place `.label` directives and use the identifier on the label as your breakpoint. I have included a `.label` with the symbol `bp1` that you can use.

## Modify asmlab1ldrstr.s

You must make two modifications to the file `asmlab1ldrstr.s`.

1. Add labels that you used for practicing breakpoints.
2. Add a variable that is your name and add two assignment statements that assign the number 100 to your name variable. One uses the label of your name and the other uses a base register.

### Branch to Self

Notice the last assembly statement in `asmlab1ldrstr.s`. This is a branch to self, and it looks like the following.

```
.label end
bal end             // branch to self
```

When Chemu is executing multiple instructions (via a `s` `100` command or a `run` command) Chemu stops executing the program and returns when it encounters a branch to self instruction.

### Cool Hex Numbers

Notice that some of the hex numbers assigned to variables can be read like phrases. For example, the hex number `0xfeedabee` can be read as “feed a bee.” When debugging low-level programming, these easy to recognize hex numbers can be handy. When working in Pittsfield, MA in the early 1990’s, Mark Dostie (a friend of mine) was the first of us to use the hex number `0xfeedabee`.

## File asmlab1arithmetic.s

Create a file `asmlab1arithmetic.s` that uses the Charm arithmetic instructions. Satisfy the following C code in your `asmlab1arithmetic.s`.

```
int a = 4, b = 5, c = 0;
float f = .5;
void function() {
   c = a + b; // c is 9
   c = c - a; // c is 5
   a = a * a; // a is 16
   b = a / 5; // b is 3
   a = a - 1; // a is 15
   a = a - ((c - b) - 2); // a is 15
   b = 0x12 & a; // b is 2
   c = a | b; // c is 0xf
   b = 10;
/* The next statement is rather tricky.

```

1. `How do you assign .5 to f?`
2. `How do you convert the integer b (has 10) to a float? */`

```
   f = f * b; // f is 1.0
```

`}` 

The previous code has a couple of questions to ponder. Chasm allows you to enter .5 as a number on a line. Suppose, chasm did not have a way to enter floating point numbers like .5. If you could only enter integers as decimal and hex numbers, you would have to figure out the hex number corresponding to .5. Recall that Charm uses IEEE 754 32-bit floating point numbers. IEEE 754 floating point numbers have the following format.

[[images/IEEE754.jpg|IEEE 754 Floating Point Format]]

IEEE 754 floating point numbers have an exponent that is biased and the mantissa has a hidden bit. This means a mantissa with all 0’s is the number 1. To make the 1 the number .5, you must create an exponent that is -1 because 2<sup>-1</sup> is .5. Notice that The IEEE 754 32-bit floating point has an 8-bit exponent. This means that `0b01111111` is 2<sup>0</sup>. Thus, `0b01111110` is 2<sup>-1</sup>. We want the sign bit to be 0. Putting this all together, we get the hex number `0x3f000000` to be .5.

The program `asmlab1arithmetic.c` has been provided to help you answer the floating point questions.
