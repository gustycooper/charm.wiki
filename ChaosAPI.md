## chaos.s API

`chaos.s` defines a user programming API in the `chaos_api.h` file. If you `#include chaos_api.h`, you can call the functions using a ble instruction, passing the C API parameters in the appropriate registers. The API consists of the following functions.

* printf - prints two arguments to the terminal. The parameters to printf are a format string, which may contain two % format strings.
* scanf - scands two arguments from the terminal. The parameters to scanf are a format string, which may contain two % format strings.
* yield - The current process is moved from running to runnable.
* strcpy - copies the source string to the destination.
* sleep - the calling process is moved from running to sleeping, and it is sleeping on a channel (which is an integer).
* wake - this wakes all sleeping processes that are sleeping on a channel.
* fork - creates an exact copy of the calling process. Currently, fork has a bug because it does not make a copy of the calling proc’s stack.
* execv - at this time exec loads a .o file into memory.
* malloc - allocate memory on the heap.
* free - return memory to the heap.

### chaos.s umalloc.s

`chaos.s` implements `malloc` and `free` in the file `umalloc.s`. When `chaos.s` bootstraps it reads the file `umalloc.o` into memory. If the file `umalloc.o` is not in the current working directory, `chaos.s` continues without `umalloc.o`.  Heap memory begins at address `0x7000`, and it consists of 512 blocks, each of which is 8 bytes. These blocks are the sizeof a umalloc's Header. The umalloc’s code begins at address 0xb000. This `umalloc` is an implementation of the Kernighan and Ritchie’s C book’s `malloc` and `free`. There is a bug in their implementation. If the last free block malloced is equal to the size of the last block, the algorithm leaves the last free block as free. 

A future version of `chaos.s` will incorporate `umalloc.s` into its code such that it does not have to be dynamically loaded.
