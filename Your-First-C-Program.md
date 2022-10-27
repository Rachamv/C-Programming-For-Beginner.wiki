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

![basic in c](https://github.com/Rachamv/C-Programming-For-Beginner/blob/main/src/img/C%20Programming%20For%20Beginners.jpg)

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
```
/**
*
*      This is a multi-line comment.
*
*/ 
// This is a single comment line.

```
A comment is used to display additional information about the program. A comment does not contain any programming logic as it is not read by the compiler. When a comment is encountered by a compiler, the compiler simply skips that line of code. Any line beginning with ‘//’ without quotes OR in between /*…*/ in C is a comment.
If the computer completely ignores comments, then why do we use them?
Well, the main purpose of using comments is to help other people reading the code understand it.

```
int main()
```
Every C program must have a main() function and this is the function where the execution of program begins, no matter where the function is located in the program.
```
{  }
```
The opening braces '{' indicates the beginning of the main function and the closing braces '}' indicates the ending of the main function. Everything between these two comprises the body of the main function and are called the blocks.

```
printf( );
```
This line tells the compiler to display the message on the screen. This is also called a statement line in C. Every statement is meant to perform some task. A semi-colon ';' is used to end a statement. Semi-colon character at the end of the statement is used to indicate that the statement is ending there.  The printf() function is used to print character stream of data on stdout console. Everything within **" "** is displayed to the output device.

```
return 0;
```
This statement is used to return a value from a function and indicates the finishing of a function. 

Indentation:
As you can see the printf and the return statement have been indented or moved to the right side. This is done to make the code more readable. In a program as Hello World, it does not seem to hold much relevance but as the program becomes more complex, it makes the code more readable and less error-prone. Therefore, one must always use indentations and comments to make the code more readable.

Next: [Variables, Data Types & Operators](https://github.com/Rachamv/C-Programming-For-Beginner/wiki/Variables,-Data-Types-&-Operators)

