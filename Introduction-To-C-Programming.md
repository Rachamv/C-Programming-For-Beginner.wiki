# Introduction To C Programming
---
## Objective:
<p>The first and foremost thing you need to know and understand is the nature of C Language! </p>
<p>You’re required to go through the fundamentals of the C Language, such as the origin of the language, its features & applications, how to compile and run a C program, etc. Furthermore, you need to create your first C program as well to get a better understanding of C programming. In this initial stage, you’re required to get familiar with the basics of the language as much as you can!</p>

* C Language Introduction
* Features of C Language
* Benefits of C over other languages
* Compilation of C program
* Hello World Program in C

Before you begin to write codes you should know what learning to program means

## Introduction to programming in general

<p>Learning to program means learning how to solve problems using code. Conceptually it is not very difficult to write a program that solves a problem you can solve yourself. The skill you need to acquire is thinking very precisely about how you solve the problem and breaking it down into steps that are so simple that a computer can execute them. I encourage you to first solve a few instances of a problem by hand and think about what you did to find the solution.</p>
<p>To make good progress in your programming task, you must test your work as early and thoroughly as possible. Everybody makes mistakes while programming and finding mistakes in programs consume a huge part of a programmer’s workday.</p>
<p>The last important point is how you express your thoughts as code. In the same way that you can express the same argument in different ways in a normal English essay, you can express the same problem-solving method in different ways in code.</p>
<p>Don’t be afraid to Google for idiomatic ways of doing the things you’d like to do (after you tried doing them yourself!). Remember that you don’t write the program for the computer, you write it for other humans (maybe a future you!).</p>

