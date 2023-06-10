## os.s

os.s is a simple OS that provides several simple services described below. 

### os.s Memory Map

Chemu has 64K bytes of memory with addresses `0x0000` to `0xffff`. When running `os.s`, the memory is allocated as follows.

* **User** programs and processes are located between `0x0000` to `0x7fff`.	
* **chaos.s** is located between `0x8000` to `0xffff`.
* **User** programs and data are located beginning at address `0x0000` and grow toward high memory addresses. When programming, the user divides low memory into `.data` and `.text` segments. For example, our early programs place static data at `0x100` and code at `0x200`. The ISA project places functions are addresses `0x300`, `0x400`, and so on. chibicc generates code with static data at `0x100` and code at `0x700`.
* **Stack **is located at `0x5000` and grows toward low memory addresses. Both user mode and kernel mode use the same stack.
* `0x5010` to `0x5fff` - Reserved for heap memory, when `malloc` and `free` are implemented in os.s.
* **os.s** is loaded beginning at address `0x6000` and grows toward high memory.
* **Interrupt Vector Table **is located at address `0xfff0` - For os.s, the interrupt vector table contains one address (`0x6000`), which is the address of the OS and the instruction located at 0x6000 is executed when a user program executes a `ker` instruction.

### os.s Moving from User Mode to Kernel Mode and Back

When you load a program in Chemu without options or with `-o` option, Chemu begins in user mode, with the `U` bit set. The `ker` instruction is used to transition from user mode to kernel mode. When performing the `ker` instruction, Chemu clears the `U` bit in the status register, generates a user-to-kernel mode interrupt, which is handled by the interrupt vector table to enter the base address of the OS. The simple OS (`os.s`) transitions back to user mode using the `srg` instruction to set the `U` bit in the status register. See Section [Charm ISA Interrupt Structure](https://docs.google.com/document/d/1RYHlu1Fy64wk8iqkgELu5TBn2xRYEMwipzTIz0R2Gp0/edit#heading=h.tcqo68n5v0nl) for how `chaos.s` processes interrupts.

### Calling os.s Services

os.s services are performed in kernel mode. User programs must execute a `ker` instruction to transition from use mode to kernel mode in order to “call” a `os.s` service. After `os.s` has performed its service, `os.s` returns to user mode and the calling function. At this time `os.s` provides `printf` and `scanf` services. The format string must be <= 80 characters. The implementation of `scanf` is still in beta - it has not been robustly tested. There are two ways to access os.s services. 

1. Issue a `ker` instruction with the proper value and register contents.
2. Call the functions, `printf` and `scanf` with the program register contents.

#### os.s Services via ker Instructions

* `ker 0x10` - The `ker` `0x10` instruction calls `scanf`. The `ker` instruction places `0x10` in `r0` and transitions to kernel mode at the OS start address. Prior to issuing a `ker` `0x10` instruction, you must place values in registers `r1`, `r2`, and `r3`. `r1` has an address of a format string, which has a maximum of two `%` formats characters. `r2` has the value paired with the first `%` and `r3` has the value paired with the second `%`. Since this is a call to `scanf`, `r2` and `r3` must contain addresses of where to place the scanned input. The supported format characters are two `%d.`
* `ker 0x11` - The `ker` `0x11` instruction calls `printf`. The `ker` instruction places `0x11` in `r0` and transitions to kernel mode at the OS start address. Prior to issuing a `ker` `0x11` instruction, you must place values in registers `r1`, `r2`, and `r3`. `r1` has an address of a format string, which has a maximum of two `%` format characters. `r2` has the value paired with the first `%` and `r3` has the value paired with the second `%`. Since this is a call to `printf`, `r2` and `r3` must contain values to be printed. The supported format characters are `%d`, `%f`, and `%s`. You have the following combinations of % characters.
    * One `%d` or two `%d`
    * One `%s` or two `%s`
    * One `%f`
    * One `%d` and one `%s`

The following code sample shows using the `ker` instruction to call `printf`.

```
    .data 0x100
    .label s0
    .string //Test Print
    .label s1
    .string //Test Print %d
    .label s2
    .string //Test Print %d and %d
    .text 0x200
    .label os_test_start
    mva r1, s0   // addr of format string in r1
    ker 0x11     // printf("Test Print");
    mva r1, s1   // addr of format string in r1
    mov r2, 10   // value for %d
    ker 0x11     // printf("Test Print %d", 10);
    mva r1, s2   // addr of format string in r1
    mov r2, 10   // value for 1st %d
    mov r3, 0x55 // value for 2nd %d
    ker 0x11     // printf("Test Print %d and %d", 10, 0x55);
    mov r0, 0xfeedabee
    .label end
    bal end
```

#### os.s Services via Calls to printf and scanf

`os.s` has code corresponding to the functions `printf` and `scanf` located at addresses `0x7000` and `0x7050`. User code can call these functions by (1) properly defining the labels `printf` and `scanf` and (2) properly placing values in the registers, and (3) issuing a `blr` instruction to `printf` and `scanf`. The `os.s` code for `printf` is located at `0x7000`, and the `os.s` code for `scanf` is located at `0x7050`. The `os.s` code for `printf` and `scanf` executes in user mode so you simply issue a `blr` `0x7000` to call `printf` and a `blr` `0x7050` to call `scanf`. Prior to calling, you must put the address of the format string in `r0` and the parameters correspond to the `%` format characters in `r1` and `r2` (if there are two `%` format characters).The `os.s` code for `printf` and `scanf` moves the parameters to the kernel mode required registers, and issues the `ker` instruction. The following demonstrates how to call `printf` from a user mode function. Notice the two statements `.text` `0x7000` followed by .`label` `printf`.  These two statements associate the identifier `printf` with the address `0x7000`. This allows the `blr` `printf` to be recognized as `blr` `0x7000`.

```
// Define stack start address
.stack 0x5000
// Define address of printf
.text 0x7000
.label printf
// Define start of static data
.data 0x100
.label a
55
.label fmt
.string //Value of a: %d
// Define start of code
.text 0x700
.label main
mva r0, fmt  // r0 - has address of format string - "Value of a: %d"
ldr r1, a    // r1 - has variable a - to be printed
blr printf   // call function printf located at address 0x7000
.label end
bal end
```
