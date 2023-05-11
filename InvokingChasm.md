## Invoking Chasm

NAME 

`chasm` -- Charm assembler

SYNOPSIS

```
chasm code.s
```

DESCRIPTION

`chasm` processes one input file (`code.s`) with Charm assembly code, generates a Charm “binary” file to `code.o`, and error messages to standard error.

OPTIONS

* ` -l file : generate a listing in file` - A listing file shows the input file along with the addresses in memory where the code is when loaded into `chemu`. You can use a listing file to more easily follow along with your code during the testing phase.
* ` -y : turn off symbols in the output file` - By default, `chasm` generates symbols in the “binary” file, which are available for use with `chemu` command. For example, if the input file has `.label` `func`, then when running the program in `chemu`, you can enter `>` `b` `func` to set a breakpoint on the function. Turning off symbols in the output file is useful for creating an operating system, where the user’s are not interested in the OS symbols.
* ` -v : turn on verbose more` - The verbose flag is primarily used when debugging `chasm`. Various extra information is contained in the output, which shows more detail than just the resulting “binary” file. I use the verbose output to debug chasm when adding new capabilities or fixing errors in existing capabilities.

SAMPLE INVOCATIONS

* Invoke chasm and create the “binary” `file.s`.

```
 	% chasm file.s
```

* Invoke chasm and create a listing file.

```
 	% chasm -l listfile.txt file.s
```

* Invoke chasm and turnoff symbols in the “binary” file output.
```
 	% chams -y file.s
```
