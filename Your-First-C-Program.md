## Your First C Program

To begin, the "Hello World" program is the initial step in learning any programming language and one of the most basic programs you will learn. All that is required is to display the word "Hello World" on the screen. Let's have a look at the software and attempt to comprehend the terminology.

C program to print Hello World

```
#include <stdio.h>
/**
 * main-Entry point
 * Hello world program
 * Return: Always 0 (success).
 */
int main() {
 
  printf("Hello, World!");
 
  return 0;
}
```
Output:
```
Hello World
```
Don't worry about the code. For now, just write the code in your Code::Blocks and press the "Build and Run" button to run the code.

If you get **"Hello, World!"** as output, congratulations, you have successfully run your first program.

The code above shows the basic structure of a C program. Let's now explore this topic in brief.

### Basic Structure of a C Program

A C program needs many lines even for a simple program.
<p>If you feel intimidated by the program, DO NOT! Because there is good news,  we don't have to remember everything. So what do we need to consider to get started? For now, remember that any C program we write will follow this structure:</p>

```
#include <stdio.h> 
```
In C,  all lines that start with pound (#) sign are called directives. These statements are processed by preprocessor program invoked by the compiler. The #include directive tells the compiler to include a file and #include<stdio.h> tells the compiler to include the header file for Standard Input Output file which contains declarations of all the standard input/output library functions.

Let's take another example of comments in a program.

```
#include <stdio.h>
/**
 * main-Entry point
 * Hello world program
 * Return: Always 0 (success).
 */
 
int main() {
 
  printf("Hello World");  // print Hello World
 
  return 0;
}
```
Output
```
Hello World
```
Here, the program contains two comments:

/******/ Program to print Hello World
// print Hello World
If the computer completely ignores comments, then why do we use them?

Well, the main purpose of using comments is to help other people reading the code understand it.
