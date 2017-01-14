A _program_ is a complex set of commands for a computer to follow. We create programs by writing these commands in a _programming language_. In FIRST Robotics we use a programming language called Java. You can learn to write Java code and to control our robot by reading and understanding the programming basics below.

Oracle, the company that owns and develops the Java programming language, also offers a thorough [tutorial on the Java language](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/index.html). The information below is simplified and covers just the basics you should know for FIRST Robotics.

### Functions
A _function_ is a series of commands for the computer to follow. There are many functions in a program. In Java, you can tell the computer to execute a function just by typing its name, like this:

    drive_forward();

This tells the computer to run the series of actions called `drive_forward`. Java comes with some functions built-in but you can also make your own.

You probably noticed some extra characters after the function name in the code above. Sometimes it is useful to give the computer more information about how to execute a function.

### Variables
A _variable_ is a place to store a value in a program. A variable in a program is like a variable in algebra–it is a letter or word that represents a number. Here are some examples of variables:

* `driveSpeed`
* `isDriving`
* `speedController10`

We _declare_ variables before we use them. When we declare a variable we're telling the computer "hey, I am going to start using the word _driveSpeed_ to refer to the value 0.5." A _declaration_ looks like:

    float driveSpeed = 0.5;

In this declaration we're defining a variable called `driveSpeed` and setting its value to `0.5`. Later on in our program we can change the value of `driveSpeed` like this:

    driveSpeed = 0.25;

You probably noticed the word `float` in the declaration earlier. This is called the variable's _type_. In Java there are many types, like:

* `int`: An integer number, like `-1`, `0`, or `256`.
* `float`: A rational number, like `-0.1`, `0.0`, or `256.123`.
* `boolean`: A boolean value, like `true` or `false`.
* `String`: A series of characters, like `hello world`, `abc123`, or `c0d3R!`.

### Conditionals
With functions and variables you can create a program that does the same thing every time it is run. But where is the fun in that?! Sometimes you may want your program to make a decision so that it does something different every time it runs. To create a program that can make decisions you can use _conditionals_.

Conditionals look like:

    if (condition) {
        // Drive forward
    } else {
        // Stop
    }

In this code there is a boolean variable named `condition`. If `condition`'s value is `true` then the robot executes the "drive forward" code in between the `{` and `}` braces. Otherwise, if its value is `false`, then it executes the "stop" code.

You can also use several _comparison operators_ in your conditionals:

    if (driveSpeed < 0.5) { ... }

In this example the code between the braces will only be executed if the value of `driveSpeed` is less than `0.5`.

The comparison operators are:

* `==`: Equal to
* `!=`: Not equal to
* `<`: Less than
* `<=`: Less than or equal to
* `>`: Greater than
* `>=`: Greater than or equal to

Lastly, you may want to test multiple conditions using boolean logic. You can use a conditional operator like this:

    if (isDriving && isTurning) { ... }

In this example the code between the braces will be executed if both `isDriving` and `isTurning` are both `true`. The conditional operators are:

* `&&`: Boolean AND
* `||`: Boolean OR

### Comments
Sometimes we put notes in our code to remind ourselves what the purpose of a function or variable is. We call these _comments_. There are two types of comments: single-line and multi-line comments.

A single-line comment begins with `//` and looks like:

    // Initial speed affects both drive motors
    float initialSpeed = 0.0;

A multi-line comment begins with `/*` and ends with `*/`. They often look like:

    /**
     * Compares two values. The returned value is -1 if
     * x is less than y, 0 if x is equal to y, and 1 if
     * x is greater than y.
     */
    public static int compare(int x, int y) { }

Remember that we write comments to ourselves and our teammates of something that is not readily apparent from the code. Focus first on writing clear code and then on adding comments to fill in the gaps.

Don't write code like this:

    // x represents the drive speed. Set it to 1.0.
    float x = 1.0;

This code has two problems. First, the variable `x` has a meaningless name, forcing us to put in a comment to explain what it represents. Second, the comment re-states what the code is doing. A programmer reading the code will already understand that the value is being set to `1.0` and does not need a redundant explanation.

Here is a better way to write the above code:

    // Initial value should be 0.0 so that the robot does not jump forward when it is turned on.
    float driveSpeed = 0.0;

In this example the variable is clearly named and the comment adds information that is not already stated in the code.