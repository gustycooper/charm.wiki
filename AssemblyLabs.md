# Lab - ISA First Program

For this lab, you use chasm and chemu to run two assembly programs. One of the programs is the file `asmlab1ldrstr.s`, which you modify as described previously. The second program is `asmlab1arithmetic.s` (described previously), which you must create.

Both of these programs can be found on [Assembly Loads and Stores](../wiki/AssemblyLoadsStores).

## Lab Submission

Submit the files `asmlab1ldrstr.s` and `asmlab1arithmetic.s`.

# Lab - ISA If Statements

For this lab, you use chasm and chemu to run one C program and two assembly programs. The C program and one of the assembly programs are provided. You create the second assembly program. All of the programs and figures discussed in this lab can be found on [Assembly If Statements](../wiki/AssemblyIfs).

1. Use `asm` and `emu` to assemble and run the C code in Figure ISA-16 and the assembly code in Figure ISA-17. You must add a `main` function to Figure ISA-16 to get the C code (`figisa16.c`) to run. As you run the Figure ISA-17 code, be sure to watch the registers and memory change. Verify the code works as it is supposed to. If you do not do this, you will not develop knowledge and skills needed for our ISA project and our test.
2. Change the values of the variables `a` and `b` to be 100 and 101, and rerun the C code and the assembly code.
3. Write assembly code in the file `myifelse.s` for the following C code. Recall the short circuit evaluation of Boolean expressions. When computing the expression `(a &lt; b || c &lt; b)` from left to right, you do not have to compare `c` to `b` if `a` is less than `b`. Use this short circuit knowledge in your assembly code.

    ```
    int a = 100;
    int b = 25;
    int c = 10;
    if (a < b || c < b) {
       a = a | 0xf;
       b = c;
    } else {
       b = b & 3;
       a = c;
    }
    int d = a + b + c;

    ```

## Lab Submission

Submit the files `figisa16.c` (that you create) and  `myifelse.s`.

# Lab - ISA Loops

For this lab, you use chasm and chemu to run one C program and three assembly programs. The three assembly programs are provided. All of the programs and figures discussed in this lab can be found on [Assembly Loop Statements](../wiki/AssemblyLoops).

1. Create a C program, `my_three_loops.c` that demonstrates the three sample loops in the previous three sections.
2. Use `chasm` and `chemu` to assemble and run the three sample assembly code loops in Figures ISA-18, ISA-19, and ISA-20.
    1. For the sum of 1 to n program in Figure ISA-18, change the value of bounds to be a larger number. Realize the Figure ISA-18 has two versions of the summation - one uses addresses in the load and store instructions and the other uses base registers. The base register version assigns a value to `bounds`. You must change this assignment.  \
 \
The formula for computing the sum of 1 to n is (n * (n+1))/ 2. Add assembly code that implements this formula. Add another final answer variable (`finalanswer3`) to capture this expression. All three final answer variables should equal the same value.
    2. For the GCD while loop, change the values of `a` and `b` to be  (1) 13 and 31 and (2) 12 and 60. Rerun the assembly code with these changed values. What is the expected GCD for each of these cases?
    3. For the Sum of integer array loop, change the array `ia` such that it has 15 values in it, place different values in array `ia`, and run the program with your changes. Be sure to include some negative numbers. Also include the number `0xffffffff` in the array `ia`.

## Lab Submission

Submit your `my_three_loops.c` and your updated versions of the assembly programs in Figures ISA-18, ISA-19, and ISA-20.

# Lab - ISA Functions

For this lab, you use Chasm and Chemu to assemble and run Charm assembly programs. All of the programs and figures discussed in this lab can be found on [Assembly Leaf Functions](../wiki/AssemblyLeafFunctions).

1. Use `chasm` and `chemu` to assemble and run the assembly code as shown in Figure ISA-23. 
2. Update the function `add3` in Figure ISA-23 to be `add4` so that it has four parameters and returns the sum of all four parameters. Name your updated file `figisa23_b.s`. You will have to add a static variable `d` to your new program.
3. Run your `add4` with at least 3 different combinations of input values to demonstrate that it is correct. You can do this by changing the variables `a`, `b`, `c`, and `d`, re-running Chasm, and rerunning Chemu; or you can modify the variables in memory using the Chemu `m` command.
4. Use `chasm` and `chemu` to assemble and run the assembly code as shown in Figure ISA-24.
5. Update the function `largest` in Figure ISA-24 to be `smargest` so that it finds both the largest and smallest values in the array. Return the smallest value in `r1` and the largest in `r0`. Name your updated file `figisa24_b.s`.
6. Run your `smargest` with at least 3 different combinations values in the array `ia` to demonstrate that it is correct. You can do this by changing the values in `ia`, re-running Chasm, and rerunning Chemu; or you can modify the variables in memory using the Chemu `m` command.

## Lab Submission

Submit your `figisa23_b.s`, `figisa24_b.s`, and screenshots demonstrating you running the 3 combinations for each.

# Lab - ISA Functions and Stack

All of the programs and figures discussed in this lab can be found on [Assembly Function with Stacks](../wiki/AssemblyFunctions).

1. Use C to compile and run the C code in ISA-28. Modify the C code as needed to get it to compile and run.
2. Use `chasm` and `chemu` to assemble and run the Charm assembly code in ISA-30. Be sure you understand the Charm assembly code in ISA-30.
3. Use C to compile and run the C code in ISA-31. Modify the C code as needed to get it to compile and run.
4. Use `chasm` and `chemu` to assemble and run the Charm assembly code in ISA-32. Be sure you understand the Charm assembly code in ISA-32.
5. Create a version of the code in ISA-32 that has a function `smalllargeavg` that finds the smallest and the largest elements in the array and returns the average of the two. Place your code in a file `smalllargeavg.s`.
6. What is an activation record?
7. What is a stack frame?
8. Why does largest/smallest save registers r4 and r5 on the stack?
9. What is the size of the stack created by largest/smallest?
10. Why does largest/smallest require the size of stack that it allocates? 
11. What are the services provided by ChOS?
12. In what mode are the ChOS services executed?
13. What are two ways to access a ChOS service?
14. In which direction does a Charm stack grow?
15. Suppose the value of r13 is `0x4ff8`, and you call a function, `my_func`, that must allocate a stack that is 16 bytes. What is the value of r13 during the execution of the body of `my_func`?
16. After completing this section of our document, what three sections of a program have we implemented in our Charm assembly programming? What sections have not been implemented?

## Lab Submission

Submit the following.

1. `smalllargestavg.s`, your modified version of the assembly code for Figure ISA-32.
2. Your answers to questions 6 through 16 from above.
