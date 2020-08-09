# Elgin IR Format and Type Inference

In order to more easily affect compile time checks and type inference, the Elgin compiler converts code into its own IR representation before translating it to LLVM IR. This IR allows the compiler to perform more efficient and straightforward analysis of the code as well as making the LLVM code generation simpler.

Here is a simple example of a program that prints the numbers 1 to 100 at three stages of compilation: original Elgin code, Elgin IR before type inference, and Elgin IR after type inference. This final stage would then be translated into LLVM IR and compiled.

Original code:

```
use std.io.out

proc main() {
    var i = 1
    while i <= 100 {
        out.writeFmt("{}", i) 
    }
}
```

Pre-type inference Elgin IR

```
#proc [name: main, args: [], return-type: undefined]
push 1          $1::integral
allocate 'i'    $2

#1:
load 'i'        $2
push 100        $3::integral 
compare le      bool
branch $2, $1   noreturn

#2:
load 'out'      Stream
push "{}"       str
load 'i'        $2
call 'writeFmt' undefined
jump $1         noreturn

#3:
push undefined  undefined
return
```

After this stage, Elgin performs type inference and checking on the program. This is done using a straightforward algorithm called the Wand algorithm. Wand is a constraint type inference algorithm which operates in three distinct phases.

Phase 1 is type annotation. The algorithm goes through each instruction and assigns it a new numeric type variable. It also ensures that references to program variables (like `i` in the above sample) are given the same variable, and that literals are given the proper trait constraints (such as integer literals needing the `::integral` constraint. Finally, it takes into account any existing type annotations given by the programmer. This phase is completed as part of the Elgin IR generation, and so the analysis proceeds from Phase 2.

Phase 2 is constraint generation. This is the most complex of the phases, where the algorithm steps through each instruction and generates new constraints for how the types behave. For instance, the line `allocate 'i'` in the above sample will set the variable `i` to the value on the stack, which is of type `$1::integral`. Therefore, since you can only assign variables to values of the correct type, the algorithm generates the type constraint `$2 == $1::integral`. A similar process occurs for each instruction.

After all the constraints have been generated, Phase 3 is constraint solving. The algorithm goes through the rules of constraints and solves them using simple substitution (like high school algebra). This section also applies the substitutions directly to the IR, yielding the typed IR which is ready for LLVM code generation. If the constraint system can not be solved, then there is a type error, which is indicated to the programmer. The program either requires a more specific type annotation somewhere or the programmer tried to use a type in the wrong context. For our example, the final typed IR looks like this:

```
#proc [name: main, args: [], return-type: undefined]
push 1          i64
allocate 'i'    i64

#1:
load 'i'        i64
push 100        i64
compare le      bool
branch $2, $1   noreturn

#2:
load 'out'      Stream
push "{}"       str
load 'i'        i64
call 'writeFmt' undefined
jump $1         noreturn

#3:
push undefined  undefined
return
```

This IR is now ready for the relatively straightforward transformation into LLVM IR.

