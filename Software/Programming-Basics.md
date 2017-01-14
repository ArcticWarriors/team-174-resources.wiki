A _program_ is a complex set of commands for a computer to follow. We create programs by writing these commands in a _programming language_. In FIRST Robotics we use a programming language called Java. You can learn to write Java code and to control our robot by reading and understanding the programming basics below.

### Functions
A _function_ is a series of commands for the computer to follow. There are many functions in a program. In Java, you can tell the computer to execute a function just by typing its name, like this:

> `drive_forward();`

This tells the computer to run the series of actions called `drive_forward`. Java comes with some functions built-in but you can also make your own.

You probably noticed some extra characters after the function name in the code above. Sometimes it is useful to give the computer more information about how to execute a function.

### Variables
A _variable_ is a place to store a value in a program. A variable in a program is like a variable in algebra–it is a letter or word that represents a number. Here are some examples of variables:

* `driveSpeed`
* `isDriving`
* `speedController10`

We _declare_ variables before we use them. When we declare a variable we're telling the computer "hey, I am going to start using the word _driveSpeed_ to refer to the value 0.5." A _declaration_ looks like:

> `float driveSpeed = 0.5;`

In this declaration we're defining a variable called `driveSpeed` and setting its value to `0.5`. Later on in our program we can change the value of `driveSpeed` like this:

> `driveSpeed = 0.25;`

You probably noticed the word `float` in the declaration earlier. This is called the variable's _type_. In Java there are many types, like:

* `int`: An integer number, like `-1`, `0`, or `256`.
* `float`: A rational number, like `-0.1`, `0.0`, or `256.123`.
* `boolean`: A boolean value, like `true` or `false`.
* `String`: A series of characters, like `hello world`, `abc123`, or `c0d3R!`.

### Conditionals

