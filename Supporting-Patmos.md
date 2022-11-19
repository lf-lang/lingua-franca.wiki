Patmos is a RISC processor designed for real-time systems. Similar to FlexPRET it is written in Chisel.
Porting the LF to support Patmos is a work-in-progress.

```patmos-clang``` is the LLVM-based C compiler for Patmos. Currently, the compiler is working on Linux only, the Mac port is broken. For Mac users this involves a dual step to compile LF programs.

 1. use ```lfc``` to generate the C code. Include the target in the LF application:

```
target C {
  threading: false,
  platform: "Patmos",
  build: "echo run make"
}
```
 2. Compile the C code for Patmos with ```make -f patmos.mk```

 3. Execute the compiled program in one of the three platforms
   1. Use the Patmos instruction set simulator: ```pasim a.out```
   2. Use the hardware-based emulator: ```patemu a.out```
   3. Execute the program on an FPGA with following steps: