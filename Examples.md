# Adding a Custom Shared Function Unit (SFU) to TRaX Thread Multiprocessors

This example shows how to design a toy Shared Function Unit (SFU) and add it to TRaX Thread Multiprocessors for accelerating ray-sphere intersections.

Here is a stepwise breakdown of the workflow we will be using:
   1. [Creating a functionally accurate implementation of our unit that we will use as our reference.](https://github.com/KaivalyaD/arches/wiki/Examples#step-1-software-functionally-correct-implementation)
   2. [Designing and implementing a custom RISC-V assembly instruction.](https://github.com/KaivalyaD/arches/wiki/Examples#part-2-designing-the-instruction)
   3. [Creating an Arches Module modeling our cycle-accurate SFU and setting it up to execute the above instruction.](https://github.com/KaivalyaD/arches/wiki/Examples#step-3-hardware-cycle-level-implementation)

## Step 1: Software (Functionally Correct) Implementation

In this step, we will implement a functionally correct sphere intersection algorithm. The hardware implementation, as we shall see in Step 3, will use the work done in this step.

In general, whenever adding new Arches Modules, it is highly recommended to build a known functionally correct implementation of your hardware unit before starting work on the module itself. Doing this step first should save at least a few hours of debugging time.

1. Create a new file `include/rtm/sphere.hpp` and add to it a `struct Sphere`.
    ```cpp
    namespace rtm
    {

    struct Sphere 
    {
        vec3 center;
        float radius;
    };
    
    }
    ```

2. Define an `intersect()` function for spheres in file `include/rtm/intersect.hpp`. This function must describe the behavior of your sphere intersection unit.
    ```cpp
    inline bool intersect(const rtm::Sphere& sphere, const rtm::Ray &ray, rtm::Hit& hit)
    {
        /* ... */
    }
    ```
  
3. Define a function `sphisect()` in file `src/trax-kernel/custom-instr.hpp`. Currently, this is just a stub. We will modify it in Step 3 to issue a custom instruction using inline assembly that will be executed on our sphere intersection unit.
    ```cpp
    #include "stdafx.hpp"
    
    /* ... */
    
    inline bool sphisect(const rtm::Sphere& sphere, const rtm::Ray &ray, rtm::Hit &hit)
    {
        return rtm::intersect(sphere, ray, hit);
    }
    ```
  
4. Instantiate one (or more) spheres inside `TRaXKernelArgs` in file `src/trax-kernel/include.hpp`.
    ```cpp
    struct TRaXKernelArgs
    {
        /* ... */

        Sphere sphere;
    }
    ```

5. In the `main()` function in file `src/trax-kernel/trax-kernel.cpp`, initialize the spheres:
    ```cpp
     /* ... */
     
     args.sphere.radius = 1.0f;
     args.sphere.center = rtm::vec3(0.0f, 0.0f, 0.0f);
     
     /* ... */
    ```

6. In the `kernel()` function in file `src/trax-kernel/trax-kernel.cpp`, use the `sphisect()` function to detect a hit and shade with a color of your choice.
   ```cpp
   if( sphisect(args.sphere, ray, hit) )
   {
       args.framebuffer[fb_index] = encode_pixel( rtm::vec3(1.0f, 0.0f, 0.0f) );
   }
   else
   {
       args.framebuffer[fb_index] = encode_pixel( rtm::vec3(0.0f, 0.0f, 0.0f) );
   }
   ```
   
7. Build the TRaX Kernel using `make` and run the `kernel` binary. If the `out.png` image was generated and has a red sphere at the center, things are working as intended! It is recommended to add more spheres to `TRaXKernelArgs` and make sure that you are getting correct occlusions due to depth before moving ahead.

Congratulations if you have this working! Your gold implementation is ready to be used as a reference for your hardware unit.

## Part 2: Designing the Instruction

In this step, we will design a new RISC-V custom instruction for TRaX ISA which will invoke our ray-sphere intersection module.

To design an instruction means deciding the following information:
  * the number of operands;
  * the data type of operands;
  * the hardware registers the operands will use; and
  * the instruction's `opcode`.

As you might guess, this process is not arbitrary. We must follow the RISC-V ISA specification to structure this information into a bitwise layout. We will be using the 32-bit RISC-V Base Integer ISA (`RV32I`). It is recommended that you read [RISC-V ISA Overview](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#_risc_v_isa_overview) and [RV32I Base Integer Instruction Set](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#rv32) before moving ahead.

1. Let us first give our new instruction a mnemonic: `sphisect`. Feel free to pronounce it however you like, or even to change it!

2. Each bit position of a RISC-V instruction derives its meaning from an Instruction Format (or Encoding). The `RV32I` ISA has 4 instruction encodings: `R`, `I`, `S`, and `U`. All of these have a fixed length of 32 bits. For simplicity, we will choose the `U`-encoding.

   The bitwise layout of a `U`-encoded RISC-V instruction is:
   ```
    +--------------------+------------------+---------------------+
    | ... imm[31:12] ... | ... rd[11:7] ... | ... opcode[6:0] ... |
    +--------------------+------------------+---------------------+
   ```

3. The least significant 7 bits of all `32/64-bit RISC-V General ISA` (`RV32/64G`) instructions are reserved for an `opcode`. Each opcode has a unique bit-pattern which a thread processor's decoder uses to decode the instruction. For readability, the RISC-V specification has assigned a name to every opcode.

    Of all the RISC-V opcodes, 4 are recommended for extending the standard ISA. The RISC-V specification calls them `custom-0`, `custom-1`, `custom-2` and `custom-3`. You can read more about RISC-V opcodes here: [Appendix A: RV32/64G Instruction Set Listings](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#rv32-64g).

    Currently in the TRaX ISA, the number of implemented custom `U`-encoded instructions is yet to exceed the maximum number of `U`-encoded instructions possible under the `custom-0` opcode (more on this later). Moreover, all the plumbing required to support this opcode in Arches has already been done. Hence, it makes most sense to use the `custom-0` opcode for our new instruction. `custom-0`'s bit-pattern is `0001011` or `0x0b` in hexadecimal.
   
    Thus, our instruction after this step looks like:
    ```
    +--------------------+------------------+---------------+
    | ... imm[31:12] ... | ... rd[11:7] ... | 0 0 0 1 0 1 1 |
    +--------------------+------------------+---------------+
   ```
   
4. Next, the most significant 20 bits of a `U`-encoded instruction hold what's called an "immediate" value. The word "immediate" is used in the sense that this value becomes available to a thread processor "immediately" after the instruction is decoded. If our opcode was **_not_** a custom opcode, the meaning of content in `imm` would have been strictly regulated by the RISC-V standard. For example, the `lui` instruction is a standard RV32I instruction, is a `U`-encoded instruction, and is designed to copy the content of `imm` to a very specific region of the destination register (`rd`).

    However, since we are using a custom opcode, we are free to define our own meaning for the `imm` bits. Since we would like to have more than just one instruction per custom opcode, we might want to use the `imm` bits to distinguish our custom instructions, just like how the RISC-V specification uses the `opcode` bits to distinguish its standard instructions. That is exactly what TRaX does.
    
    The TRaX ISA further splits `imm` into 2 fields. The first field is 3 bits wide and is called `funct3 = imm[14:12]`. The second field is the remaining 17 bits of `imm` and is called `func_code = imm[31:15]`. When `funct3 = 0x0`, TRaX interprets the instruction as a `U`-encoded instruction. It must be noted that since we are inventing a custom instruction, we are free to limit the number of `func_code` bits. Currently, there just isn't any need to split `imm` further.
    
    That gives us a layout for any `U`-encoded custom instruction in the TRaX ISA:
    ```
    +--------------------------+-------+------------------+---------------+
    | ... func_code[31:15] ... | 0 0 0 | ... rd[11:7] ... | 0 0 0 1 0 1 1 |
    +--------------------------+-------+------------------+---------------+
                                _funct3_                                    = TRaX `U`-encoded instruction
     ____________imm[31:12]_____________                   ___opcode[6:0]__ = RISC-V `U`-encoded instruction
    ```
    
    This layout also tells us how many `U`-encoded instructions can be implemented for TRaX. A quick calculation suggests that there are $2^{17}$ $=$ 131,072 unique `func_code`s. Since each `func_code` corresponds to a unique `U`-encoded instruction, we can implement 131,072 different `U`-encoded custom instructions for TRaX, provided that we don't reduce the number of `func_code` bits in the future!
    
5. During the Instruction Decode (`ID`) stage, if an instruction was found to have `opcode = custom-0`, then the decoder knows that the instruction is not a standard RISC-V instruction. In such situations, the decoder uses the `funct3` and `func_code` fields to decode the TRaX ISA instruction. The Execute (`EX`) stage directs such instructions' execution information to the hardware units that know how to execute these instructions, instead of passing it on to the ALU.
    
    Following is a complete list of the custom TRaX ISA instructions and the hardware units they target:

    |  Mnemonic  | `func_code` | `funct3` | TRaX ISA Encoding   | TRaX Hardware Unit        | State      |
    | :---:      | :---:       | :---:    | :---:               | :---:                     | :---:      |
    | `fchthrd`  | 0x00000     | 0x0      | `U`                 | Tile Scheduler Unit       | In Use     |
    | `boxisect` | 0x00001     | 0x0      | `U`                 | Box Intersection SFU      | Deprecated |
    | `triisect` | 0x00002     | 0x0      | `U`                 | Triangle Intersection SFU | Deprecated |
    | `traceray` | Not Defined | 0x5      | `I`                 | Ray Traversal Unit        | In Use     |
    | `sample2d` | Not Defined | 0x6      | `I`                 | Texture Processor Unit    | In Use     |
    
    When `funct3` $\neq$ `0x0`, the instruction is **_not_** `U`-encoded according to TRaX ISA. This is true, even if it was `U`-encoded according to the RISC-V ISA. This disparity arises from an implementation detail.
    
    The RISC-V ISA uses the `opcode` field to identify an instruction's encoding. Different encodings assign different meanings to the same bit positions in an instruction. `I`-encoded instructions treat `funct3` bits as an extension to `opcode`, while the `imm` field overlaps `funct3` in `U`-encoded instructions.

    In a RISC-V ISA _extension_ however, the standard decoder stage cannot distinguish instruction encodings with just the `opcode` anymore, as instructions encoded differently may have the same custom opcode, like `custom-0`.

    How does TRaX determine whether an instruction is `U`- or `I`-encoded then? TRaX ISA designers decided that the `funct3` field will be used to determine an instruction's encoding when `opcode` = `custom-0`. That is, `funct3` is to TRaX what `opcode` is to RISC-V. Furthermore, TRaX ISA also specifies that when `funct3 = 0x0`, the instruction is treated as a `U`-encoded instruction. As of now, no such rules exist for `I`-encoded instructions. While only `U`- and `I`-encoded instructions have been implemented for TRaX, there is nothing that stops one from using other RISC-V encodings like `R`, `B`, `S`, etc.
    
    Since we have decided that `sphisect` will be `U`-encoded, we must set `funct3 = 0x0` and choose a `func_code` from the set of available `func_code`s $=$ `[0x00003, 0x1ffff]`. Let's choose `func_code` = `0x00003`.
    
    Our instruction layout thus becomes:
    ```
    +-------------------+-------+------------------+---------------+
    | 0 0 0 ... 0 0 1 1 | 0 0 0 | ... rd[11:7] ... | 0 0 0 1 0 1 1 |
    +-------------------+-------+------------------+---------------+
     31                  14      11                  6           0
    ```
    
    We have completed designing a bitwise layout for our custom instruction!

    But what about the `rd` field? As we will see soon, the remaining 5 `rd` bits will be filled in by the assembler.
    
6. The last design step is to decide the operands for our instruction and the registers they will be using. We already know the arguments of our sphere intersection function: `rtm::Sphere` and `rtm::Ray`. That means we have 12 floating-point operands.

    TRaX thread processors support floating point arithmetic through the "F" Extension of the RV32I ISA (see ["F" Extension for Single-Precision Floating-Point](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#ext:f)). For us, that means each thread processor has a register file of 32 floating-point registers `f0-f31`. Let's allocate the following registers to our operands:
    ```
    f0  = Ray::o::x;
    f1  = Ray::o::y;
    f2  = Ray::o::z;
    f3  = Ray::t_min;
    f4  = Ray::d::x;
    f5  = Ray::d::y;
    f6  = Ray::d::z;
    f7  = Ray::t_max;
    f8  = Sphere::center.x;
    f9  = Sphere::center.y;
    f10 = Sphere::center.z;
    f11 = Sphere::radius;
    ```
   Let us design `sphisect` to return the distance of the hit position from the ray origin (`t`) if a hit was found, or `rtm::Ray::t_max` if no hit was found. Thus, the output of `sphisect` will be a single floating point value. We will let the assembler allocate a destination register (`rd`) for us.

7. Finally, let us expose our custom instruction as an API to the kernel! In the `sphisect()` function in file `/src/trax-kernel/custom-instr.hpp`, add a macro under which we can write code that is only visible to the RISC-V C++ compiler.
    ```cpp
    inline bool sphisect(const rtm::Sphere& sphere, const rtm::Ray &ray, rtm::Hit &hit)
    {
    #ifdef __riscv
        /* this part is only visible to the RISC-V compiler */
    #else
        return rtm::intersect(sphere, ray, hit);
    #endif
    }
    ```

    We will now be writing some inline assembly. As a disclaimer, it must be noted that this is **_not even remotely_** a guide that will help you write good inline assembly. There are loads of nuances everywhere at this level of system programming! If you are interested in knowing more about writing inline assembly, refer to [How to Use Inline Assembly Language in C Code](https://gcc.gnu.org/onlinedocs/gcc/Using-Assembly-Language-with-C.html).

    a. Let us first declare and initialize all our registers. We will use the `asm` keyword supported by GCC C/C++ compilers. `register` used to be a standard C++ _storage class_ that advised compilers to allocate a hardware register for the declared variable instead of a random virtual memory address. It was deprecated in C++17, under one exception: when used with `asm("x")`, the declared variable is guaranteed to be pinned to the hardware register `x`.

    :warning: Pinning a variable to a register does **_not_** mean that the value in the register will be untouched. It is critical to ensure that no further line of code overwrites `x` until it is no longer in use. Be aware that even if we don't overwrite `x` ourselves, but innocently call a function like `printf()` before using `x`, the compiler is free to use `x` as a scratchpad register while executing `printf()`, and odds are you will find yourself trying to debug a [Heisenbug](https://en.wikipedia.org/wiki/Heisenbug). It is therefore highly recommended to limit C++ code as far as possible in functions containing `asm` statements.

    The `float f0` part is the usual C++ syntax to declare an identifier for a floating-point variable.
    ```cpp
    #ifdef __riscv
        register float f0  asm("f0")  = ray.o.x;
        register float f1  asm("f1")  = ray.o.y;
        register float f2  asm("f2")  = ray.o.z;
        register float f3  asm("f3")  = ray.t_min;
        register float f4  asm("f4")  = ray.d.x;
        register float f5  asm("f5")  = ray.d.y;
        register float f6  asm("f6")  = ray.d.z;
        register float f7  asm("f7")  = ray.t_max;
        register float f8  asm("f8")  = sphere.center.x;
        register float f9  asm("f9")  = sphere.center.y;
        register float f10 asm("f10") = sphere.center.z;
        register float f11 asm("f11") = sphere.radius;

    #else
        /* ... */
    ```

    b. Now, let us embed our custom instruction using `asm volatile()`.

     `.insn` lets the assembler know that the upcoming instruction is not a standard instruction. `u` is the instruction's encoding. `0x0b` is the bit-pattern of the `custom-0` opcode. `%0` directs the compiler to choose any of the available floating point registers as a destination register (the `rd`). `0x00018` is the value stored in the 20 `imm` bits. In binary, `0x00018 = 0000 0000 0000 0001 1000`. It can be seen in this pattern that `funct3 = 0x0` and `func_code = 0x00003`.

     `: "=f"(t)` maps the variable `t` to the write-only (`=`) floating point (`f`) destination register (`rd`) chosen by the compiler. This may be thought of as having the same effect as:
      ```c++
      float t = rd;  // where rd is one of f0-f31 chosen by the compiler
      ```
     
     `: "f"(f0), ..., "f(f11)"` asserts that an instruction depends on `f0-f11`, preventing the compiler from optimizing away the code that initializes these registers.
     ```cpp
     // register declarations
     
     float t;
     asm volatile (
         ".insn u 0x0b, %0, 0x00018\n\t"
         : "=f"(t)
         : "f"(f0), "f"(f1), "f"(f2), "f"(f3), "f"(f4), "f"(f5),
           "f"(f6), "f"(f7), "f"(f8), "f"(f9), "f"(f10), "f"(f11)
     );

     hit.t = t;
     return hit.t < ray.t_max;
     ```

    Nice! Now calling the `sphisect()` function will embed our new `sphisect` instruction when you compile the kernel next time with your RISC-V compiler. However, you won't be able to see the `sphisect` mnemonic in your kernel's object dump like other standard instructions. Instead, expect to see something as follows in your object dump:

    ```asm
     # ...
     10184:	0007a007    flw	ft0,0(a5)  # initializing our registers
     10188:	0047a087    flw	ft1,4(a5)
     1018c:	0087a107    flw	ft2,8(a5)
     10190:	00c7a187    flw	ft3,12(a5)
     10194:	0107a207    flw	ft4,16(a5)
     10198:	0147a287    flw	ft5,20(a5)
     1019c:	0187a307    flw	ft6,24(a5)
     101a0:	01c7a387    flw	ft7,28(a5)
     101c4:	0007a407    flw	fs0,0(a5)
     101c8:	0047a487    flw	fs1,4(a5)
     101cc:	0087a507    flw	fa0,8(a5)
     101d0:	00c7a587    flw fa1,12(a5)
     101d4:	00018e0b  .insn 4, 0x00018e0b  # that is sphisect! (should be of the form 0x00018<XX>b)
     # ...
    ```
    Your object dump may have other lines of assembly interleaved in between the ones shown above. Don't worry, that's the compiler doing its job just right! Congratulations if your instruction has made it into your kernel!
    
## Step 3: Hardware (Cycle-Level) Implementation

In this step, we will build all the plumbing required to make the TRaX thread processors run our sphere intersection unit when they encounter our custom `sphisect` instruction.

When we say "Hardware Implementation", we don't actually mean making physical hardware. We just intend to describe the new hardware at a highly resolved granularity (with cycle-level accuracy) to the Arches simulator. That means defining the following information:

   * The instruction that invokes it;
   * The function it performs;
   * The registers it accesses;
   * The memory addresses it reads or writes; and
   * The number of cycles it takes to complete.
   
The closer this information is to actual hardware, the more accurate your Arches simulation will be. More on this later.

1. Let us begin implementing our hardware by having `sphisect` invoke our sphere intersection hardware unit. You will find an array `InstructionInfo isa_custom0_000_imm[]` in file `src/arches-v2/main.cpp`. `custom0` is our instruction's opcode and `000` is `funct3`. This array contains all the `U`-encoded TRaX custom instructions! Add our `sphisect` instruction to this array as follows:
    ```cpp
    const static InstructionInfo isa_custom0_000_imm[8] =
    {
        /* ... */
        InstructionInfo(0x3, "sphisect", InstrType::CUSTOM4, Encoding::U, RegFile::FLOAT, EXEC_DECL
        {
            // reach here when the thread processor sees a sphisect
        }),
    };
    ```
    `InstructionInfo` is a core Arches data structure that provides all information about your custom ISA to Arches. `EXEC_DECL` declares the function which will be called when the instruction decoded by a thread processor matches that described by `InstructionInfo`.
    
2. However, just declaring the new instruction is not enough. We must register this instruction to the Arches ISA database. In the same file, in the function `run_sim_trax()`, add this line just after the kernel ELF is loaded.
   ```cpp
   ISA::RISCV::InstructionTypeNameDatabase::get_instance()[ISA::RISCV::InstrType::CUSTOM4] = "SPHISECT";
   ```
   Now the TRaX thread processor decoders do actually recognise an instruction called `sphisect`, and will call the function declared by `EXEC_DECL`.
   
3. Now let's make our hardware functionally accurate. It must first correctly extract values from registers `f0-f11` and then call the same `rtm::intersect()` function we defined in `include/rtm/intersect.hpp` earlier while implementing our gold reference.
    ```cpp
    InstructionInfo(0x3, "sphisect", InstrType::CUSTOM4, Encoding::U, RegFile::FLOAT, EXEC_DECL
    {
		Register32 *fr = unit->float_regs->registers;

		rtm::Ray ray;
		ray.o.x   = fr[0].f32;
		/* ... */
		ray.t_max = fr[7].f32;

		rtm::Sphere sphere;
		sphere.center.x = fr[8].f32;
		/* ... */
		sphere.radius   = fr[11].f32;

		rtm::Hit hit;
		if( rtm::intersect(sphere, ray, hit) )
		{
			unit->float_regs->registers[instr.rd].f32 = hit.t;
		}
		else
		{
			unit->float_regs->registers[instr.rd].f32 = ray.t_max;
		}
    }),
    ```