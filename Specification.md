# The Elgin Language Specification

<!--ts-->
   * [The Elgin Language Specification](#the-elgin-language-specification)
      * [Introduction](#introduction)
      * [Hello World](#hello-world)
      * [Comments](#comments)
      * [Values](#values)
         * [Primitive Types](#primitive-types)
         * [Integer Literals](#integer-literals)
         * [Floating-point Literals](#floating-point-literals)
         * [String and Character Literals](#string-and-character-literals)
      * [Variables](#variables)
         * [Constants](#constants)
         * [Lexical Scope](#lexical-scope)
         * [undefined](#undefined)
      * [Operators](#operators)
         * [Arithmetic Operators](#arithmetic-operators)
         * [Bitwise Operators](#bitwise-operators)
         * [Logical Operators](#logical-operators)
         * [Comparison Operators](#comparison-operators)
      * [Arrays](#arrays)
      * [Pointers](#pointers)
      * [Type Aliases](#type-aliases)
      * [Structs](#structs)
         * [Stuct Initialization Syntax](#stuct-initialization-syntax)
         * [Field Access](#field-access)
         * [Methods of Structs](#methods-of-structs)
      * [Enums](#enums)
      * [while](#while)
      * [loop](#loop)
      * [for](#for)
      * [if](#if)
      * [switch](#switch)
      * [use](#use)
      * [Procedures](#procedures)
         * [return](#return)
      * [Union Types](#union-types)
      * [Casting](#casting)
         * [Type Coercion](#type-coercion)
         * [Explicit Casts](#explicit-casts)
      * [Pragmas](#pragmas)
      * [Assembly](#assembly)
      * [C Interop](#c-interop)
      * [Builtin Functions](#builtin-functions)
      * [Memory Management](#memory-management)
         * [Allocators](#allocators)
      * [Build System](#build-system)

<!-- Added by: jch, at: Tue 11 Aug 2020 08:23:51 PM EDT -->

<!--te-->

## Introduction

This document is the home of the official Elgin language specification. The ultimate goal of the document (when it is complete) will be to fully document every aspect of the Elgin language for future reference. This document is not a tutorial, rather it is a detailed enumeration of each feature of the language and how it functions.

## Hello World

Here is a simple Hello World program in Elgin:

```
use std.io

proc main() {
    io.out.writeLn("Hello world!") 
}
```

## Comments

Comments begin with `#` and go to the end of the line. There are also documentation comments which begin with `#:`. Elgin has no multiline comments; instead, use an editor with support for easily commenting out regions of code in a line fashion.

## Values

### Primitive Types

There are a number of primitive types which are commonly used. Numeric types consist of a single letter to indicate the type of numeral, followed by a bit width (commonly 8, 16, 32, 64, or 128, although arbitrary bit widths are supported for non-floating point numeric types). Here are the available numeric types:

- Integers (signed): `i8`, `i16`, `i32`, `i64`, `i128`, `iX` where `X` is an arbitrary bit width no more than 65,535
- Naturals (unsigned): `n8`, `n16`, `n32`, `n64`, `n128`, `nX` where `X` is an arbitrary bit width no more than 65,535
- Floats: `f32`, `f64`, `f128`

There is one primitive string type, `str`, which is a `const`, null-terminated, string of ASCII characters. Because it is `const`, it is an error to use it in a non-`const` environment (i.e. assign it to a variable). If a more flexible, mutable string type is needed, one is provided in the `std.string` module of the standard library.

There is also a straightforward boolean type, `bool`, whose two values are `true` and `false`, as well as a singleton type `nonetype`, with a single value `none`.

### Integer Literals

Integer literals are extremely straightforward. Decimal literals work as expected, and other bases (binary, octal, and hexadecimal) can be specified with a prefixed `0` along with the literal type (`b`, `o`, or `x`). Underscores can be used as needed and are ignored.

```
100_000_000
123456
0b10101010
0o765
0xAA55
```
### Floating-point Literals

Floating point literals behave as expected. A leading or terminating decimal point is permitted with an implied zero.

```
0.1234 == .1234
1. == 1.0
12345.6789
```
### String and Character Literals

Normal string literals are enclosed in double quotes and support the following escape sequences:

- `\"` is a literal double quote
- `\\` is a literal backslash
- `\n` is a newline
- `\r` is a carriage return
- `\t` is a tab
- `\0` is a null character
- `\uXXXX` is a two-byte unicode codepoint (where X is a valid hexadecimal digit)
- `\UXXXXXXXX` is a four-byte unicode codepoint (where X is a valid hexadecimal digit)

String literals can alternatively be enclosed in backticks to turn them into raw string literals, which do not support any of the above escapes but which allow these special characters to be embedded literally.

Character literals are enclosed in single quotes and support all of the above escape sequences with the exception of `\"`, which is replaced with `\'` for a literal single quote.

```
"Hello world!"
"with a newline\n"
`these\"slashes"\won't\be\a\problem!`
'\uFFFF'
'a'
```

## Variables

Variables are declared with the `var` keyword, followed by the name of the variable and it's type. A declaration can optionally be accompanied by a binding with `=`. If the value is omitted, the variable will be set to `undefined` (see below). If the type is ommited, it will be infered from context.

```
var n = 1
var x i16
var cool bool = false
```

### Constants

Constants are declared in the same fashion as variables, however using the `const` keyword instead of `var`. Constants are special in that not only are they immutable, but their value is known at compile time. This means the value of a constant must be a constant expression which is known at compile time.

### Lexical Scope

Constants are permitted either at the top level of a program or inside a procedure. In the former case, their scope is for the entire program, whereas in the latter case they are scoped to the function in which they are defined. It is a compile error for a `var` declaration to appear at top level, so variables are always scoped at minimum to the function in which they appear. Both `const` and `var` declarations can appear inside other statement blocks (such as within `if` or `while` statements) and these also introduce their own lexical scope. A general rule of thumb is that any pair of curly braces introduces a seperate lexical scope.

### undefined

The special value `undefined` indicates the absence of a value. It is an error to use `undefined` in any fashion in a program. Variables which are not initialized to a value are given the value `undefined` by default.

## Operators

Below is the table of all operators in the language. Unlike many other languages, operator overloading is not supported, so you can be completely sure that operators function exactly as shown here in all cases. In general, arithmetic operators do not coerce their operands if they are different, instead raising a type error. This occurs even if the two types are theoretically compatible (i.e. an `i32` and an `i64`). The programmer must be extremely explicit about the types used in a program. The only exception to this is numeric literals, which can be coerced to the correct type (however integer literals can only be coerced to `i` and `n` types, and float literals only to `f` types). Integer overflow is always a runtime error, as is division by zero. Here is the full list of operators:

### Arithmetic Operators

- `a + b`: addition
- `a - b`: subtraction
- `a * b`: multiplication
- `a / b`: floating point divison (requires float arguments)
- `a // b`: integer division (truncates explicitly)
- `a % b`: modulo (remainder)
- `-a`: negation

### Bitwise Operators
- `a & b`: bitwise AND
- `a | b`: bitwise OR
- `a ^ b`: bitwise XOR
- `~a`: bitwise NOT (inversion)

### Logical Operators
- `a and b`: short circuiting boolean AND
- `a or b`: short circuiting boolean OR
- `not a`: boolean NOT

### Comparison Operators
- `a == b`: equal
- `a != b`: not equal
- `a > b`: greater than
- `a < b`: lesser than
- `a >= b`: greater than or equal to
- `a <= b`: lesser than or equal to

## Arrays

Arrays are numbered sequences of values of a certain type. They have a fixed size which is part of the type of the array, and must be compile time known. Arrays cannot be resized and elements cannot be inserted or removed. If this sort of dynamic data structure is needed, explore the options in the `std.collections` module of the standard library.

An array's type is specified as `[n]T`, where `T` is the type of the elements and `n` is the number of items. For example, a ten element array of `i8`s would be of type `[10]i8`. 

Array elements can be accessed using square brackets: `x[0]` for example.

## Pointers

## Type Aliases

Type aliases allow you to create user-defined aliases for existing types. These are transparent aliases, meaning there is no distinction between the defined alias and the additional type. Type aliases get resolved to their underlying types at compile time just like constants. Type aliases are created with the keyword `type`, followed by syntax resembling a `var` statement but dealing with types. It is conventional that user defined types begin with an uppercase letter. Here is a simple `type` declaration that creates a type alias for `n16` called `Age`:

```
type Age = n16
```

Type aliases can be used to improve the readability of a program, especially in cases where a complex type is used over and over. As they are resolved at compile time, they have zero runtime overhead.

## Structs

`Struct`s will be familiar to anyone coming from another C-like programming language. `Struct`s are user-defined compound datatypes which contain fields of other types. `Struct` fields are accessed using the dot (`.`) operator. A typical `struct` declaration looks like this (for a simple 2D Point):

```
struct {
    x: f64
    y: f64
}

# or on one line
struct { x: f64, y: f64 }
```

Unlike other C languages, you will notice that this definition has no name given to it. This is because unlike some other languages, this `struct` declaration is simply a type, i.e. it occupies the same syntactic slot as the identifier `i32`. You can technically use it as such (although this is unreadable and not recommended):

```
proc distance_between(p1: struct { x: f64, y: f64 }, p2: struct { x: f64, y: f64 }) {
    # implementation here
}

```

As this is completely impractical for most uses of `struct`s, `struct`s are almost always used in conjunction with a type alias. Here is the above Point declaration as it would actually appear in a program:

```
type Point = struct {
    x: f64
    y: f64
}

proc distance_between(p1: Point, p2: Point) {
    # implementation here
}
```

### Stuct Initialization Syntax

Once a `struct` is defined, new instances of it can be created with the shorthand `struct` initialization syntax:

```
var p1: Point = { .x = 10, .y = 40 }

# or multiline, with no commas
var p2: Point = {
    .x = 10
    .y = 100
}

```

It is an error if not all fields are assigned a value. Type annotations must also always be used with this syntax, as the compiler cannot infer the `struct` type automatically.

### Field Access

As in most programming languages, fields of `struct`s are accessed with the dot operator (`struct.field`). This operator also applies auto-indirection, dereferencing pointers as many levels as neccessary until the struct can be accessed. This removes the need for a special syntax for accessing fields of `struct` pointers, such as C's `->` operator.

### Methods of Structs

Unlike other modern programming languages like Rust, there is no `impl` block or similar which allows you to define methods on `struct`s in an object-oriented manner. However, thanks to UFCS, it is possible to define procedures which are syntactically identical to conventional method access. UFCS (or Uniform Function Call Syntax) is a feature which removes the distinction between methods and functions (or procedures) by allowing the dot syntax to be used for any function. That is, the following two procedure calls are identical.

```
foo(bar, baz)

bar.foo(baz)
```

This means that defining "methods" on `struct`s is as simple as defining a function which takes a (pointer to a) `struct` as its first parameter, for example:

```
proc transform(p: *Point, x: f64, y: f64) {
    # implementation here
}
```

## Enums

## while

`While` statements are used to create conditional looping constructs. The syntax of the `while` statement should be familiar to programmers of C-like programming languages, expect the braces are mandatory and parentheses are optional. In all other respects the `while` statement behaves essentially as expected. Here is a straightforward sample:

```
use std.io.out

var i = 0
while i <= 10 {
    out.writeFmt("{}", i)
    i += 1
}
```

## loop

The `loop` statement is extremely simple syntactic sugar for an infinite loop (`while true`). It is useful for creating loops where the end condition is unknown, complex, or nonexistent. Here is a useless example which prints `"Hi!"` forever:

```
use std.io.out

loop {
    out.writeLn("Hi!")    
}
```

## for

## if

`If` statements are used to select options based on the output of a boolean comparison or logic operation. The syntax of the `if` statement should be familiar to anyone who has used a C-like programming language before, except the braces are mandatory and parentheses are optional. In addition to the traditional `if` and `else`, there is also an `elif` to make chains of `if`s more readable. Here is a simple example:

```
use std.io

proc main() {
    var input = io.in.readLn()
    var num = input.parse()

    if num < 10 {
        io.out.writeLn("Num is less than 10!")
    } elif num > 10 and num < 100 {
        io.out.writeLn("Num is between 10 and 100!")
    } else {
        io.out.writeLn("Num is more than 100!")
    }
}
```

## switch

## use

The `use` statement is used to access other modules or objects from your code, both third party libraries and your own creations. In its simplest form, `use` is followed by a specification of the path to look for the module. Module paths take two forms: standard and relative. Standard paths are based on the library search path `$ELGIN_PATH/lib` (which defaults to `~/.elgin/lib`), whereas relative paths are based on the root of the current project directory. Paths correspond exactly to folder structure, but with slashes replaced with periods. For instance, the module `std.io` is located at `~/.elgin/lib/std/io.eln`. You can also import any declarations in modules by treating them as part of the path. To make a path relative, begin the path with a leading period. Here are some sample module `use`s:

```
use std.io # io.eln in $ELGIN_PATH/lib/std

use std.path.combine # the combine() proc in $ELGIN_PATH/lib/std/path

use .mod1 # mod1.eln in the current project directory
```

## Procedures

Procedures are the same as functions in other languages. A procedure is declared with the keyword `proc`, which is followed by a name, list of arguments, and finally a return type. If no return type is specified, no value can be returned. Type annotations are mandatory in the argument list. If there is a procedure body, it follows enclosed in curly braces. Alternatively, if there is no body provided, the `proc` statement instead declares the existence of a procedure elsewhere (useful for certain aspects of FFI).

Unlike C, function declarations are handled in a seperate compiler pass prior to the bodies, so forward declarations are unnecessary, even for recursive functions.

Here is a simple procedure which computes the factorial of its parameter in a recursive fashion:

```
proc factorial(n: i64): i64 {
    if n == 0 {
        return 1
    } else {
        return n * factorial(n - 1)
    }
}
```

The final expression in a procedure is implicitly returned. If returning early is required, or for more explicitness, the `return` keyword can be used.

### return

The `return` keyword is used to halt execution of a function and optionally return a value. `Return` can either take an expression after it, in which case the value of that expression is returned to the callee, or it can appear alone, in which case it simply passes execution back to the callee with no value.

## Union Types

## Casting
### Type Coercion
### Explicit Casts

## Pragmas

## Assembly

## C Interop

## Builtin Functions

## Memory Management
### Allocators

## Build System

