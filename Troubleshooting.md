# Known errors

1. [Compile time errors](#compile_time_errors)
2. [Run time errors](#run_time_errors)

## Compile time errors

## Run time errors

**Illegal instruction (core dump)** - The seqan library sometimes optimizes compiled code. It can happen that a binary compiled on one machine (with a certain CPU instruction set) does not run on other machines (with CPUs other than the one used for compiling). This is especially problematic when e.g. *popins2 assemble* is used on a cluster environment to parallel the execution on several samples. Solution: make sure to compile popins2 on a machine with a CPU instruction set that can be executed by all other machines. This is typically your oldest machine/CPU.
