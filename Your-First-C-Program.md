## Your First C Program

Just to give you a little excitement about C programming, We will write a simple Hello, World! program.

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
Don't worry about the code. For now, just write the code in your Code::Blocks and press the "Build and Run" button to run the code.

If you get **"Hello, World!"** as output, congratulations, you have successfully run your first program.

The code above shows the basic structure of a C program. Let's now explore this topic in brief.

### Basic Structure of a C Program

A C program needs many lines even for a simple program.
<p>If you feel intimidated by the program, DO NOT! Because there is good news,  we don't have to remember everything. So what do we need to consider to get started? For now, remember that any C program we write will follow this structure:</p>

```
#include <stdio.h> 

int main() {

  ...

 our code goes inside these curly braces.

  return 0;
 ...
}
```