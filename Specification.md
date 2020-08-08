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
      * [Structs](#structs)
      * [Enums](#enums)
      * [while](#while)
      * [for](#for)
      * [if](#if)
      * [use](#use)
      * [Functions](#functions)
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

<!-- Added by: jch, at: Fri 07 Aug 2020 08:57:10 PM EDT -->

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

An array's type is specified as `T[n]`, where `T` is the type of the elements and `n` is the number of items. For example, a ten element array of `i8`s would be of type `i8[10]`. 

## Pointers

## Structs

## Enums

## while

## for

## if

## use

## Functions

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

