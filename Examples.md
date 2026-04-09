# Adding a Custom Special Function Unit to TRaX++

## Part 1: Software Implementation - the Gold

1. Create a new file `include/rtm/sphere.hpp` and add to it a struct describing a sphere and a scene description with only spheres. A sample scene description can be just a list of spheres.
    ```cpp
    /* guards, includes, ... */

    namespace rtm
    {

    struct Sphere 
    {
        vec3 center;
        float radius;
    };

    struct SphereList
    {
        Sphere *spheres;
        uint sphere_count;
    };

    }
    ```

2. Define an `intersect()` function for spheres inside `include/rtm/intersect.hpp`. This function shall describe the behaviour of our sphere intersection unit.
    ```cpp
    inline bool intersect(const rtm::Sphere& sphere, const rtm::Ray &ray, rtm::Hit& hit)
    {
        /* ... */
    }
    ```
  
3. Define an `intersect_scene()` function that traverses through your scene description to detect a hit in file `src/trax-kernel/trax-kernel.cpp`.
    ```cpp
    inline bool intersect_list(const rtm::SphereList& sphere_list, const rtm::Ray &ray, rtm::Hit &hit)
    {
        /* ... */
    }
    ```
  
4. Add an instance of your scene description inside `TRaXKernelArgs`.
    ```cpp
    struct TRaXKernelArgs
    {
        /* ... */

        SphereList sphere_list;

        /* ... */
    }
    ```

5. In the non-RISC-V TRaX kernel `main()`, initialize `sphere_list` with a few spheres
    ```cpp
     /* ... */
     
     Sphere spheres[3];
     
     /* initialize sphere radii and centers */
     
     args.sphere_list.spheres = spheres;
     args.sphere_list.sphere_count = sizeof(spheres) / sizeof(Sphere);
     
     /* ... */
    ```

6. In the non-RISC-V TRaX kernel `kernel()` function, use the `intersect_scene()` function to detect a hit, and shade with a color of your choice. For example, you can choose to use a hash generated using the `hit.id`.
   ```cpp
   if( intersect_list(args.sphere_list, ray, hit) )
   {
       args.framebuffer[fb_index] = rtm::RNG::hash(hit.id + 1) | 0xff000000;  // RNG::hash(0) will be black, so add 1 to hit.id
   }
   else
   {
       args.framebuffer[fb_index] = 0xff000000;
   }
   ```

Congratulations if you got this working! Your Gold implementation is now ready and you can proceed to put this onto some (simulated) hardware!

## Part 2: Designing the Instruction

In this step, we will create our own custom RISC-V instruction. We will build all the "plumbing" required to make the TRaX++ thread processors run our sphere intersection unit when they encounter this custom instruction.

Just like how a function in a C-like programming language has arguments, our custom instruction will have operands. The hardware component that handles movement of operands is called a register.

To design an instruction means to define the following information for the instruction:
  * the number of operands;
  * the data type of operands;
  * the order in which to specify operands;
  * the hardware registers the operands will be using; and
  * the instruction's `opcode`.

