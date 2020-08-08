# Elgin IR Format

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
allocate 'i'    unknown

#1:
load 'i'        unknown
push 100        $2::integral 
compare le      bool
branch $2, $1   noreturn

#2:
load 'out'      Stream
push "{}"       str
load 'i'        unknown
call 'writeFmt' undefined
jump $1         noreturn

#3:
push undefined  undefined
return
```

After this stage, Elgin performs type inference and checking on the program. In this instance, the only value whose type must be inferred is `i`. This is done using a collection of rules on how the types on the stack interact. For example, the `allocate` instruction takes on the type of the value on top of the stack. The type in this case is the complex type `$1::integral`, which is a type variable with the trait constraint `integral`, which is used for integers. This is the type of all integer literals, as they have not yet been assigned a specific integer type. In a special process at the end of type analysis, if there are any type variables left with the bound `::integral`, they will be turned into the correct sized integer for the system architecture, and the same with the bound `::floating`. So in this particular case the `allocate 'i'` instruction will gain the type `$1::integral`. This type will also apply to `i` as a variable, which means that it will affect `load 'i'` as well. The `compare` instruction has the type signature `$1, $1 -> bool`, meaning that its two arguments must have the same type. Therefore we say that `compare` has unifying behavior as it creates a new type rule for its two operands, in this case `$1::integral == $2::integral`. 

After all the type analysis is completed, unification begins by going through all the rules. In this case there is only one rule present: `$1::integral == $2::integral`. Because the trait bounds are identical, they are ignored by the unifier, which sees `$1 == $2`, and so it changes them both to `$1`. With unification complete, the only type variable remaining is `$1::integral`, which as mentioned above will get substituted with the architecture specific integer type, probably either `i32` or `i64`. The type analysis is complete, and here is the post-type inference IR (assuming a typical 64-bit system):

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

