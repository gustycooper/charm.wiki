# Charm Operating Systems

Charm has two operating systems - `os.s` and `chaos.s`. Matt Ngyen and I worked on `chaos.s` together. Matt worked on `chaos.s` as an independent study. Calling `os.s` an operating system is a stretch. `os.s` provides several services such as `printf`, `scanf`, `malloc`, and `free`, but `os.s` does not manage processes. Using `os.s` is rather easy. `chaos.s` is an operating system that manages processes. Using `chaos.s` requires thought.

The current version of Chemu has 64K (64*1024) bytes of memory. The 64K bytes of memory have addresses `0x0000` to `0xffff`. 64K bytes of memory seems tiny considering that most laptops today have at least 8 gigabytes; however, for the purposes of learning an ISA, assembly programming, and how an OS works, it is best to keep concepts small.
