# Introduction To C Programming
Before you begin to write codes you should know what learning to program means

## Introduction to programming in general

<p>Learning to program means learning how to solve problems using code. Conceptually it is not very difficult to write a program that solves a problem that you can solve yourself. The skill you need to acquire is thinking very precisely about how you solve the problem and breaking it down into steps that are so simple that a computer can execute them. I encourage you to first solve a few instances of a problem by hand and think about what you did to find the solution.</p>
<p>To make good progress in your programming task, you need to test your work as early and as thoroughly as possible. Everybody makes mistakes while programming and finding mistakes in programs consume a very large part of a programmer’s workday.</p>
<p>The last important point is how you express your thoughts as code. In the same way that you can express the same argument in different ways in a normal English essay, you can express the same problem-solving method in different ways in code.</p>
<p>Don’t be afraid to Google for idiomatic ways of doing the things you’d like to do (after you tried doing them yourself!). Remember that you don’t write the program for the computer, you write it for other humans (maybe a future you!). Choose names that explain things, and add comments where these names don’t suffice.</p>

[C Programming Course Pledge](https://github.com/Rachamv/C-Programming-For-Beginner/blob/main/C%20Programming%20For%20Beginners%20(1).pdf)

### Get Start

To get started we need to download the IDE Code::Blocks
How to download, setup, and other related questions [on Code::Blocks click here](http://wiki.codeblocks.org/index.php?title=Main_Page) also you can read more about the [Code::Blocks user manual](http://www.codeblocks.org/docs/main_codeblocks_en.html)

<p>C is a powerful, general-purpose programming language originally developed to rewrite the UNIX operating system. Apart from that, modern web browsers like Google's Chrome and Firefox, database management systems like MySQL, and hundreds of other applications use C.</p>
<p>C. taught to many beginners as the first programming language. That's because learning C will help you understand how software and hardware interact with each other. This course is an excellent introduction to C 
 programming and also in the most interactive way possible. </p>

#### Facts about C.

* C was invented to write an operating system called UNIX.
* C is a successor of B language which was introduced around the early 1970s.
* The language was formalized in 1988 by the American National Standard Institute (ANSI).
* The UNIX OS was written in C.
* Today C is the most widely used and popular System Programming Language.
* Most of the state-of-the-art software has been implemented using C.
* C is a Structured language.
* It can be compiled on a variety of computer platforms.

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