As you might guess, this process is not arbitrary. We must follow the RISC-V specification to structure this information into a bitwise layout. It is recommended to read [RISC-V Unprivilaged RV32 Integer Base Instruction Formats](https://docs.riscv.org/reference/isa/unpriv/rv32.html#rv32) before moving ahead.

Once our instruction is designed, it becomes a new member of the TRaX++ custom ISA with its own unique bit-pattern.

1. Let's first give our new instruction a mnemonic: `sphisect` (pronounced s-p-h-eye-sect or sfie-sect, whatever you like). Feel free to call it whatever you want!

2. The bitwise layout of an instruction is specified by its encoding (a.k.a. instruction format or type). The `32-bit RISC-V Base Integer ISA` (`RV32I`) has 4 instruction formats: `R, I, S, U`. For the sake of simplicity, we will choose the `U` encoding.

    You can read more about `RV32I` instruction formats here: [RV32I Base Integer Instruction Set](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#rv32).

   The bitwise layout of a `U`-type instruction is:
   ```
    +--------------------+------------------+---------------------+
    | ... imm[31:12] ... | ... rd[11:7] ... | ... opcode[6:0] ... |
    +--------------------+------------------+---------------------+
   ```

3. The least significant 7 bits in the `U` instruction format are occupied by an `opcode`. Each opcode has a unique bit-pattern, which the instruction decoding hardware of a thread processor uses to decode the instruction's format and the specific operation the instruction was issued to perform. For readability, the RISC-V specification has assigned a name to every opcode.

    Of all the `32/64-bit RISC-V General ISA` (`RV32/64G`) opcodes, 4 are recommended for extending the ISA. They are called `custom-0`, `custom-1`, `custom-2` and `custom-3`. You can read more about opcodes here: [Appendix A: RV32/64G Instruction Set Listings](https://riscv.github.io/riscv-isa-manual/snapshot/spec/#rv32-64g).

    In the current state of TRaX++, the number of custom instructions implemented is yet to exceed the maximum number of instructions we can have under the `custom-0` opcode (more on this coming up ahead). Moreover, all the plumbing required to add this opcode has already been done for us. Thus, it makes most sense for us to use the `custom-0` opcode for our new instruction. `custom-0`'s bit-pattern is `0001011` or `0x0b` in hexadecimal.
   
    Thus, our instruction now looks like:

    ```
    +--------------------+------------------+-------------+
    | ... imm[31:12] ... | ... rd[11:7] ... | 0 0 1 0 1 1 |
    +--------------------+------------------+-------------+
   ```
   
4. Next, the most significant 20 bits of a `U`-type instruction hold what's called an "immediate" value. The word "immediate" is used in the sense that this value becomes available to our thread processor immediately after the instruction is decoded. If our opcode was _not_ a custom opcode, the meaning of content in `imm` would have been strictly regulated by the RISC-V standard. For example, the `lui` instruction is a standard RV32I instruction, is encoded as a `U`-type instruction, and is designed to copy `imm[31:12]` to a strictly specified region of the destination register (`rd`).

    However, since we are using a custom opcode, we are free to define a meaning for the `imm` bits. Since we would like to have more than just one instruction per custom opcode, we might want to use the `imm` bits to distinguish our custom instructions, just as how the RISC-V specification uses the `opcode` bits to distinguish its standard instructions. That's exactly what TRaX++ does.
    
    The TRaX++ custom ISA splits `imm` into 2 regions. The first region is 3-bits wide and is called `funct3 = imm[14:12]`. The second region is the remaining 17 bits of `imm` and is called `func_code = imm[31:15]`. When `funct3 = 0x0`, TRaX++ interprets the instruction as a `U`-type instruction. It must be noted that since we are inventing a custom instruction, we are free to limit the number `func_code` bits. Currently there just isn't any need to split `imm` further.
    
    That gives us a layout for any `U`-type TRaX++ custom instruction:
    
    ```
    +--------------------------+-------+------------------+-------------+
    | ... func_code[31:15] ... | 0 0 0 | ... rd[11:7] ... | 0 0 1 0 1 1 |
    +--------------------------+-------+------------------+-------------+
    ```
    
    This layout also tells us how many `U`-type instructions we can have. With a quick calculation, it can be seen that there are $2^{17}$ $=$ 131,072 unique `func_code`s. Since each `func_code` corresponds to a unique `U`-type instruction, we can implement 131,072 different `U`-type TRaX++ custom instructions (provided we don't reduce the number of `func_code` bits in the future)!
    
5. When the TRaX++ thread processor decodes an instruction to find the `opcode = custom-0` and `funct3 = 0x0`, it uses the `func_code` bits to associate the instruction with a TRaX++ hardware unit.
    
    TRaX++ has implemented the following custom instructions.

    |  Mnemonic  | `func_code` | `funct3` | Encoding | Hardware Unit Association |
    | :---:      | :---:       | :---:    | :---:    | :---:                     |
    | `fchthrd`  | 0x00000     | 0x0      | `U`      | Thread Processor Unit     |
    | `boxisect` | 0x00001     | 0x0      | `U`      | Box Intersection SFU      |
    | `triisect` | 0x00002     | 0x0      | `U`      | Triangle Intersection SFU |
    | `traceray` | Irrelevant  | 0x5      | `I`      | Ray Traversal Unit        |
    | `sample2d` | Irrelevant  | 0x6      | `I`      | Texturing Unit            |
    
    Note that when `funct3` $\neq$ `0x0`, the instruction is **_not_** interpreted by TRaX++ as `U`-encoded, even if it was `U`-encoded according to the RISC-V standard in the kernel's ELF (binary) file. The reason for this discrepancy is that TRaX++ overlays its own ISA over the RISC-V ISA, such that the TRaX++ ISA is active only when the instruction has a custom opcode. Thus, the bit positions of `func_code` take on different meanings when the instruction's encoding is not `U`-type.
    
    Since we have decided that `sphisect` will be a `U`-encoded instruction in the TRaX++ ISA, we must choose a `func_code` from the set of available `func_code`s $=$ `[0x00003, 0x1ffff]`. Let's choose the function code `0x00003`.
    
    Our instruction layout thus becomes:
    
    ```
    +-------------------+-------+------------------+-------------+
    | 0 0 0 ... 0 0 1 1 | 0 0 0 | ... rd[11:7] ... | 0 0 1 0 1 1 |
    +-------------------+-------+------------------+-------------+
    __func_code[31:15]__|_funct3_                                  = TRaX++ `U`-encoded instruction
    _________imm[31:12]__________                  __opcode[6:0]__ = RISC-V `U`-encoded instruction
    ```
    
6. 