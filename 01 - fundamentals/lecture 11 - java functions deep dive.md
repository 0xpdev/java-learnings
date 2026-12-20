# lecture 11 - java functions deep dive

full title: Java Functions Deep Dive | Recursion | Method Overloading

- [ ] lecture cleared

section: [[fundamentals]] · index: [[java course index]]
previous: [[lecture 10 - How arrays work in java]] · next: [[lecture 12 - object oriented programming in java]]

## notes

### What is a function

A function is a block of code that performs a specific task.

It allows us to reuse code without writing the same instructions again and again.

A function executes when it is called.

### Why do we need functions

Functions help us divide a program into smaller, manageable parts.

They allow us to reuse code, avoid repetition, improve readability and make programs easier to maintain.

### function syntax

![[lecture 11 - java functions deep dive 2026-12-19 08.57.06.excalidraw]]

### Types of Functions

Functions can be divided into four types based on input and output.

#### 1. No Input and No Output

A function that does not take any input and does not return any value.

#### 2. Input but No Output

A function that takes input but does not return any value.

#### 3. No Input but Output

A function that does not take any input but returns a value.

#### 4. Input and Output Both

A function that takes input and returns a value.

### Function Overloading

Function overloading means defining multiple functions with the same name but different parameters.

Functions can be overloaded by changing the number, type or order of parameters.

It allows us to perform different tasks using the same function name.

#### Example

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```


### Chaining of function

![[lecture 11 - java functions deep dive 2026-12-20 17.53.38.excalidraw]]

### Scope of a Variable

Scope refers to the area of a program where a variable can be accessed or used.

A variable can only be accessed within the scope in which it is declared.

```java

public class Demo4 {

  

static String name = "Priyanshu"; // global scope

public static void main(String[] args){

  

// scope of a variable

  

int x = 4; // local scope

int y = 5;

  

System.out.println(x + " , " + y);

  

fun();

  
  

}

  

static void fun(){

int x = 5; // local scope

int y = 6;

System.out.println(x + " , " + y);

}

}

```



### Recursion

Recursion is a process in which a function calls itself to solve a problem.

A recursive function keeps calling itself until a stopping condition is reached.

![[lecture 11 - java functions deep dive 2026-12-20 18.27.54.excalidraw]]
### Base Case

A base case is the condition that stops a recursive function from calling itself again.

It prevents infinite recursion.

### Example

![[lecture 11 - java functions deep dive 2026-12-20 18.36.25.excalidraw]]

![[lecture 11 - java functions deep dive 2026-12-20 18.48.53.excalidraw]]