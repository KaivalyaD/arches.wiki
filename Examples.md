<!-- # 1. Getting Started -->

<!-- # 2. Simulating a Custom Kernel -->

<!-- # 3. Adding Custom Instructions -->

<!-- # 4. Adding Custom Hardware using no Memory Operations -->

<!-- # Adding Custom Hardware using Memory Operations -->

# Adding a Custom Sphere Intersection Hardware Unit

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

2. Define an `intersect()` function for `Sphere`s inside `include/rtm/intersect.hpp`. This function shall describe the behaviour of our sphere intersection unit.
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

## Part 2: Designing the Sphere Intersection Hardware Unit

### Designing the Instruction

In this step, we will create our own custom RISC-V instruction. We will build all the "plumbing" required to make the TRaX++ thread processors run our sphere intersection unit when they encounter this custom instruction.

Just like how a function in a C-like programming language has arguments, our custom instruction will have operands. The hardware component that handles movement of operands is called a register.

To design an instruction means to define the following information for the instruction:
  * the number of operands;
  * the data type of operands;
  * the order in which to specify operands;
  * the hardware registers the operands will be using; and
  * the instruction's `opcode`.

As you might guess, this process is not arbitrary. We must follow the RISC-V specification to structure this information into a bitwise layout. It is recommended to read [RISC-V Unprivilaged RV32 Integer Base Instruction Formats][https://docs.riscv.org/reference/isa/unpriv/rv32.html#rv32] before moving ahead.

Once our instruction is designed, it becomes a new member of the TRaX++ custom ISA with its own unique bit-pattern. Our next job would then be to setup the TRaX++ thread processor unit such that whenever it encounters this bit-pattern, it thinks: "that bit pattern corresponds to engaging the sphere intersection unit".

1. Let's first give our new instruction a mnemonic: `sphisect` (pronounced s-p-h-eye-sect or sfie-sect, whatever you like). Feel free to call it whatever you want!

2. The bitwise layout of an instruction is specified by its encoding (a.k.a. instruction format or type). The `32-bit RISC-V Base Integer ISA` (`RV32I`) has 4 instruction formats: `R, I, S, U`. For the sake of simplicity, we will choose the `U` encoding.

    You can read more about `RV32I` instruction formats here: [RV32I Base Integer Instruction Set][https://riscv.github.io/riscv-isa-manual/snapshot/spec/#rv32].

   The bitwise layout of a `U`-type instruction is:
   ```
    +--------------------+------------------+---------------------+
    | ... imm[31:12] ... | ... rd[11:7] ... | ... opcode[6:0] ... |
    +--------------------+------------------+---------------------+
   ```

3. The least significant 7 bits in the `U` instruction format are used to specify an `opcode`. Each `opcode` has a unique bit-pattern which the instruction decoding hardware of a thread processor uses to decode the instruction's format, and the specific operation the instruction was issued to perform. For readability, the RISC-V specification has assigned a name to every opcode.

    Of all the `32/64-bit RISC-V General ISA` (`RV32/64G`) `opcode`s, 4 are recommended for extending the ISA. They are called `custom-0`, `custom-1`, `custom-2` and `custom-3`. You can read more about `opcode`s here: [Appendix A: RV32/64G Instruction Set Listings][https://riscv.github.io/riscv-isa-manual/snapshot/spec/#rv32-64g].

    In the current state of TRaX++, the number of implemented custom instructions is yet to exceed the 'instruction capacity' of the `custom-0` `opcode`; and all the plumbing required to add this `opcode` has already been done. Thus, it makes most sense for us to use the `custom-0` `opcode` which has the bit-pattern `0001011` or `0x0b` in hexadecimal.
   
    Thus, our instruction now looks like:

    ```
    +--------------------+------------------+-------------+
    | ... imm[31:12] ... | ... rd[11:7] ... | 0 0 1 0 1 1 |
    +--------------------+------------------+-------------+
   ```
   
4. 