[C Programming Course Pledge](https://github.com/Rachamv/C-Programming-For-Beginner/blob/main/C%20Programming%20For%20Beginners%20(1).pdf)

### Get Start

To get started we need to download the IDE Code::Blocks
How to download, setup, and other related questions [on Code::Blocks click here](http://wiki.codeblocks.org/index.php?title=Main_Page) also you can read more about the [Code::Blocks user manual](http://www.codeblocks.org/docs/main_codeblocks_en.html)

<p>C is a powerful, general-purpose programming language originally developed to rewrite the UNIX operating system. Apart from that, modern web browsers like Google's Chrome and Firefox, database management systems like MySQL, and hundreds of other applications use C.</p>
<p>C. taught to many beginners as the first programming language. That's because learning C will help you understand how software and hardware interact with each other. This course is an excellent introduction to C 
 programming and also in the most interactive way possible. </p>

#### Facts about C.

* C was developed by Dennis Ritchie in the year 1972.
* C was invented to write an operating system called UNIX.
* C is a successor of B language which was introduced around the early 1970s.
* The language was formalized in 1988 by the American National Standard Institute (ANSI).
* The UNIX OS was written in C.
* Today C is the most widely used and popular System Programming Language.
* Most of the state-of-the-art software has been implemented using C.
* C is a Structured language.
* It can be compiled on a variety of computer platforms.

### Features of C Programming Language: 

* Procedural Language
* Fast and Efficient
* Modularity
* Statically Type
* General-Purpose Language
* Rich set of built-in Operators
* Libraries with rich Functions
* Low-Level Language
* Portability
* Easy to Extend

Let us see the features one by one: 
* [Procedural language](https://www.computerhope.com/jargon/p/proclang.htm): is a computer programming language that follows, in order, a set of commands. Examples of computer procedural languages are BASIC, C, FORTRAN, Java, and Pascal. The C program can contain more than one function to perform a specific task. 

* Fast and Efficient: Newer languages such as java and python provide more features than C programming language, but their performance rate suffers as a result of additional processing in these languages.
The C programming language, as a low-level language, allows programmers to directly manipulate computer hardware, whereas higher-level languages do not. That is one of the reasons why the C programming language is considered the best place to begin learning programming languages. Because statically typed languages are faster than dynamically typed languages, it is fast.

* When effectively built, modularity is a design in which programs are separated into modules that are interchangeable and independent subprograms. This is a notion of saving C programming language code in the form of libraries for future usage. C programming language can only achieve so much on its own; the majority of its power is contained by its libraries. C has its own library to tackle common problems, and we may call a certain function by utilizing a header file contained in its library.

* Statically Typed: The C programming language is statically typed. That is, the type of variable is verified at compilation but not at run time. This implies that every time a programmer types a program, they must specify the kind of variables used.

* General Purpose Language: From system programming to photo editing software, the C programming language is used in various applications. Some of the common applications where it’s used are as follows: 
Operating systems: Windows, Linux, iOS, Android, OXS
Databases: PostgreSQL, Oracle, MySQL, MS SQL Server, etc.

* Rich set of built-in Operators: It is a diversified language with a rich set of built-in operators which are used in writing complex or simplified C programs. 

* Libraries with rich Functions: Robust libraries and functions in C help even a beginner coder to code with ease. 
 

* Low-Level Language: As it is a low-level language so it has the combined form of both capabilities of assembly language and features of the high-level language. 
 

* Portability: C language is lavishly portable as programs that are written in C language can run and compile on any system with either no or small changes. 
 

* Easy to Extend: Programs written in C language can be extended means when a program is already written in it then some more features and operations can be added to it. 

## Benefits of C language over other programming languages
* C is a structured programming language that allows a complex program to be broken into simpler programs called functions. It also allows the free movement of data across these functions.

* Various features of C including direct access to machine-level hardware APIs, the presence of C compilers, deterministic resource use, and dynamic memory allocation make C language an optimum choice for scripting applications and drivers of embedded systems.

* C language is case-sensitive which means lowercase and uppercase letters are treated differently.

* C implements algorithms and data structures swiftly, facilitating faster computations in programs. This has enabled the use of C in applications requiring higher degrees of calculations like MATLAB and Mathematica.
Riding on these advantages, C became dominant and spread quickly from embedded microcontrollers to supercomputers.

* The C language has formed the basis for many languages including C++, C–, C#, Objective-C, C-shell, D, Java, JavaScript, Go, Rust, Limbo, PHP, Python, Perl, and many more other languages are there.

## Compilation of C program

Compilers are tools that turn source code into machine-readable code that computers can understand. Since C is a low-level language it requires a compiler to convert program into executable code that can be run on our machine.
If you are using an IDE like Code::Blocks, you can easily build and run your source code without worrying about compiling, the IDE do the works for you. But what if you want to compile from your terminal?.
Here are few steps we use on an Ubuntu machine with GCC compiler.
note for Window users you will need to first install GCC. To know more on how to set up the local GCC compiler [here is the  tutorial](https://www.scaler.com/topics/c/c-compiler-for-windows/).

We begin by writing a simple C program and save it as **nice.c**
This a basic program for adding two integers.

Then run the following command to compile it.

```
$ gcc -Wall Nice.c -o nice
```

* The -Wall option allows all compiler warning messages. This option is suggested for producing better code.

* The -o option specifies the name of the output file. If we do not use this option, an output file called a.out will be created.

Let see what happen throughout the compilation process.
A C program must go through four stages before it can be executed:

* Pre-processing
* Compilation
* Assembly
* Linking

By executing below command, We get the all intermediate files in the current directory along with the executable.
```
$gcc -Wall -save-temps nice.c –o nice
```
The following screenshot shows all generated intermediate files.
<img alt="list" width="50%" height="150" src="https://github.com/Rachamv/C-Programming-For-Beginner/blob/main/src/img/list.png" />

This is the initial step in which source code is transmitted. This stage includes the following:

Comment Removal 
Expansion of Macros
Expansion of the included files.
Conditional compilation
The preprocessed output is stored in the **nice.i**. Let’s see what’s inside nice.i: using $vim **nice.i**  
<img alt="list" width="50%" height="150" src="https://github.com/Rachamv/C-Programming-For-Beginner/blob/main/src/img/preprocessed.png" />

In the above output, source file is filled with lots and lots of info, but at the end our code is preserved. 

Analysis: 
printf contains now ("c") rather than add(" a, b ") that’s because macros have expanded.
Comments are stripped off.
```
#include <stdio.h> 
```
is missing instead we see lots of code. So header files has been expanded and included in our source file.
Compiling

The next step is to compile **nice.i** and produce an intermediate compiled output file called **nice.s**. This file is in assembly level instructions. Let’s see through this file using $vi **nice.s**  
The picture shows that it is in assembly language, which assembler can understand.
 <img alt="list" width="50%" height="150" src="https://github.com/Rachamv/C-Programming-For-Beginner/blob/main/src/img/assembly_lang.png" />

Assembly
In this phase the **nice.s** is taken as input and turned into **nice.o** by assembler. This file contain machine level instructions. At this phase, only existing code is converted into machine language, the function calls like printf() are not resolved. Let’s view this file using $vi **nice.o** 
Linking
<img alt="list" width="50%" height="150" src="https://github.com/Rachamv/C-Programming-For-Beginner/blob/main/src/img/Linker.png" />


This is the final phase in which all the linking of function calls with their definitions are done. Linker knows where all these functions are implemented. Linker does some extra work also, it adds some extra code to our program which is required when the program starts and ends. For example, there is a code which is required for setting up the environment like passing command line arguments.

This task can be easily verified by using $size nice.o and $size nice. Through these commands, we know that how output file increases from an object file to an executable file. This is because of the extra code that linker adds with our program. 
<img alt="list" width="50%" height="150" src="https://github.com/Rachamv/C-Programming-For-Beginner/blob/main/src/img/size.png" />

Note that GCC by default does dynamic linking, so printf() is dynamically linked in above program. more details on static and dynamic linkings.








## Your First C Program

Just to give you a little excitement about C programming, We will write a simple Hello, World! program.

```
#include <stdio.h>
 
int main() {
 
  printf("Hello, World!");
 
  return 0;
}
```
Don't worry about the code. For now, just write the code in your Code::Blocks and press the "Build and Run" button to run the code.

If you get **"Hello, World!"** as output, congratulations, you have successfully run your first program.

The code above shows the basic structure of a C program. Let's now explore this topic in brief.

### Basic Structure of a C Program

A C program needs many lines even for a simple program.
<p>If you feel intimidated by the program, DO NOT! Because there is good news; we don't have to remember everything. So what do we need to consider to get started? For now, remember that any C program we  write will follow this structure:</p>

```
#include <stdio.h> 

int main() {

  ...

 our code goes inside these curly braces.

  return 0;
}
```


REFERENCES & RESOURCES:
* [CodeBlocks Site](https://www.codeblocks.org)
* [ADRIANN](https://github.com/adrianN)