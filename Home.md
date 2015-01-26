# Impala User Guide

Impala is an imperative language with functional flavoured constructs. This document is a user guide for the Impala language: it features a step by step introduction to Impala, with a lot of examples.

# 1. Installation

Currently, there is no installer for Impala, so you need to build it from source. To install the Impala compiler, you need [LLVM 3.4](http://llvm.org/releases/download.html#3.4.2), [Thorin](https://github.com/AnyDSL/thorin), [Impala](https://github.com/AnyDSL/impala), and [CMake](http://www.cmake.org/download/).

To install Impala under GNU/Linux, you have to follow the following steps:

  * Build and install LLVM-3.4, with the following CMake flags correctly set up:

        BUILD_SHARED_LIBS    = ON
        LLVM_ENABLE_RTTI     = ON
        LLVM_INSTALL_PREFIX  = <Desired local LLVM installation directory>

  * Add the generated LLVM binaries and libraries to your PATH. To do so, add the following lines to your .bashrc file:

        export PATH = <LLVM installation directory>/bin: $PATH
        export LD_LIBRARY_PATH = <LLVM installation directory>/lib: $PATH

  * Build Thorin, using CMake.

  * Build Impala using CMake and with the option THORIN_DIR set to the directory in which Thorin resides. You may want to add Impala to your PATH at this point:

        export PATH = <impala source directory>/build/bin: $PATH

# 2. Basics

Impala is a language that is designed to write DSLs. As such, it comes with no standard library. You can, however, interface Impala code with C/C++ code easily. The first thing you might want to write is a "Hello, world" program:

    extern "C" {
        fn println(&[u8]) -> ();
    }

    extern
    fn hello() -> () {
        println("Hello, world !");
    }

This snippet of Impala code declares two functions:

  * _println_, which is declared as **extern "C"**, that is, not implemented in Impala but in C, in another source file. It has the signature **(&[u8]) -> ()**, which means it takes a pointer to an array of unsigned bytes, and returns nothing (void).

  * _hello_, which is declared **extern**, that is, callable from C, outside Impala. It has the signature **() -> ()**, which means it takes no argument and returns nothing.

To actually run this impala code, you need a host program in C/C++. This is how a typical C program would call the "hello" function from Impala:

    #include <stdio.h>

    extern void hello();

    void println(const char* str) {
        puts(str);
    }

    int main(int arc, char** argv) {
        hello();
        return 0;
    }

Now, to compile and run this code, you can type in a console:

    impala hello.impala -emit-llvm
    clang hello.c hello.bc -o hello

The impala compiler will generate two files:

  * "hello.ll": a file that contains the LLVM assembly in a human readable format
  * "hello.bc": a file that contains the corresponding LLVM bytecode

You can use either of these files to link the impala code with the C program using clang.

# 3. Language Syntax

## 3.1. Variables

Variables are declated with **let**, and are immutable by default. Mutables variables are declared with **let mut**. Impala has a type inference system, but the variable can be explicitly typed to resolve ambiguities.

    fn main() -> () {
        let x = 2;      // inferred type: int
        let y = 3u;     // inferred type: uint
        let mut z = x;  // inferred type: mut int
        let mut w: u32; // explicit type: u32

        z = 4;          // permitted: z is mutable
        w = 8u;         // permitted: w is mutable
        // Assignment to x or y is forbidden since they are immutable
    }

Built-in variables types are:
       
    Name   |                Type                      |   Size
  ---------|------------------------------------------|----------
     i8    | Signed integer                           | 1 bytes
     i16   | Signed integer                           | 2 bytes
     i32   | Signed integer                           | 4 bytes
     i64   | Signed integer                           | 8 bytes
     u8    | Unsigned integer                         | 1 bytes
     u16   | Unsigned integer                         | 2 bytes
     u32   | Unsigned integer                         | 4 bytes
     u64   | Unsigned integer                         | 8 bytes
     f32   | Floating point number (single precision) | 4 bytes
     f64   | Floating point number (double precision) | 8 bytes
     int   | Signed integer (alias for i32)           | 4 bytes
     uint  | Unsigned integer (alias for u32)         | 4 bytes
     float | Floating point number (alias for f32)    | 4 bytes
     bool  | Boolean value                            | 1 bit
     ()    | Unit type (void)                         | 0 byte

Constant literals use a suffix to distinguish their types: 3u is of type uint, whereas 5i8 is of type i8. Definite arrays have type [<element type> * size], and indefinite arrays have type [<element type>].

    fn some_arrays() -> () {
        let a = [1, 2, 3, 4]; // has type [int * 4]
        let b = [[1, 2, 3], [1, 2, 3], [1, 2, 3]]; // has type [[int * 3] * 3]
    }

## 3.2. Functions
    
Function declarations are introduced with the keyword **fn**. Declarations do not need to be global, you can declare a function inside another function.

    fn add_two(i: int) -> int {
        fn give_me_two(sure: bool) -> int {
            if sure {
                2
            } else {
                42
            }
        }
        i + give_me_two(true)
    }

Impala is a language based on expressions, hence the last expression of a block is the return value of that block. In the previous example, the function "add_two" returns "i + 2".

Anonymous functions (closures) can be declared with the **||** symbol. The arguments with their respective types must be mentioned between the **|**, and an arrow with the return type must follow.

    fn add_two(i: int) -> int {
        let give_me_two =
            |sure: bool| -> int
                if sure {
                    2
                } else {
                    42
                };
        i + give_me_two(true)
    }

You can also use the keyword **return** to exit from the function early with a given value. For example, the following code is valid Impala code:

    fn safe_division(i: int, j: int) -> int {
        if j == 0 {
            return(0)
        }
           
        i / j
    }

Since Impala has functional features, it is possible to pass functions around, as parameters or variables. See this example:

    fn safe_division2(i: int, j: int) -> int {
        let f = safe_division; // type of f is inferred: fn (int, int) -> int
        let g: fn (int, int) -> int = safe_division2; // explicit type annotation
        f(i, j)
    }

    fn apply_function(f: fn (int) -> int, i: int) -> int {
        f(i)
    }

> Impala also uses CPS (continuation-passing style) internally, and the previous example is actually syntactic sugar for:
>
>     fn safe_division(i: int, j: int, return: fn (int)) {
>         if j == 0 {
>             return(0)
>         }
>            
>         i / j
>     }
>
> That is _safe_division_ is a function that never returns and takes a function called _return_ with one integer parameter as last argument.

## 3.3. Structures

Records are present in Impala, and take the form of _structures_:

    struct Vector {
        x: float,
        y: float,
        z: float
    }

    fn x_axis_vector() -> Vector {
        let foo = Vector {
             x : 1.0f,
             y : 0.0f,
             z : 0.0f
        };
        let forty_two = Vector {
             x : 42.0f,
             y : 42.0f,
             z : 42.0f
        };
        
        foo
    }

The dot **.** operator is used to access to one member of a structure:

    fn add_vectors(a: Vector, b: Vector) -> Vector {
        Vector {
            x: a.x + b.x,
            y: a.y + b.y,
            z: a.z + b.z
        }
    }

## 3.4. Pointers

Impala also features pointers that can be used to interface Impala code with C/C++ or to dynamically allocate memory. In this context, the **&** operator is used in two different places: in a type declaration, where it defines a pointer type, and in an address-taking expression, where it takes the address of some variable. The __*__ operator plays the same role as in C: it dereferences the pointer.

    fn main() -> () {
        let mut x = 5; // variables have to be declared mutable if you want to take their address
        let p0 = &x;
        let mut p1 = &x;

        // p0 has only read access to the variable pointed
        let y = *p0;
        *p1 = 8;
    }

Memory allocation is controlled by the **~** operator, which allocates one element of the given type and initializes it with the given value:

    fn alloc_test() -> () {
        let mut x = ~5;                                      // x is of type mut ~int
        let mut y = ~Vector { x: 0.0f, y: 0.0f, z: 1.0f };   // y is of type mut ~Vector
        x = ~3;
        y.x = 1.0f;
    }

## 3.5. Control Structures

Various imperative control flow structures are available in Impala: **for**, **while**, **if**/**else**. Here are some examples of how to use them:

    fn sign(a: int) -> int {
        if a > 0 {
            1
        } else if a < 0 {
            -1
        } else {
            0
        }
    }

    fn log(a: int) -> int {
        let mut p = 1;
        let mut q = 0;

        while p < a {
            p *= 2;
            q += 1;
        }

        q
    }

Impala provides syntactic sugar for the **for** protocol. This allows to define custom iterating functions that can be used with the **for** construct: a user-defined iterating function which takes as last parameter the body of the for loop, can be expressed using the **for** construct. See this example:

    fn range(mut a: int, b: int, body: fn (int) -> ()) -> () {
        while a < b {
            body(a);
            a += 1;
        }
    }

    fn sum() -> int {
        let mut s = 0
        // this is syntactic sugar for:
        // range(0, 128, |i| {
        //     s += s * 2 + 1;
        // });
        for i in range(0, 128) {
            s += s * 2 + 1;
        }
        s
    }

## 3.6. Casts

Impala supports type conversions using the cast expression:

    // Converts an integer to a floating point value
    fn int_to_float(i: int) -> float {
        i as float 
    }

Converting from floating point to integer truncates the value. Conversions can also happen from definite to indefinite array types.