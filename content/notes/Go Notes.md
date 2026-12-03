Go Notes
--------

# Hello World
```
package main

import "fmt"

func main() {
	fmt.Println("Hello World!")
}
```

# Basic Variable
- bool: a boolean value, either 'true' or 'false'
- string: a sequence of characters
- int: a *signed* integer
- float64: a floating-point number
- byte: exactly what it sounds like: 8 bits of data

My Note: strings are declared using double quote, single quotes are for chars but there is no 'char' type (so far) 

# Declaring a Variable the Sad Way
```
var mySkillIssues int
mySkillIssues = 42
```

OR in a single line:
```
var mySkillIssues int = 42
```

Variables have default zero values:
 - int: 0
 - float64: 0.0
 - string: ""
 - bool: false

My Note: the Printf formatting [see 'Formatting Strings in Go'] %v => ANY %[prec]f => float64 %q => string
```
package main

import "fmt"

func main() {
	// initialize variables here
	var smsSendingLimit int
	var costPerSMS float64
	var hasPermission bool
	var username string
	fmt.Printf("%v %.2f %v %q\n", smsSendingLimit, costPerSMS, hasPermission, username)
}
```

# GOATed variable declaration:
```
mySkillIssues := 42
```

The *walrus operator*, `:=`, declares a new variable and assigns a value to it in one line. Go can infer that mySkillIssues is an int because of the 42 value. Yay type inference!

# When to Use the Walrus Operator
The `:=`, (walrus operator) should be used instead of var style declarations basically *anywhere possible*. The limitation is that `:=` CAN'T BE USED OUTSIDE OF A FUNCTION (in the global/package scope which we'll talk about later).

Note: Printf adds sapces when a list of variables is printed
```
package main

import "fmt"

func main() {
	messageStart := "Happy birthday! You are now" 
	age:= 21 
	messageEnd := "years old!"
	fmt.Println(messageStart, age, messageEnd)
}
```

# Same Line Declarations
You can declare multiple variables on the same line:

```
mileage, company := 80276, "Toyota"
```

# Comments
C-style comments. '//' for single line comments and /* ... */ for multiline ones

# Go Program Structure
We'll go over all of this later in more detail, but to sate your curiosity:
 - package `main` lets the Go compiler know that we want this code to compile and run as a standalone program, as opposed to being a library that's imported by other programs.
 - `import "fmt"` imports the fmt (formatting) package from the standard library. It allows us to use fmt.Println to print to the console.
 - `func main()` defines the main function, the entry point for a Go program.

# Type Sizes
Integers, uints, floats, and complex numbers all have type sizes.

Signed integers (no decimal)
	`int  int8  int16  int32  int64`

Unsigned integers (non-negative numbers/no decimal)
	`uint uint8 uint16 uint32 uint64 uintptr`

Signed decimal numbers
	`float32 float64`

Complex numbers (a complex number has a real and imaginary part)
	`complex64 complex128`

# What's the Deal With the Sizes?
The size (8, 16, 32, 64, 128, etc.) represents how many bits in memory will be used to store the variable. The "default" int and uint types refer to their respective 32 or 64-bit sizes depending on the environment of the user.

The "standard" sizes that should be used unless you have a specific performance need (e.g. using less memory) are:
 - int
 - uint
 - float64
 - complex128

# Converting Between Types
Some types can be easily converted like this:
```
temperatureFloat := 88.26
temperatureInt := int64(temperatureFloat)
```

Casting a float to an integer in this way truncates the floating point portion.

# Which Type Should I Use?
With so many types for what is essentially just a number, developers coming from languages that only have one kind of Number type (like JavaScript) may find the choices daunting.

# Prefer “Default” Types
A problem arises when we have a uint16, and the function we are trying to pass it into takes an int. We're forced to write code riddled with type conversions like:
```
var myAge uint16 = 25
myAgeInt := int(myAge)
```

This style of code can be slow and annoying to read. When Go developers stray from the “default” type for any given type family, the code can get messy quickly. Unless you have a good performance related reason, you'll typically just want to use the "default" types:
 - `bool`
 - `string`
 - `int`
 - `uint`
 - `byte` [ alias for uint8 ]
 - `rune` [ alias for int32, represents a Unicode code point ]
 - `float64`
 - `complex128`
# When Should I Use a More Specific Type?
When you're super concerned about performance and memory usage.
That’s about it. The only reason to deviate from the defaults is to squeeze out every last bit of performance when you are writing an application that is resource-constrained. (Or, in the special case of uint64, you need an absurd range of unsigned integers).

You can read more on this subject [here ](https://blog.boot.dev/golang/default-native-types-golang/) if you'd like, but it's not required.

# Concatenating Strings
Two strings can be concatenated with the `+` operator. But the compiler will not allow you to concatenate a string variable with an int or a float64.

# Does Go have a runtime? [src: https://go.dev/doc/faq#runtime ]
Go has an extensive runtime library, often just called the runtime, that is part of every Go program. This library implements garbage collection, concurrency, stack management, and other critical features of the Go language. Although it is more central to the language, Go’s runtime is analogous to libc, the C library.

It is important to understand, however, that Go’s runtime does not include a virtual machine, such as is provided by the Java runtime. Go programs are compiled ahead of time to native machine code (or JavaScript or WebAssembly, for some variant implementations). Thus, although the term is often used to describe the virtual environment in which a program runs, in Go the word “runtime” is just the name given to the library providing critical language services.

# Constants
Constants are declared with the `const` keyword. They CAN'T USE the `:=` short declaration syntax.
```
const pi = 3.14159
```

Constants can be primitive types like strings, integers, booleans and floats. They CANNOT BE MORE COMPLEX TYPES like slices, maps and structs, which are types we will explain later.

# Computed Constants
Constants must be known at compile time. They are usually declared with a static value:
```
const myInt = 15
```
However, constants can be computed as long as the computation can happen at compile time. For example, this is valid:
```
const firstName = "Lane"
const lastName = "Wagner"
const fullName = firstName + " " + lastName
```

That said, you cannot declare a constant that can only be computed at run-time like you can in JavaScript. This breaks:
```
// the current time can only be known when the program is running
const currentTime = time.Now()
```

# Formatting Strings in Go
Go follows the `printf` tradition from the C language. In my opinion, string formatting/interpolation in Go is less elegant than Python's f-strings, unfortunately.
The following "formatting verbs" work with the formatting functions below:
	- `fmt.Printf()` [https://pkg.go.dev/fmt#Printf] - Prints a formatted string to standard out.
	- `fmt.Sprintf()` [https://pkg.go.dev/fmt#Sprintf] - Returns the formatted string

# Default Representation
The `%v` variant prints ANY VALUE IN A DEFAULT FORMAT. It can be used as a catchall.
```
s := fmt.Sprintf("I am %v years old", 10) // I am 10 years old
s := fmt.Sprintf("I am %v years old", "way too many") // I am way too many years old
```

If you want to print in a more specific way, you can use the following formatting verbs:
 - String
   ```
   s := fmt.Sprintf("I am %s years old", "way too many") // I am way too many years old
   ```
 - Integer
   ```
   s := fmt.Sprintf("I am %d years old", 10) // I am 10 years old
   ```
 - Float
   ```
   s := fmt.Sprintf("I am %f years old", 10.523) // I am 10.523000 years old
   // The ".2" rounds the number to 2 decimal places
   s := fmt.Sprintf("I am %.2f years old", 10.523) // I am 10.52 years old
   ```

If you're interested in all the formatting options, you can look at the `fmt` package's [docs ](https://pkg.go.dev/fmt#hdr-Printing).

My Note: there is also a `%q` 'formatting verb' for strings, according to the `fmt` package docs:
```
%s	the uninterpreted bytes of the string or slice
%q	a double-quoted string safely escaped with Go syntax
	a single-quoted character literal safely escaped with Go syntax.
```
Examples:
```
fmt.Printf("ciao %s%s","amico","\n") // returns: 'ciao amico[newline]'
fmt.Printf("ciao %s%q","amico","\n") // returns: 'ciao amico"\n"'
fmt.Printf("ciao %s%s","amico",'\n') // returns: ciao amico%!s(int32=10)
fmt.Printf("ciao %s%q","amico",'\n') // returns: ciao amico'\n'
```

Interesting formats:
```
%v	the value in a default format
	when printing structs, the plus flag (%+v) adds field names
%#v	a Go-syntax representation of the value
	(floating-point infinities and NaNs print as ±Inf and NaN)
%T	a Go-syntax representation of the type of the value

Boolean:
%t	the word true or false

For compound objects, the elements are printed using these rules, recursively, laid out like this:
struct:             {field0 field1 ...}
array, slice:       [elem0 elem1 ...]
maps:               map[key1:value1 key2:value2 ...]
pointer to above:   &{}, &[], &map[]

func Errorf
	`func Errorf(format string, a ...any) error`
Errorf formats according to a format specifier and returns the string as a value that satisfies error.

If the format specifier includes a %w verb with an error operand, the returned error will implement an Unwrap method returning the operand. If there is more than one %w verb, the returned error will implement an Unwrap method returning a []error containing all the %w operands in the order they appear in the arguments. It is invalid to supply the %w verb with an operand that does not implement the error interface. The %w verb is otherwise a synonym for %v.
```

# Runes and String Encoding
In many programming languages (cough, C, cough), a "character" is a single byte. Using ASCII encoding, the standard for the C programming language, we can represent 128 characters with 7 bits. This is enough for the English alphabet, numbers, and some special characters.

In Go, strings are just sequences of bytes: they can hold arbitrary data. However, Go also has a special type, `rune` [see: https://go.dev/blog/strings], which is an alias for `int32`. This means that a rune is a 32-bit integer, which is large enough to hold any Unicode code point.
When you're working with strings, you need to be aware of the encoding (bytes -> representation). *Go uses UTF-8 encoding*, which is a variable-length encoding.
There are 2 main takeaways:
 - When you need to work with individual characters in a string, you should use the `rune` type. It breaks strings up into their individual characters, which can be more than one byte long.
 - We can include a wide variety of Unicode characters in our strings, such as emojis and Chinese characters, and Go will handle them just fine.
Example showing how a single character is encodend in multiple bytes:
```
package main
// multiple imports are specified in a sort-of-tuple fashion
import (
	"fmt"
	"unicode/utf8"
)

func main() {
	const name = "🐻" //"boots"
	fmt.Printf("constant 'name' byte length: %d\n", len(name)) // return "constant 'name' byte length: 4"
	fmt.Printf("constant 'name' rune length: %d\n", utf8.RuneCountInString(name)) // return "constant 'name' rune length: 1"
	fmt.Println("=====================================")
	fmt.Printf("Hi %s, so good to have you back in the arcanum\n", name)
}
```

My note: to specify a `rune` value use single quotes `'` as in:
```
arune := '🐻'
const aruneConst rune = '🐻'
var arune runeVar = '🐻'
```
to print it use the `%q` formatting verb but be careful that it gets encapsulated in single quotes e.g.:
```
fmt.Printf("ciao %q \n",arune) // returns: "ciao '🐻'"
```

# Conditionals
`if` statements in Go do not use parentheses around the condition:
```
if height > 4 {
    fmt.Println("You are tall enough!")
}
```

`else if` and `else` are supported as you might expect:
```
if height > 6 {
    fmt.Println("You are super tall!")
} else if height > 4 {
    fmt.Println("You are tall enough!")
} else {
    fmt.Println("You are not tall enough!")
}
```
IMPORTANT! 
Unlike other languages, YOU MUST PUT THE OPENING BRACE ON THE SAME LINE as the condition and not on a new line.

# The Initial Statement of an If Block
An `if` conditional can have an "initial" statement. The variable(s) created in the initial statement are only defined within the scope of the if body.
```
if INITIAL_STATEMENT; CONDITION {
}
```

It has two valuable purposes:
 - It's a bit shorter. 
 - It limits the scope of the initialized variable(s) to the if block
For example, instead of writing:
```
length := getLength(email)
if length < 1 {
    fmt.Println("Email is invalid")
}
```
We can do:
```
if length := getLength(email); length < 1 {
    fmt.Println("Email is invalid")
}
```
In the example above, length isn't available in the parent scope, which is nice because we don't need it there - we won't accidentally use it elsewhere in the function.

My Note: to initialise multiple values in the INITIAL_STATEMENT use compound initializers e.g.:
```
if x,y := 1,2; x==j && y==k { .... }
```

# Switch
Switch statements are a way to compare a value against multiple options. They are similar to if-else statements but are more concise and readable when the number of options is more than 2.
```
func getCreator(os string) string {
    var creator string
    switch os {
    case "linux":
        creator = "Linus Torvalds"
    case "windows":
        creator = "Bill Gates"
    case "mac":
        creator = "A Steve"
    default:
        creator = "Unknown"
    }
    return creator
}
```
NOTICE that in Go, the `break` statement IS NOT REQUIRED at the end of a case TO STOP it from falling through to the next case. The `break` STATEMENT IS IMPLICIT IN GO.
If you do want a case TO FALL THROUGH TO THE NEXT CASE, you can USE the `fallthrough` keyword.
```
func getCreator(os string) string {
    var creator string
    switch os {
    case "linux":
        creator = "Linus Torvalds"
    case "windows":
        creator = "Bill Gates"

    // all three of these cases will set creator to "A Steve"
    case "macOS":
        fallthrough
    case "Mac OS X":
        fallthrough
    case "mac":
        creator = "A Steve"

    default:
        creator = "Unknown"
    }
    return creator
}
```
The `default` case does what you'd expect: it's the case that runs if none of the other cases match.

# Functions
Functions in Go can take zero or more arguments.
To make code easier to read, the VARIABLE TYPE COMES AFTER THE VARIABLE NAME.
For example, the following function:
```
func sub(x int, y int) int {
    return x-y
}
```
Accepts two integer parameters and returns another integer. Here, `func sub(x int, y int) int` is known as the "function signature".
When multiple arguments are of the same type, and are next to each other in the function signature, the type only needs to be declared after the last argument. Here are some examples:
```
func addToDatabase(hp, damage int) {
  // ...
}

func addToDatabase(hp, damage int, name string) {
  // ?
}

func addToDatabase(hp, damage int, name string, level int) {
  // ?
}
```

# Declaration Syntax
Developers often wonder why the declaration syntax in Go is different from the tradition established in the C family of languages.
The C language describes types with an expression including the name to be declared, and states what type that expression will have.
The code `int y;` declares y as an int. In general, the type goes on the left and the expression on the right. Interestingly, the creators of the Go language agreed that the C-style of declaring types in signatures gets confusing really fast - take a look at this nightmare.
```
int (*fp)(int (*ff)(int x, int y), int b)
```

Go's declarations are clear, you just read them left to right, just like you would in English.
```
x int
p *int
a [3]int
```
It's nice for more complex signatures, it makes them easier to read.
```
f func(func(int,int) int, int) int
```
The following post on the Go blog is a great resource for further reading on declaration syntax.

# Passing Variables by Value
Variables in Go are passed by value (except for a few data types we haven't covered yet). "Pass by value" means that when a variable is passed into a function, that function receives a copy of the variable. The function is unable to mutate the caller's original data.
```
func main() {
    x := 5
    increment(x)

    fmt.Println(x)
    // still prints 5,
    // because the increment function
    // received a copy of x
}

func increment(x int) {
    x++
}
```

# Ignoring Return Values
A function can return a value that the caller doesn't care about. We can explicitly ignore variables by using an underscore, or more precisely, the blank identifier `_` [see: https://go.dev/doc/effective_go#blank].
For example:
```
func getPoint() (x int, y int) {
    return 3, 4
}
// ignore y value
x, _ := getPoint()
```

Even though `getPoint()` returns two values, we can capture the first one and ignore the second. In Go, the blank identifier isn't just a convention; it's a real language feature that completely discards the value.

Why Might You Ignore a Return Value?
Maybe a function called getCircle returns the center point and the radius, but you only need the radius for your calculation. In that case, you can ignore the center point variable. The Go compiler will return an error if you have any unused variable declarations in your code, so you need to ignore anything you don't intend to use.

# Named Return Values
Return values may be given names, and if they are, then they are treated the same as if they were new variables defined at the top of the function. Named return values are best thought of as a way to document the purpose of the returned values.
According to the tour of [go ](https://tour.golang.org/):
"""
A return statement without arguments returns the named return values. This is known as a "naked" return. Naked return statements should be used only in short functions. They can harm readability in longer functions.
"""

Use naked returns if it's obvious what the purpose of the returned values is. Otherwise, use named returns for clarity.
```
func getCoords() (x, y int) {
	// x and y are initialized with zero values
	return // automatically returns x and y
}
```

Is the same as:
```
func getCoords() (int, int) {
	var x int
	var y int
	return x, y
}
```

In the first example, x and y are the return values. At the end of the function, we could simply write return to return the values of those two variables, rather than writing return x,y.

# The Benefits of Named Returns
Named return parameters are great for documenting a function. We know what the function is returning directly from its signature, no need for a comment.
Named return parameters are particularly important in longer functions with many return values.
```
func calculator(a, b int) (mul, div int, err error) {
    if b == 0 {
      return 0, 0, errors.New("can't divide by zero")
    }
    mul = a * b
    div = a / b
    return mul, div, nil
}
```
Which is easier to understand than:
```
func calculator(a, b int) (int, int, error) {
    if b == 0 {
      return 0, 0, errors.New("can't divide by zero")
    }
    mul := a * b
    div := a / b
    return mul, div, nil
}
```
We know the meaning of each return value just by looking at the function signature: `func calculator(a, b int) (mul, div int, err error)`
Note: `nil` is the zero value of an error. More on this later.

If there are multiple return statements in a function, you don't need to write all the return values each time, though you probably should. When you choose to omit return values, it's called a naked return. Naked returns should only be used in short and simple functions.

# Explicit Returns
Even though a function has named return values, we can still explicitly return values if we want to.
```
func getCoords() (x, y int) {
	return x, y // this is explicit
}
```
Using this explicit pattern we can even overwrite the return values:
```
func getCoords() (x, y int) {
    return 5, 6 // this is explicit, x and y are NOT returned
}
```
Otherwise, if we want to return the values defined in the function signature we can just use a naked return (blank return):
```
func getCoords() (x, y int) {
    return // implicitly returns x and y
}
```

# Early Returns
Go supports the ability to return early from a function. This is a powerful feature that can clean up code, especially when used as guard clauses.

Guard Clauses leverage the ability to return early from a function (or continue through a loop) to make nested conditionals one-dimensional. Instead of using if/else chains, we just return early from the function at the end of each conditional block.
```
func divide(dividend, divisor int) (int, error) {
	if divisor == 0 {
		return 0, errors.New("can't divide by zero")
	}
	return dividend/divisor, nil
}
```

Error handling in Go naturally encourages developers to make use of guard clauses. When I started writing more JavaScript, I was disappointed to see how many nested conditionals existed in the code I was working on. Let’s take a look at an exaggerated example of nested conditional logic:
```
func getInsuranceAmount(status insuranceStatus) int {
  amount := 0
  if !status.hasInsurance(){
    amount = 1
  } else {
    if status.isTotaled(){
      amount = 10000
    } else {
      if status.isDented(){
        amount = 160
        if status.isBigDent(){
          amount = 270
        }
      } else {
        amount = 0
      }
    }
  }
  return amount
}
```
This could be written with guard clauses instead:
```
func getInsuranceAmount(status insuranceStatus) int {
  if !status.hasInsurance(){
    return 1
  }
  if status.isTotaled(){
    return 10000
  }
  if !status.isDented(){
    return 0
  }
  if status.isBigDent(){
    return 270
  }
  return 160
}
```
The example above is much easier to read and understand. When writing code, it’s important to try to reduce the cognitive load on the reader by reducing the number of entities they need to think about at any given time. In the first example, if the developer is trying to figure out when 270 is returned, they need to think about each branch in the logic tree and try to remember which cases matter and which cases don't. With the one-dimensional structure offered by guard clauses, it’s as simple as stepping through each case in order.

# Functions As Values
Go supports first-class and higher-order functions, which are just fancy ways of saying "functions as values". Functions are just another type -- like ints and strings and bools.
Let's assume we have two simple functions:
```
func add(x, y int) int {
	return x + y
}

func mul(x, y int) int {
	return x * y
}
```
We can create a new aggregate function that accepts a function as its 4th argument:
```
func aggregate(a, b, c int, arithmetic func(int, int) int) int {
  firstResult := arithmetic(a, b)
  secondResult := arithmetic(firstResult, c)
  return secondResult
}
```
It calls the given arithmetic function (which could be add or mul, or any other function that accepts two ints and returns an int) and applies it to three inputs instead of two. It can be used like this:
```
func main() {
	sum := aggregate(2, 3, 4, add)
	// sum is 9
	product := aggregate(2, 3, 4, mul)
	// product is 24
}
```

# Anonymous Functions
Anonymous functions are true to form in that they have no name. They're useful when defining a function that will only be used once or to create a quick closure.
Let's say we have a function conversions that accepts another function, converter as input:
```
func conversions(converter func(int) int, x, y, z int) (int, int, int) {
	convertedX := converter(x)
	convertedY := converter(y)
	convertedZ := converter(z)
	return convertedX, convertedY, convertedZ
}
```
We could define a function normally and then pass it in by name... but it's usually easier to just define it anonymously:
```
func double(a int) int {
    return a + a
}

func main() {
    // using a named function
	newX, newY, newZ := conversions(double, 1, 2, 3)
	// newX is 2, newY is 4, newZ is 6

    // using an anonymous function
	newX, newY, newZ = conversions(func(a int) int {
	    return a + a
	}, 1, 2, 3)
	// newX is 2, newY is 4, newZ is 6
}
```

# Defer
The `defer` keyword is a fairly unique feature of Go. It allows a function to be executed automatically just before its enclosing function returns. The deferred call's arguments are evaluated immediately, but the function call is not executed until the surrounding function returns.

Deferred functions are typically used to clean up resources that are no longer being used. Often to close database connections, file handlers and the like.
For example:
```
func GetUsername(dstName, srcName string) (username string, err error) {
	// Open a connection to a database
	conn, _ := db.Open(srcName)

	// Close the connection *anywhere* the GetUsername function returns
	defer conn.Close()

	username, err = db.FetchUser()
	if err != nil {
		// The defer statement is auto-executed if we return here
		return "", err
	}
	// The defer statement is auto-executed if we return here
	return username, nil
}
```
In the above example, the `conn.Close()` function is not called here:
```
defer conn.Close()
```
It's called here:
```
return "", err
```
or here:
```
return username, nil
```
Depending on whether the FetchUser function errored. (We'll cover errors later).
`Defer` is a great way to make sure that something happens before a function exits, even if there are multiple return statements, a common occurrence in Go.

# Block Scope
Unlike Python, Go is not function-scoped, it's block-[scoped ](see:https://go.dev/ref/spec#Declarations_and_scope). Variables declared inside a block are only accessible within that block (and its nested blocks). There's also the package scope. We'll talk about packages later, but for now, you can think of it as the outermost, nearly global scope.
```
package main

// scoped to the entire "main" package (basically global)
var age = 19

func sendEmail() {
    // scoped to the "sendEmail" function
    name := "Jon Snow"

    for i := 0; i < 5; i++ {
        // scoped to the "for" body
        email := "snow@winterfell.net"
    }
}
```
Blocks are defined by curly braces {}. New blocks are created for:
 - Functions
 - Loops
 - If statements
 - Switch statements
 - Select statements
 - Explicit blocks
It's a bit unusual, but occasionally you'll see a plain old explicit block. It exists for no other reason than to create a new scope.
```
package main

import fmt

func main() {
    {
        age := 19
        // this is okay
        fmt.Println(age)
    }

    // this is not okay
    // the age variable is out of scope
    fmt.Println(age)
}
```

# Closures
A closure is a function that references variables from outside its own function body. The function may access and assign to the referenced variables.
In this example, the `concatter()` function returns a function that has reference to an enclosed doc value. Each successive call to `harryPotterAggregator` mutates that same doc variable.
```
func concatter() func(string) string {
	doc := ""
	return func(word string) string {
		doc += word + " "
		return doc
	}
}

func main() {
	harryPotterAggregator := concatter()
	harryPotterAggregator("Mr.")
	harryPotterAggregator("and")
	harryPotterAggregator("Mrs.")
	harryPotterAggregator("Dursley")
	harryPotterAggregator("of")
	harryPotterAggregator("number")
	harryPotterAggregator("four,")
	harryPotterAggregator("Privet")

	fmt.Println(harryPotterAggregator("Drive"))
	// Mr. and Mrs. Dursley of number four, Privet Drive
}
```

# Currying
Function currying is a concept from functional programming and involves partial application of functions. It allows a function with multiple arguments to be transformed into a sequence of functions, each taking a single argument. Let's simulate this behavior. For example:
```
func main() {
  squareFunc := selfMath(multiply)
  doubleFunc := selfMath(add)

  fmt.Println(squareFunc(5))
  // prints 25

  fmt.Println(doubleFunc(5))
  // prints 10
}

func multiply(x, y int) int {
  return x * y
}

func add(x, y int) int {
  return x + y
}

func selfMath(mathFunc func(int, int) int) func (int) int {
  return func(x int) int {
    return mathFunc(x, x)
  }
}
```
In the example above, the selfMath function takes in a function as its parameter and returns a function that itself returns the value of running that input function on its parameter.

# Structs in Go
We use structs in Go to represent structured data. It's often convenient to group different types of variables together. For example, if we want to represent a car we could do the following:
```
type car struct {
	brand      string
	model      string
	doors      int
	mileage    int
}
```
This creates a new struct type called `car`. All cars have a brand, model, doors and mileage. Structs in Go are often used to represent data that you might use a dictionary or object for in other languages.

My Note: when initialising struct's values all the field's initialisations must be comma terminated (',') even the last one e.g.:
```
myCar := {
	brand:      "a brand",
	model:      "a model",
	doors:      2,
	mileage: 	1,
}
```

# Nested Structs in Go
Structs can be nested to represent more complex entities:
```
type car struct {
  brand string
  model string
  doors int
  mileage int
  frontWheel wheel
  backWheel wheel
}

type wheel struct {
  radius int
  material string
}
```
The fields of a struct can be accessed using the dot `.` operator.
```
myCar := car{}
myCar.frontWheel.radius = 5
```

# Anonymous Structs in Go
An anonymous struct is just like a normal struct, but it is defined without a name and therefore cannot be referenced elsewhere in the code. To create an anonymous struct, just instantiate the instance immediately using a second pair of brackets after declaring the type:

```
myCar := struct {
  brand string
  model string
} {
  brand: "Toyota",
  model: "Camry",
}
```
You can even nest anonymous structs as fields within other structs:
```
type car struct {
  brand string
  model string
  doors int
  mileage int
  // wheel is a field containing an anonymous struct
  wheel struct {
    radius int
    material string
  }
}

var myCar = car{
  brand:   "Rezvani",
  model:   "Vengeance",
  doors:   4,
  mileage: 35000,
  wheel: struct {
    radius   int
    material string
  }{
    radius:   35,
    material: "alloy",
  },
}
```

In general, prefer named structs. Named structs make it easier to read and understand your code, and they have the nice side-effect of being reusable. I sometimes use anonymous structs when I know I won't ever need to use a struct again. For example, sometimes I'll use one to create the shape of some JSON data in HTTP handlers.
If a struct is only meant to be used once, then it makes sense to declare it in such a way that developers down the road won't be tempted to accidentally use it again.
You can read more about anonymous structs [here ](https://blog.boot.dev/golang/anonymous-structs-golang) if you're curious.

# Embedded Structs
Go is not an object-oriented language. However, embedded structs provide a kind of data-only inheritance that can be useful at times. Keep in mind, Go doesn't support classes or inheritance in the complete sense, but embedded structs are a way to elevate and share fields between struct definitions.
```
type car struct {
  brand string
  model string
}

type truck struct {
  // "car" is embedded, so the definition of a
  // "truck" now also additionally contains all
  // of the fields of the car struct
  car
  bedSize int
}
```

# Embedded vs. Nested
Unlike nested structs, an embedded struct's fields are accessed at the top level like normal fields.
Like nested structs, you assign the promoted fields with the embedded struct in a composite literal.
```
lanesTruck := truck{
  bedSize: 10,
  car: car{
    brand: "Toyota",
    model: "Tundra",
  },
}

fmt.Println(lanesTruck.brand) // Toyota
fmt.Println(lanesTruck.model) // Tundra
```
In the example above you can see that both brand and model are accessible from the top-level, while the nested equivalent to this object would require you to access these fields via a nested car struct: `lanesTruck.car.brand` or `lanesTruck.car.model`.

# Struct Methods in Go
While Go is not object-oriented, it does support methods that can be defined on structs. Methods are just functions that have a receiver. A receiver is a special parameter that syntactically goes before the name of the function.

```
type rect struct {
  width int
  height int
}

// area has a receiver of (r rect)
// rect is the struct
// r is the placeholder
func (r rect) area() int {
  return r.width * r.height
}

var r = rect{
  width: 5,
  height: 10,
}
fmt.Println(r.area()) // prints 50
```
A receiver is just a special kind of function parameter. In the example above, the `r` in `(r rect)` could just as easily have been rec or even x, y or z. By convention, Go code will often use the first letter of the struct's name.

Receivers are important because they will allow us to define interfaces that our structs (and other types) can implement.

# Memory Layout
In Go, structs sit in memory in a contiguous block, with fields placed one after another as defined in the struct. For example this struct:
```
type stats struct {
	Reach    uint16
	NumPosts uint8
	NumLikes uint8
}
```
Looks like this in memory:
```
Reach (2 bytes) | NumPosts (1 byte) | NumLikes (1 byte)
```

The order of fields in a struct can have a big impact on memory usage. This is the same struct as above, but poorly designed:
```
type stats struct {
	NumPosts uint8
	Reach    uint16
	NumLikes uint8
}
```
It looks like this in memory:
```
NumPosts (1 byte) | padding (wasted space, 1 byte) | Reach (2 bytes) |  NumLikes (1 byte) | padding (wasted space, 1 byte)
```

Notice that Go has "aligned" the fields, meaning that it has added some padding (wasted space) to make up for the size difference between the uint16 and uint8 types. It's done for execution speed, but it can lead to increased memory usage.

Should I Panic? To be honest, you should not stress about memory [layout ](https://go101.org/article/memory-layout.html). However, if you have a specific reason to be concerned about memory usage, aligning the fields by size (largest to smallest) can help. You can also use the `reflect` package [see https://pkg.go.dev/reflect] to debug the memory layout of a struct:
```
typ := reflect.TypeOf(stats{})
fmt.Printf("Struct is %d bytes\n", typ.Size())
```
I once had a server in production that held a lot of structs in memory. Like hundreds of thousands in a list. When I re-ordered the fields in the struct, the memory usage of the program dropped by over 2 gigabytes! It was a huge performance win.

# Empty Struct
Empty structs are used in Go as a unary value.
```
// anonymous empty struct type
empty := struct{}{}

// named empty struct type
type emptyStruct struct{}
empty := emptyStruct{}
```
The cool thing about empty structs is that they're the smallest possible type in Go: they take up zero bytes of memory. They are used often, mostly with maps and channels.

# Interfaces in Go
[Interfaces ](https://go.dev/tour/methods/9) allow you to focus on what a type does rather than how it's built. They can help you write more flexible and reusable code by defining behaviors (like methods) that different types can share. This makes it easy to swap out or update parts of your code without changing everything else.
Interfaces are just collections of method signatures. A type "implements" an interface if it has methods that match the interface's method signatures. In the following example, a "shape" must be able to return its area and perimeter. Both `rect` and `circle` fulfill the interface.

```
type shape interface {
  area() float64
  perimeter() float64
}

type rect struct {
    width, height float64
}
func (r rect) area() float64 {
    return r.width * r.height
}
func (r rect) perimeter() float64 {
    return 2*r.width + 2*r.height
}

type circle struct {
    radius float64
}
func (c circle) area() float64 {
    return math.Pi * c.radius * c.radius
}
func (c circle) perimeter() float64 {
    return 2 * math.Pi * c.radius
}
```
When a type implements an interface, it can then be used as that interface type.
```
func printShapeData(s shape) {
	fmt.Printf("Area: %v - Perimeter: %v\n", s.area(), s.perimeter())
}
```
Because we say the input is of type shape, we know that any argument must implement the `.area()` and `.perimeter()` methods. As an example, because the empty interface doesn't require a type to have any methods at all, every type automatically implements the empty [interface ](https://go.dev/tour/methods/14), written as:
```
interface{}
```

# Interface Implementation
Interfaces are implemented implicitly. A type never declares that it implements a given interface. If an interface exists and a type has the proper methods defined, then the type automatically fulfills that interface.

Note:
A quick way of checking whether a struct implements an interface is to declare a function that takes an interface as an argument. If the function can take the struct as an argument, then the struct implements the interface.

# Interfaces Are Implemented Implicitly

A type implements an interface by implementing its methods. Unlike in many other languages, there is no explicit declaration of intent, there is no "implements" keyword.
Implicit interfaces decouple the definition of an interface from its implementation. You may add methods to a type and in the process be unknowingly implementing various interfaces, and that's okay.

# Multiple Interfaces
A type can implement any number of interfaces in Go. For example, the empty interface, interface{}, is always implemented by every type because it has no requirements.

# Name Your Interface Parameters
Consider the following interface:
```
type Copier interface {
  Copy(string, string) int
}
```
This is a valid interface, but based on the code alone, can you deduce what kinds of strings you should pass into the `Copy` function? We know the function signature expects 2 string types, but what are they? Filenames? URLs? Raw string data? For that matter, what the heck is that `int` that's being returned? Let's add some named parameters and return data to make it more clear.
```
type Copier interface {
  Copy(sourceFile string, destinationFile string) (bytesCopied int)
}
```
Much better. We can see what the expectations are now. The first parameter is the `sourceFile`, the second parameter is the `destinationFile`, and `bytesCopied`, an integer, is returned.

# Type Assertions in Go
When working with interfaces in Go, every once-in-awhile you'll need access to the underlying type of an interface value. You can cast an interface to its underlying type using a type [assertion ](https://go.dev/tour/methods/15).
The example below shows how to safely access the `radius` field of `s` when it is not known that `s` is a `circle`:
```
type shape interface {
	area() float64
}

type circle struct {
	radius float64
}

func (c circle) area() float64 {
	// ...
}

func printShapeInfo(s shape) {
	c, ok := s.(circle)
	if ok {
		radius := c.radius
		fmt.Println("s is a circle, radius: %v", radius)
		return
	}
}
```
In `printShapeInfo`:
 - We want to check if `s` is a `circle` in order to cast it into its underlying concrete type
 - We know (from the function signature) that `s` is an instance of the `shape` interface, but we do not know if it's also a `circle`
 - `c` is a new `circle` struct cast from `s`
 - `ok` is true if `s` is indeed a `circle`, or false if `s` is NOT a `circle`

# Type Switches
A type [switch ](https://go.dev/tour/methods/16) makes it easy to do several type assertions in a series. A type switch is similar to a regular switch statement, but the cases specify types instead of values.
```
func printNumericValue(num interface{}) {
	switch v := num.(type) {
	case int:
		fmt.Printf("%T\n", v)
	case string:
		fmt.Printf("%T\n", v)
	default:
		fmt.Printf("%T\n", v)
	}
}

func main() {
	printNumericValue(1)
	// prints "int"

	printNumericValue("1")
	// prints "string"

	printNumericValue(struct{}{})
	// prints "struct {}"
}
```
`fmt.Printf("%T\n", v)` prints the type of a variable.

# Clean Interfaces
Writing clean interfaces is hard. Frankly, any time you’re dealing with abstractions in code, the simple can become complex very quickly if you’re not careful. Let’s go over some rules of thumb for keeping interfaces clean.

1. Keep Interfaces Small
If there is only one piece of advice that you take away from this lesson, make it this: *keep interfaces small*! Interfaces are meant to define the minimal behavior necessary to accurately represent an idea or concept.
Here is an example from the standard HTTP package of a larger interface that’s a good example of defining minimal behavior:
```
type File interface {
    io.Closer
    io.Reader
    io.Seeker
    Readdir(count int) ([]os.FileInfo, error)
    Stat() (os.FileInfo, error)
}
```
Any type that satisfies the interface’s behaviors can be considered by the HTTP package as a File. This is convenient because the HTTP package doesn't need to know if it’s dealing with a file on disk, a network buffer, or a simple `[]byte`.

2. Interfaces Should Have No Knowledge of Satisfying Types
An interface should define what is necessary for other types to classify as a member of that interface. They shouldn't be aware of any types that happen to satisfy the interface at design time. For example, let’s assume we are building an interface to describe the components necessary to define a car.
```
type car interface {
	Color() string
	Speed() int
	IsFiretruck() bool
}
```
`Color()` and `Speed()` make perfect sense. They are methods confined to the scope of a car. `IsFiretruck()` is an anti-pattern. We are forcing all cars to declare whether or not they are firetrucks. In order for this pattern to make any amount of sense, we would need a whole list of possible subtypes. `IsPickup()`, `IsSedan()`, `IsTank()`… where does it end??
Instead, the developer should have relied on the native functionality of type assertion to derive the underlying type when given an instance of the car interface. Or, if a sub-interface is needed, it can be defined as:
```
type firetruck interface {
	car
	HoseLength() int
}
```
Which inherits the required methods from `car` as an embedded [interface ](https://gobyexample.com/struct-embedding) and adds one additional required method to make the `car` a `firetruck`.

3. Interfaces Are Not Classes
 - Interfaces are not classes, they are slimmer.
 - Interfaces don't have constructors or deconstructors that require that data is created or destroyed.
 - Interfaces aren't hierarchical by nature, though there is syntactic sugar to create interfaces that happen to be supersets of other interfaces.
 - Interfaces define function signatures, but not underlying behavior. Making an interface often won't [DRY ](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) up your code in regard to struct methods. For example, if five types satisfy the `fmt.Stringer` [https://go.dev/tour/methods/17] interface, they all need their own version of the `String()` function.

Further Reading: Best Practices for Interfaces in [Go ](https://blog.boot.dev/golang/golang-interfaces/)

# The Error Interface
Go programs express errors with `error` values. An Error is any type that implements the simple built-in error [interface ](https://blog.golang.org/error-handling-and-go):
```
type error interface {
    Error() string
}
```
When something can go wrong in a function, that function should return an `error` as its last return value. Any code that calls a function that can return an `error` should handle errors by testing whether the error is `nil`.

Let's look at how the `strconv.Atoi` function uses this pattern. The function signature of `Atoi` is:
```
func Atoi(s string) (int, error)
```
This means `Atoi` takes a string argument and returns two values: an integer and an `error`. If the string can be successfully converted to an integer, `Atoi` returns the integer and a `nil` error. If the conversion fails, it returns zero and a non-nil error.
Here's how you would safely use `Atoi`:
```
// Atoi converts a stringified number to an integer
i, err := strconv.Atoi("42b")
if err != nil {
    fmt.Println("couldn't convert:", err)
    // because "42b" isn't a valid integer, we print:
    // couldn't convert: strconv.Atoi: parsing "42b": invalid syntax
    // Note:
    // 'parsing "42b": invalid syntax' is returned by the .Error() method
    return
}
// if we get here, then the
// variable i was converted successfully
```
A `nil` error denotes success; a non-nil error denotes failure.
Note: When you return a non-nil error in Go, it's conventional to return the "zero" values of all other return values.

# The Error Interface
Because errors are just interfaces, you can build your own custom types that implement the `error` interface. Here's an example of a `userError` struct that implements the `error` interface:
```
type userError struct {
    name string
}

func (e userError) Error() string {
    return fmt.Sprintf("%v has a problem with their account", e.name)
}
```
It can then be used as an error:
```
func sendSMS(msg, userName string) error {
    if !canSendToUser(userName) {
        return userError{name: userName}
    }
    ...
}
```
Note:
Go programs express errors with `error` values. Error-values are any type that implements the simple built-in `error` interface.
Keep in mind that the way Go handles errors is fairly unique. Most languages treat errors as something special and different. For example, Python raises exception types and JavaScript throws and catches errors. In Go, an `error` is just another value that we handle like any other value - however we want! There aren't any special keywords for dealing with them.

# The Errors Package
The Go standard library provides an "errors" package that makes it easy to deal with errors. Read the godoc for the `errors.New()` [function ](https://pkg.go.dev/errors#New), but here's a simple example:
```
var err error = errors.New("something went wrong")
```

# Panic
As we've seen, the proper way to handle errors in Go is to make use of the error [interface ](https://golang.org/pkg/errors/). Pass errors up the call stack, treating them as normal values:
```
func enrichUser(userID string) (User, error) {
    user, err := getUser(userID)
    if err != nil {
        // fmt.Errorf is GOATed: it wraps an error with additional context
        return User{}, fmt.Errorf("failed to get user: %w", err)
    }
    return user, nil
}
```
However, there is another way to deal with errors in Go: the `panic` [function ](https://golang.org/ref/spec#Handling_panics). When a function calls `panic`, the program crashes and prints a stack trace. As a general rule, do not use panic!

The `panic` function yeets control out of the current function and up the call stack until it reaches a function that `defers a recover` [https://go.dev/blog/defer-panic-and-recover]. If no function calls `recover`, the goroutine (often the entire program) crashes.
```
func enrichUser(userID string) User {
    user, err := getUser(userID)
    if err != nil {
        panic(err)
    }
    return user
}

func main() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("recovered from panic:", r)
        }
    }()

    // this panics, but the defer/recover block catches it
    // a truly astonishingly bad way to handle errors
    enrichUser("123")
}
```
Sometimes new Go developers look at `panic/recover`, and think, "This is like `try/catch`! I like this!" Don't be like them.
I use `error` values for all "normal" error handling, and if I have a truly unrecoverable error, I use `log.Fatal` [https://golang.org/pkg/log/#Fatal] to print a message and exit the program.

# Loops in Go
The basic loop in Go is written in standard C-like syntax:
```
for INITIAL; CONDITION; AFTER{
  // do something
}
```
 - `INITIAL` is run once at the beginning of the loop and can create variables within the scope of the loop.

 - `CONDITION` is checked before each iteration. If the condition doesn't pass then the loop breaks.

 - `AFTER` is run after each iteration.

For example:
```
for i := 0; i < 10; i++ {
  fmt.Println(i)
}
// Prints 0 through 9
```
Loops in Go can omit sections of a for loop. For example, the `CONDITION` (middle part) can be omitted which causes the loop to run forever.
```
for INITIAL; ; AFTER {
  // do something forever
}
```
My Note: In practice go runs `AFTER` BEFORE testing `CONDITION`!!! This has practical consequences!

# There Is No While Loop in Go
Most programming languages have a concept of a while loop. Because Go allows for the omission of sections of a for loop, a while loop is just a for loop that only has a `CONDITION`.
```
for CONDITION {
  // do some stuff while CONDITION is true
}
```
For example:
```
plantHeight := 1
for plantHeight < 5 {
  fmt.Println("still growing! current height:", plantHeight)
  plantHeight++
}
fmt.Println("plant has grown to ", plantHeight, "inches")
```
Which prints:
```
still growing! current height: 1
still growing! current height: 2
still growing! current height: 3
still growing! current height: 4
plant has grown to 5 inches
```
Go also allows you to omit the condition entirely to create an infinite loop:
```
for {
  // do some stuff forever
}
```

# Continue & Break
Whenever we want to change the control flow of a loop we can use the `continue` and `break` keywords.

 - `continue`
The `continue` keyword stops the current iteration of a loop and continues to the next iteration. `continue` is a powerful way to use the guard clause pattern within loops.
```
for i := 0; i < 10; i++ {
  if i % 2 == 0 {
    continue
  }
  fmt.Println(i)
}
// 1
// 3
// 5
// 7
// 9
```
 - `break`
The `break` keyword stops the current iteration of a loop and exits the loop.
```
for i := 0; i < 10; i++ {
  if i == 5 {
    break
  }
  fmt.Println(i)
}
// 0
// 1
// 2
// 3
// 4
```

# Arrays in Go
Arrays are fixed-size groups of variables of the same type. For example, `[4]string` is an array of 4 values of type `string`.
To declare an array of 10 integers:
```
var myInts [10]int
```
or to declare an initialized literal:
```
primes := [6]int{2, 3, 5, 7, 11, 13}
```

# Slices in Go
99 times out of 100 you will use a slice instead of an array when working with ordered lists. Arrays are fixed in size. Once you make an array like `[10]int` you can't add an 11th element.
A slice is a *dynamically-sized, flexible* view of the elements of an array.

The zero value of slice is `nil` [https://go.dev/tour/moretypes/12].

Non-nil slices *always* have an underlying array, though it isn't always specified explicitly. To explicitly create a slice on top of an array we can do:
```
primes := [6]int{2, 3, 5, 7, 11, 13}
mySlice := primes[1:4]
// mySlice = {3, 5, 7}
```
The syntax is:
```
arrayname[lowIndex:highIndex]
arrayname[lowIndex:]
arrayname[:highIndex]
arrayname[:]
```
Where `lowIndex` is inclusive and `highIndex` is exclusive. 
`lowIndex`, `highIndex`, or both can be omitted to use the entire array on that side of the colon.

Note:
Slices can be defined as:
```
ages := []int{}
```
it is possible to `append()` valuse to a slice but this requires a reallocation of the underlying array. Example:
```
slice := []int{4,5,6}
slice = append(slice,2)
```
However reallocation doesn't happens for evrey `append()` since go automatically allocate extra space to accomodate for some appended data.

Slices wrap arrays to give a more general, powerful, and convenient interface to sequences of data. Except for items with explicit dimensions such as transformation matrices, most array programming in Go is done with slices rather than simple arrays.

Slices hold references to an underlying array, and if you assign one slice to another, both refer to the same array. If a function takes a slice argument, any changes it makes to the elements of the slice will be *visible to the caller*, analogous to passing a pointer to the underlying array. A Read function can therefore accept a slice argument rather than a pointer and a count; the length within the slice sets an upper limit of how much data to read. Here is the signature of the `Read()` [https://pkg.go.dev/os#File.Read] method of the `File` type in package `os`:
```
func (f *File) Read(buf []byte) (n int, err error)
```
Referenced from Effective [Go ](https://golang.org/doc/effective_go.html#slices)

# Make
Most of the time we don't need to think about the underlying array of a slice. We can create a new slice using the `make` [function ](https://pkg.go.dev/builtin#make):
```
// func make([]T, len, cap) []T
mySlice := make([]int, 5, 10)

// the capacity argument is usually omitted and defaults to the length
mySlice := make([]int, 5)
```
Slices created with `make` will be filled with the zero value of the type. If we want to create a slice with a specific set of values, we can use a `slice` literal:
```
mySlice := []string{"I", "love", "go"}
```
Notice the square brackets do not have a 3 in them. If they did, you'd have an `array` instead of a `slice`.

# Length
The length of a slice is simply the number of elements it contains. It is accessed using the built-in `len()` function:
```
mySlice := []string{"I", "love", "go"}
fmt.Println(len(mySlice)) // 3
```
# Capacity
The capacity of a slice is the number of elements in the underlying array, counting from the first element in the slice. It is accessed using the built-in `cap()` function:
```
mySlice := []string{"I", "love", "go"}
fmt.Println(cap(mySlice)) // 3
```
Generally speaking, unless you're hyper-optimizing the memory usage of your program, you don't need to worry about the capacity of a slice because it will automatically grow as needed.

Note: `len()` and `cap()` return 0 when the slice is nil.

# Indexing
A programming concept you should already be familiar with is array [indexing ](https://go.dev/blog/slices-intro#arrays). You can access or assign a single element of an array or slice by using its index.
```
mySlice := []string{"I", "love", "go"}
fmt.Println(mySlice[2]) // go

mySlice[0] = "you"
fmt.Println(mySlice) // [you love go]
```

# Variadic
Many functions, especially those in the standard library, can take an arbitrary number of final arguments. This is accomplished by using the `...` syntax in the function signature.
A variadic function receives the variadic arguments as a `slice`.
```
func concat(strs ...string) string {
    final := ""
    // strs is just a slice of strings
    for i := 0; i < len(strs); i++ {
        final += strs[i]
    }
    return final
}

func main() {
    final := concat("Hello ", "there ", "friend!")
    fmt.Println(final)
    // Output: Hello there friend!
}
```
The familiar `fmt.Println()` and `fmt.Sprintf()` are variadic! `fmt.Println()` prints each element with space delimiters and a newline at the end.
```
func Println(a ...interface{}) (n int, err error)
```

# Spread Operator
The spread operator allows us to pass a `slice` into a variadic function. The spread operator consists of *three dots* following the slice in the function call.
```
func printStrings(strings ...string) {
	for i := 0; i < len(strings); i++ {
		fmt.Println(strings[i])
	}
}

func main() {
    names := []string{"bob", "sue", "alice"}
    printStrings(names...)
}
```

# Append
The built-in `append()` function is used to dynamically add elements to a slice:
```
func append(slice []Type, elems ...Type) []Type
```
If the underlying array is not large enough, `append()` will create a new underlying array and point the returned slice to it.
Notice that `append()` is variadic, the following are all valid:
```
slice = append(slice, oneThing)
slice = append(slice, firstThing, secondThing)
slice = append(slice, anotherSlice...)
```

# Range
Go provides syntactic sugar to iterate easily over elements of a slice:
```
for INDEX, ELEMENT := range SLICE {
}
```
The element is a *copy* of the value at that index. For example:
```
fruits := []string{"apple", "banana", "grape"}
for i, fruit := range fruits {
    fmt.Println(i, fruit)
}
// 0 apple
// 1 banana
// 2 grape
```

# Slice of Slices
Slices can hold other slices, effectively creating a matrix, or a 2D slice. E.g.:
```
rows := [][]int{}
rows = append(rows, []int{1, 2, 3})
rows = append(rows, []int{4, 5, 6})
fmt.Println(rows)
// [[1 2 3] [4 5 6]]
```

# Tricky Slices
The append() function changes the underlying array of its parameter AND returns a new slice. This means that using `append()` on anything other than itself is usually a BAD idea.
```
// don't do this!
someSlice = append(otherSlice, element)
```
Example 1: Works As Expected
```
a := make([]int, 3)
fmt.Println("len of a:", len(a))
fmt.Println("cap of a:", cap(a))
// len of a: 3
// cap of a: 3

b := append(a, 4)
fmt.Println("appending 4 to b from a")
fmt.Println("b:", b)
fmt.Println("addr of b:", &b[0])
// appending 4 to b from a
// b: [0 0 0 4]
// addr of b: 0x44a0c0

c := append(a, 5)
fmt.Println("appending 5 to c from a")
fmt.Println("addr of c:", &c[0])
fmt.Println("a:", a)
fmt.Println("b:", b)
fmt.Println("c:", c)
// appending 5 to c from a
// addr of c: 0x44a180
// a: [0 0 0]
// b: [0 0 0 4]
// c: [0 0 0 5]
```
With slices `a`, `b`, and `c`, 4 and 5 seem to be appended as we would expect. We can even check the memory addresses and confirm that `b` and `c` point to different underlying arrays. Example 2: Something Fishy
```
i := make([]int, 3, 8)
fmt.Println("len of i:", len(i))
fmt.Println("cap of i:", cap(i))
// len of i: 3
// cap of i: 8

j := append(i, 4)
fmt.Println("appending 4 to j from i")
fmt.Println("j:", j)
fmt.Println("addr of j:", &j[0])
// appending 4 to j from i
// j: [0 0 0 4]
// addr of j: 0x454000

g := append(i, 5)
fmt.Println("appending 5 to g from i")
fmt.Println("addr of g:", &g[0])
fmt.Println("i:", i)
fmt.Println("j:", j)
fmt.Println("g:", g)
// appending 5 to g from i
// addr of g: 0x454000
// i: [0 0 0]
// j: [0 0 0 5]
// g: [0 0 0 5]
```
In this example, however, when 5 is appended to `g` it overwrites `j`'s fourth index because `j` and `g` point to the same underlying array. The `append()` function only creates a new array when there isn't any capacity left. We created `i` with a length of 3 and a capacity of 8, which means we can append 5 items before a new array is automatically allocated. Again, to avoid bugs like this, you should always use the `append` function on the same slice the result is assigned to:
```
mySlice := []int{1, 2, 3}
mySlice = append(mySlice, 4)
```

# Maps
[Maps ](https://go.dev/blog/maps) are similar to JavaScript objects, Python dictionaries, and Ruby hashes. Maps are a data structure that provides key->value mapping. The zero value of a map is `nil`. We can create a map by using the `make()` function:
```
ages := make(map[string]int)
ages["John"] = 37
ages["Mary"] = 24
ages["Mary"] = 21 // overwrites 24
```
Or by using a literal:
```
ages := map[string]int{
  "John": 37,
  "Mary": 21,
}
```
The `len()` function works on a map, it returns the total number of key/value pairs.
```
ages := map[string]int{
  "John": 37,
  "Mary": 21,
}
fmt.Println(len(ages)) // 2
```

 - Insert an Element
```
m[key] = elem
```
 - Get an Element
```
elem = m[key]
```
 - Delete an Element
```
delete(m, key)
```
 - Check If a Key Exists
```
elem, ok := m[key]
```
If `key` is in `m`, then `ok` is `true` and `elem` is the value as expected. If `key` is not in the map, then `ok` is `false` and `elem` is the zero value for the map's element type.

Note:
Like slices, maps are also passed by reference into functions. This means that when a map is passed into a function we write, we can make changes to the original — we don't have a copy.

# Key Types
Any type can be used as the value in a map, but keys are more restrictive. Read the following section of the official Go [blog ](https://go.dev/blog/maps):

As mentioned earlier, map keys may be of any type that is comparable. The language spec defines this precisely, but in short, comparable types are boolean, numeric, string, pointer, channel, and interface types, and structs or arrays that contain only those types. Notably absent from the list are slices, maps, and functions; these types cannot be compared using `==`, and may not be used as map keys.

It's obvious that strings, ints, and other basic types should be available as map keys, but perhaps unexpected are struct keys. Struct can be used to key data by multiple dimensions. For example, this map of maps could be used to tally web page hits by country:
```
hits := make(map[string]map[string]int)
```
This is a map of string to (map of string to int). Each key of the outer map is the path to a web page with its own inner map. Each inner map key is a two-letter country code. This expression retrieves the number of times an Australian has loaded the documentation page:
```
n := hits["/doc/"]["au"]
```
Unfortunately, this approach becomes unwieldy when adding data, as for any given outer key you must check if the inner map exists, and create it if needed:
```
func add(m map[string]map[string]int, path, country string) {
    mm, ok := m[path]
    if !ok {
        mm = make(map[string]int)
        m[path] = mm
    }
    mm[country]++
}
add(hits, "/doc/", "au")
```
On the other hand, a design that uses a single map with a struct key does away with all that complexity:
```
type Key struct {
    Path, Country string
}
hits := make(map[Key]int)
```
When a Vietnamese person visits the home page, incrementing (and possibly creating) the appropriate counter is a one-liner:
```
hits[Key{"/", "vn"}]++
```
And it’s similarly straightforward to see how many Swiss people have read the spec:
```
n := hits[Key{"/ref/spec", "ch"}]
```

# Count Instances
Remember that you can check if a key is already present in a map by using the second return value from the index operation. You can combine an if statement with an assignment operation to use the variables inside the if block:
```
names := map[string]int{}
missingNames := []string{}

if _, ok := names["Denna"]; !ok {
    // if the key doesn't exist yet,
    // append the name to the missingNames slice
    missingNames = append(missingNames, "Denna")
}
```

# Effective Go
Read the following paraphrased sections from effective Go regarding [maps ](https://go.dev/doc/effective_go#maps):

 - Like Slices, Maps Hold References
Like slices, maps hold references to an underlying data structure. If you pass a map to a function that changes the contents of the map, the changes will be visible in the caller.

 - Map Literals
Maps can be constructed using the usual composite literal syntax with colon-separated key-value pairs, so it's easy to build them during initialization.
```
var timeZone = map[string]int{
    "UTC":  0*60*60,
    "EST": -5*60*60,
    "CST": -6*60*60,
    "MST": -7*60*60,
    "PST": -8*60*60,
}
```

 - Missing Keys
An attempt to fetch a map value with a key that is not present in the map will return the zero value for the type of the entries in the map. For instance, if the map contains integers, looking up a non-existent key will return 0. A set can be implemented as a map with value type bool. Set the map entry to true to put the value in the set, and then test it by simple indexing.
```
attended := map[string]bool{
    "Ann": true,
    "Joe": true,
    ...
}

if attended[person] { // will be false if person is not in the map
    fmt.Println(person, "was at the meeting")
}
```
Sometimes you need to distinguish a missing entry from a zero value. Is there an entry for "UTC" or is that 0 because it's not in the map at all? You can discriminate with a form of multiple assignment.
```
var seconds int
var ok bool
seconds, ok = timeZone[tz]
```
For obvious reasons, this is called the “comma ok” idiom. In this example, if `tz` is present, `seconds` will be set appropriately and `ok` will be `true`; if not, `seconds` will be set to zero and `ok` will be `false`. Here's a function that puts it together with a nice error report:
```
func offset(tz string) int {
    if seconds, ok := timeZone[tz]; ok {
        return seconds
    }
    log.Println("unknown time zone:", tz)
    return 0
}
```
Now we can redo the first example of a set by using a more efficient map with empty structs, which don't take up any space in memory:
```
attended := map[string]struct{}{
    "Ann": {},
    "Joe": {},
    ...
}

if _, ok := attended[person]; ok {
    fmt.Println(person, "was at the meeting")
}
```

 - Deleting Map Entries
To delete a map entry, use the built-in `delete` function, whose arguments are the map and the key to be deleted. It's safe to do this even if the key is already absent from the map.
```
delete(timeZone, "PDT")  // Now on Standard Time
```

My Note:
When we don't care about the value associated to each key in a map (e.g. when implementing a set using maps) we should use empty structs (`struct{}{}`) as values since these use *no mermory*. Notice that in this case, when populating the map, we can avoid checking if a key is in the map and just adding an empty struct to it.

# Introduction to Pointers
As we have learned, a variable is a named location in memory that stores a value. We can manipulate the value of a variable by assigning a new value to it or by performing operations on it. When we assign a value to a variable, we are storing that value in a specific location in memory.
```
x := 42
// "x" is the name of a location in memory. That location is storing the integer value of 42
```
 - A Pointer Is a Variable
A pointer is a variable that stores the memory address of another variable. This means that a pointer "points to" the location of where the data is stored, not the actual data itself.
The `*` syntax defines a pointer:
```
var p *int
```
The `&` operator generates a pointer to its operand.
```
myString := "hello"
myStringPtr := &myString
```

# References
It's possible to define an empty pointer. For example, an empty pointer to an integer:
```
var p *int

fmt.Printf("value of p: %v\n", p)
// value of p: <nil>
```
Its zero value is `nil`, which means it doesn't point to any memory address. Empty pointers are also called "nil pointers".
Instead of starting with a nil pointer, it's common to use the `&` operator to get a pointer to its operand:
```
myString := "hello"      // myString is just a string
myStringPtr := &myString // myStringPtr is a pointer to myString's address

fmt.Printf("value of myStringPtr: %v\n", myStringPtr)
// value of myStringPtr: 0x140c050
```

# Dereference
The `*` operator dereferences a pointer to get the original value.
```
*myStringPtr = "world"                              // set myString through the pointer
fmt.Printf("value of myString: %s\n", *myStringPtr) // read myString through the pointer
// value of myString: world
```
Unlike C, Go has no pointer arithmetic.

# Pass by Reference
Functions in Go generally pass variables by value, meaning that functions receive a copy of most non-composite types:
```
func increment(x int) {
    x++
    fmt.Println(x)
    // 6
}

func main() {
    x := 5
    increment(x)
    fmt.Println(x)
    // 5
}
```
The `main` function still prints `5` because the increment function received a copy of `x`.
One of the most common use cases for pointers in Go is to pass variables by reference, meaning that the function receives the address of the original variable, not a copy of the value. This allows the function to update the original variable's value.
```
func increment(x *int) {
    *x++
    fmt.Println(*x)
    // 6
}

func main() {
    x := 5
    increment(&x)
    fmt.Println(x)
    // 6
}
```

# Fields of Pointers
When your function receives a pointer to a struct, you might try to access a field like this and encounter an error:
```
msgTotal := *analytics.MessagesTotal
```
Instead, access it – like you'd normally do — using a selector [expression ](https://go.dev/ref/spec#Selectors).
```
msgTotal := analytics.MessagesTotal
```
This approach is the recommended, simplest way to access struct fields in Go, and is shorthand for:
```
(*analytics).MessagesTotal
```

# Nil Pointers
Pointers can be very dangerous. If a pointer points to nothing (the zero value of the pointer type is `nil`) then dereferencing it will cause a runtime error (a panic) that crashes the program. Generally speaking, whenever you're dealing with pointers you should check if it's `nil` before trying to dereference it.

# Pointer Receivers
A receiver type on a method can be a pointer.
Methods with pointer receivers *can modify the value to which the receiver points*. Since methods often need to modify their receiver, pointer receivers are more common than value receivers. However, *methods with pointer receivers don't require that a pointer is used to call the method*. The pointer will automatically be derived from the value.

 - Pointer Receiver
```
type car struct {
	color string
}

func (c *car) setColor(color string) {
	c.color = color
}

func main() {
	c := car{
		color: "white",
	}
	c.setColor("blue")
	fmt.Println(c.color)
	// prints "blue"
}
```
 - Non-Pointer Receiver
```
type car struct {
	color string
}

func (c car) setColor(color string) {
	c.color = color
}

func main() {
	c := car{
		color: "white",
	}
	c.setColor("blue")
	fmt.Println(c.color)
	// prints "white"
}
```

# Pointer Performance
Occasionally, new Go developers hear "pointers don't pass copies" and take that to a logical extreme, concluding that pointers are always faster because copying is slow. I'll always use pointers! No. Bad. Stop.

Here are my rules of thumb:
 - First, worry about writing clear, correct, maintainable code.
 - If you have a performance problem, fix it.
Before even thinking about using pointers to optimize your code, use pointers when you need a shared reference to a value; otherwise, just use values.

*If you do have a performance problem, consider:*
 - Stack vs. [Heap ](https://go.dev/doc/faq#stack_or_heap)
 - Copying

Interestingly, local non-pointer variables are generally *faster to pass around* than pointers because they're stored on the [stack ](https://computersciencewiki.org/index.php?title=Stack_memory), which is faster to access than the [heap ](https://computersciencewiki.org/index.php/Heap_memory). Even though copying is involved, the stack is so fast that it's no big deal.

Once the value becomes large enough that copying is the greater problem, it can be worth using a pointer to avoid copying. That value will probably go to the heap, so the gain from avoiding copying needs to be greater than the loss from moving to the heap.

One of the reasons Go programs tend to use less memory than Java and C# programs is that Go tends to allocate more on the stack.

If you're curious to dig deeper, I ran a benchmark and wrote about [it ](https://blog.boot.dev/golang/pointers-faster-than-values).

# Packages
Every Go program is made up of packages. You have probably noticed the `package main` at the top of all the programs you have been writing.
A package named "main" has an entrypoint at the `main()` function. A `main` package is compiled into an executable program. A package by any other name is a "library package". Libraries have no entry point. Libraries simply export functionality that can be used by other packages. For example:
```
package main

import (
	"fmt"
	"math/rand"
)

func main() {
	fmt.Println("My favorite number is", rand.Intn(10))
}
```
This program is an executable. It is a "main" package and *imports* from the `fmt` and `math/rand` library packages.

# Package Naming
By convention, a package's name is the same as the last element of its import path. For instance, the `math/rand` package comprises files that begin with:
```
package rand
```
That said, package names aren't required to match their import path. For example, I could write a new package with the path `github.com/textio/rand` and name the package `random`:
```
package random
```
While the above is possible, it is discouraged for the sake of consistency.

 - One Package / Directory
A directory of Go code can have *at most* one package. All `.go` files in a single directory must all belong to the same package. If they don't, an error will be thrown by the compiler. This is true for main and library packages alike.

# Modules
Go programs are organized into packages. A package is a directory of Go code that's all compiled together. Functions, types, variables, and constants defined in one source file are visible to *all other source files within the same package (directory)*.
A repository contains one or more modules. A module is a collection of Go packages that are released together.

 - One Module Per Repo (Usually)
A file named `go.mod` at the root of a project declares the module. It contains:
 - The module path
 - The version of the Go language your project requires
 - Optionally, any external package dependencies your project has.

The module path is just the import path prefix for all packages within the module. Here's an example of a `go.mod` file:
```
module github.com/bootdotdev/exampleproject

go 1.25.1

require github.com/google/examplepackage v1.3.0
```
Each module's path not only serves as an import path prefix for the packages within but also *indicates where the go command should look to download it*. For example, to download the module golang.org/x/tools, the go command would consult the repository located at https://golang.org/x/tools.

Note:
An "import path" is a string used to import a package. A package's import path is its module path joined with its subdirectory within the module. For example, the module `github.com/google/go-cmp` contains a package in the directory cmp/. That package's import path is `github.com/google/go-cmp/cmp`. Packages in the standard library do not have a module path prefix.Paraphrased from Golang.org's code [organization ](https://golang.org/doc/code#Organization).

# Go Environment
Let's clear up a few points before you start writing Go locally.

 - Directory Structure
To recap how packages and modules work in your project directory structure:
 - You will have many git repositories on your machine (typically one per project).
 - Each repository is typically a single module.
 - Each module contains one or more packages
 - Each package consists of one or more Go source files in a single directory.
The path to a package's directory determines its *import path* and where it can be downloaded from if you decide to host it on a remote version control system like GitHub or GitLab.

 - A Note About GOPATH
The `$GOPATH` environment variable will be set by default somewhere on your machine (typically in the home directory, `~/go`). Since we will be working in the new "Go modules" setup, you don't need to worry about that. If you read something online about setting up your `GOPATH`, that documentation is probably out of date.
These days you should avoid working in the `$GOPATH/src` directory. Again, that's the old way of doing things and can cause unexpected issues, so better to just avoid it.

 - Get Into Your Workspace
Navigate to a location on your machine where you want to store some code. For example, I store all my code in `~/workspace`, then organize it into subfolders based on the remote location. For example, `~/workspace/github.com/wagslane/go-password-validator = https://github.com/wagslane/go-password-validator`. That said, you can put your code wherever you want.

# First Local Program
Once inside your personal workspace, create a new directory and enter it (e.g. `hellogo`). Inside the directory declare your module's name (`hellogo`):
```
go mod init {REMOTE}/{USERNAME}/hellogo
```
Where `{REMOTE}` is your preferred remote source provider (i.e. `github.com`) and `{USERNAME}` is your Git username. If you don't use a remote provider yet, just use `example.com/username/hellogo`

# Go Run
The `go run` command quickly compiles and runs a Go package. The *compiled binary is not saved in your working directory*. I typically use `go run` to do local testing, scripting and debugging.

Note: Conventionally, the file in the `main` package that contains the `main()` function is called `main.go`. You can execute `go help run` in your shell to rtfm.

My Note: to change the build directory of `go run` just `export GOTMPDIR="an_existing_dir"`. However note that the compiled binary is ereased after it is terminated. 

# Go Build
The go build [command ](https://pkg.go.dev/cmd/go#hdr-Compile_packages_and_dependencies) compiles go code into a single, statically linked executable program. One of the beauties of Go is that you always `go build` for production, and because the output is a statically compiled binary, you can ship it to production or end users without them needing the Go toolchain installed. Some new Go devs use go run on a server in production, which is a huge mistake.

# Go Install
The go install [command ](https://pkg.go.dev/cmd/go#hdr-Compile_and_install_packages_and_dependencies) compiles and installs a package or packages on your local machine for your personal usage. It installs the package's compiled binary in the `GOBIN` directory (`~/go/bin` by default).

# Custom Package
Let's write a package to import and use in hellogo. 
 - Create a `mystrings` directory as a sibling directory to `hellogo`, and navigate to it.
 - Initialize a module:
	`go mod init {REMOTE}/{USERNAME}/mystrings`
 - Create a new file `mystrings.go` in that directory and paste the following code:
```
// by convention, we name our package the same as the directory
package mystrings

// Reverse reverses a string left to right
// Notice that we need to capitalize the first letter of the function
// If we don't then we won't be able to access this function outside of the
// mystrings package
func Reverse(s string) string {
  result := ""
  for _, v := range s {
    result = string(v) + result
  }
  return result
}
```
Note:
Only capitalized names are exported, meaning they can be accessed by other packages. *Uncapitalized names are private*. Notice there is no `main.go` or `func main()` in this package. 

 - Run `go build .` Because this isn't a main package, it won't build an executable. However, go build will still compile the package and save it to our local build cache. It's useful for checking for compile errors.

Let's use our new `mystrings` package in `hellogo`.
Modify hellogo's `main.go` file with the below code. Don't forget to replace {REMOTE} and {USERNAME} with the values you used before.
```
package main

import (
	"fmt"

	"{REMOTE}/{USERNAME}/mystrings"
)

func main() {
	fmt.Println(mystrings.Reverse("hello world"))
}
```
Follow this example to update hellogo's `go.mod` file to import the local version of the `mystrings` dependency:
```
module example.com/username/hellogo

go 1.25.1

replace example.com/username/mystrings v0.0.0 => ../mystrings

require example.com/username/mystrings v0.0.0
```

# Remote Packages
Let's learn how to import and use an open-source package that's available on GitHub.
 - A Note on “replace”
Be aware that using the "replace" keyword like we did in the last assignment is *not advised*, but can be useful to get up and running quickly. The proper way to create and depend on modules is to publish them to a remote repository. When you do that, the "replace" keyword can be dropped from the `go.mod`.

This only works for local-only development:
```
replace github.com/wagslane/mystrings v0.0.0 => ../mystrings
```
If we want the import to work for everyone, we need to make sure the dependency (mystrings in this case) actually exists on https://github.com/wagslane/mystrings.

To install a remote dependency use `go get`. For example to download and install the remote `go-tinytime` [https://github.com/wagslane/go-tinytime] package using `go get` run the following command:
```
go get github.com/wagslane/go-tinytime
```
My Note: `go get` install stuffs in `~/go/pkg/<url>`, in this case `<url>` is `github.com/wagslane/go-tinytime`

# Clean Packages
I’ve often seen, and have been responsible for, throwing code into packages without much thought. I’ve quickly drawn a line in the sand and started putting code into different directories (which in Go are different packages by definition) just for the sake of organization. *Learning to properly build small and reusable packages can take your Go career to the next level*.

# Rules of Thumb
 1. Hide Internal Logic
If you're familiar with the pillars of OOP, this is a practice in *encapsulation*.
Oftentimes an application will have complex logic that requires a lot of code. In almost every case the logic that the application cares about can be exposed via an API, and most of the dirty work can be kept within a package. For example, imagine we are building an application that needs to classify images. We could build a package:
```
package classifier

// ClassifyImage classifies images as "hotdog" or "not hotdog"
func ClassifyImage(image []byte) (imageType string) {
	if hasHotdogColors(image) && hasHotdogShape(image) {
		return "hotdog"
	} else {
		return "not hotdog"
	}
}

func hasHotdogShape(image []byte) bool {
	// internal logic that the application doesn't need to know about
	return true
}

func hasHotdogColors(image []byte) bool {
	// internal logic that the application doesn't need to know about
	return true
}
```
We create an API by only exposing the function(s) that the application-level needs to know about. All other logic is unexported to keep a clean separation of concerns. The application doesn't need to know how to classify an image, just the result of the classification. Remember, in Go, functions with names starting with a lowercase letter are unexported and private to the package, while functions starting with an uppercase letter are exported and can be accessed externally.

 2. Don't Change APIs
The unexported functions within a package can and should change often for testing, refactoring, and bug fixing. A well-designed library will have a stable API so that users don't get breaking changes each time they update the package version. In Go, this means not changing exported function’s signatures.

 3. Don't Export Functions from the Main Package
A main package isn't a library, there's no need to export functions from it.

 4. Packages Shouldn't Know About Dependents
Perhaps one of the most important and most broken rules is that a package shouldn't know anything about its dependents. In other words, a package should never have specific knowledge about a particular application that uses it.

# Concurrency
If the computer we're running our code on has multiple cores, we can even execute multiple tasks at exactly the same time. If we're running on a single core, a single core executes code at almost the same time by switching between tasks very quickly. Either way, the code we write looks the same in Go and takes advantage of whatever resources are available.

 - How Does Concurrency Work in Go?
Go was designed to be concurrent, which is a trait fairly unique to Go. It excels at performing many tasks simultaneously safely using a simple syntax.
Concurrency is as simple as using the `go` keyword when calling a function:
```
go doSomething()
```
In the example above, `doSomething()` will be executed concurrently with the rest of the code in the function. The `go` keyword is used to spawn a new [goroutine ](https://gobyexample.com/goroutines).

# Channels
Channels are a typed, thread-safe queue. Channels allow different goroutines to communicate with each other.

 - Create a Channel
Like maps and slices, channels must be created before use. They also use the same `make` keyword:
```
ch := make(chan int)
```

 - Send Data to a Channel
```
ch <- 69
```
The `<-` operator is called the *channel operator*. Data flows in the direction of the arrow. This operation will *block* until another goroutine is ready to receive the value.

 - Receive Data from a Channel
```
v := <-ch
```
This reads and removes a value from the channel and saves it into the variable `v`. This operation will *block* until there is a value in the channel to be read.

 - Reference Type
Like maps and slices, channels are reference types, meaning they are passed by reference by default.
```
func send(ch chan int) {
    ch <- 99
}

func main() {
    ch := make(chan int)
    go send(ch)
    fmt.Println(<-ch) // 99
}
```
 - Blocking and Deadlocks
A deadlock [https://yourbasic.org/golang/detect-deadlock/#:~:text=yourbasic.org%2Fgolang,look%20at%20this%20simple%20example.] is when a group of goroutines are all blocking so none of them can continue. This is a common bug that you need to watch out for in concurrent programming.

# Channels II
In the previous lesson, we saw how we can receive values from channels like this:
```
v := <-ch
```
However, sometimes we don't care *what* is passed through a channel. We only care *when and if* something is passed. In that situation, we can block and wait until something is sent on a channel using the following syntax:
```
<-ch
```
This will block until it pops a single item off the channel, then continue, discarding the item.

In cases like this, Empty [structs ](https://dave.cheney.net/2014/03/25/the-empty-struct) are often used as a unary value so that the sender communicates that this is only a "signal" and not some data that is meant to be captured and used by the receiver.
Here is an example:
```
func downloadData() chan struct{} {
	downloadDoneCh := make(chan struct{})

	go func() {
		fmt.Println("Downloading data file...")
		time.Sleep(2 * time.Second) // simulate download time

		// after the download is done, send a "signal" to the channel
		downloadDoneCh <- struct{}{}
	}()

	return downloadDoneCh
}

func processData(downloadDoneCh chan struct{}) {
	// any code here can run normally
	fmt.Println("Preparing to process data...")

	// block until `downloadData` sends the signal that it's done
	<-downloadDoneCh

	// any code here can assume that data download is complete
	fmt.Println("Data download complete, starting data processing...")
}

processData(downloadData())
// Preparing to process data...
// Downloading data file...
// Data download complete, starting data processing...
```

# Buffered Channels
Channels can optionally be buffered. To create a channel with a buffer you provide a buffer length as the second argument to `make()`. To create a buffered channel:
```
ch := make(chan int, 100)
```
A buffer allows the channel to hold a fixed number of values before sending blocks. This means *sending on a buffered channel only blocks when the buffer is full*, and *receiving blocks only when the buffer is empty*.

# Closing Channels in Go
Channels can be explicitly closed by a sender:
```
ch := make(chan int)

// do some stuff with the channel

close(ch)
```
# Checking If a Channel Is Closed
Similar to the `ok` value when accessing data in a map, receivers can check the `ok` value when receiving from a channel to test if a channel was closed.
```
v, ok := <-ch
```
`ok` is `false` if the channel is empty and closed.

 - Don't Send on a Closed Channel
Sending on a closed channel will cause a panic. A panic on the main goroutine will cause the entire program to crash, and a panic in any other goroutine will *cause that goroutine to crash*.
Closing isn't necessary. There's nothing wrong with leaving channels open, they'll still be garbage collected if they're unused. You should close channels to indicate explicitly to a receiver that nothing else is going to come across.

# Channel Range
Similar to slices and maps, channels can be ranged over.
```
for item := range ch {
    // item is the next value received from the channel
}
```
This example will receive values over the channel (blocking at each iteration if nothing new is there) and will exit only when the channel is closed.

# Select
Sometimes we have a single goroutine listening to multiple channels and want to process data in the order it comes through each channel.
A `select` statement is used to listen to multiple channels at the same time. It is similar to a `switch` statement but for channels.
```
select {
case i, ok := <-chInts:
	if ok {
		fmt.Println(i)
	}
case s, ok := <-chStrings:
	if ok {
		fmt.Println(s)
	}
}
```
The first channel with a value ready to be received will fire and its body will execute. If multiple channels are ready at the same time then one is chosen randomly. In the example above, the `ok` variable is a boolean. It is `true` while the channel is open, and `false` when the channel is closed by the sender.

# Select Default Case
The `default` case in a `select` statement executes *immediately* if no other channel has a value ready. A `default` case stops the `select` statement from blocking.
```
select {
case v := <-ch:
    // use v
default:
    // receiving from ch would block
    // so do something else
}
```
 - Ignoring Channels
Sometimes you want to ignore a channel's value. You can do this by not binding it to a variable:
```
select {
case <-ch:
    // event received; value ignored
default:
    // so do something else
}
```
Alternatively, you can use the blank identifier `_` to ignore the value:
```
select {
case _ = <-ch:
    // event received; value ignored
default:
    // so do something else
}
```

# Tickers
 - `time.Tick()` [https://golang.org/pkg/time/#Tick] is a standard library function that returns a channel that sends a value on a given interval.
 - `time.After()` [https://golang.org/pkg/time/#After] sends a value once after the duration has passed.
 - `time.Sleep()` [https://golang.org/pkg/time/#Sleep] blocks the current goroutine for the specified duration of time.

The functions take a `time.Duration` [https://pkg.go.dev/time#Duration] as an argument. For example:
```
time.Tick(500 * time.Millisecond)
```
If you don't add `time.Millisecond` (or another unit), it will default to nanoseconds.

# Read-Only Channels
A channel can be marked as read-only by casting it from a `chan` to a `<-chan` type. For example:
```
func main() {
    ch := make(chan int)
    readCh(ch)
}

func readCh(ch <-chan int) {
    // ch can only be read from
    // in this function
}
```

# Write-Only Channels
The same goes for write-only channels, but the arrow's position moves.
```
func writeCh(ch chan<- int) {
    // ch can only be written to
    // in this function
}
```

# Channels Extra
Here are a few extra things you should understand about channels from Dave Cheney's awesome [article ](https://dave.cheney.net/2014/03/19/channel-axioms).

 - A Declared but Uninitialized Channel Is Nil Just Like a Slice
```
var s []int       // s is nil
var c chan string // c is nil

var s = make([]int, 5) // s is initialized and not nil
var c = make(chan int) // c is initialized and not nil
```
 - A Send to a Nil Channel Blocks Forever
```
var c chan string        // c is nil
c <- "let's get started" // blocks
```
 - A Receive from a Nil Channel Blocks Forever
```
var c chan string // c is nil
fmt.Println(<-c)  // blocks
```
 - A Send to a Closed Channel Panics
```
var c = make(chan int, 100)
close(c)
c <- 1 // panic: send on closed channel
```
 - A Receive from a Closed Channel Returns the Zero Value Immediately
```
var c = make(chan int, 100)
close(c)
fmt.Println(<-c) // 0
```

# Mutexes in Go
Mutexes allow us to *lock* access to data. This ensures that we can control which goroutines can access certain data at which time.
Go's standard library provides a built-in implementation of a mutex with the `sync.Mutex` [https://pkg.go.dev/sync#Mutex] type and its two methods:
 - `.Lock()` [https://golang.org/pkg/sync/#Mutex.Lock]
 - `.Unlock()` [https://golang.org/pkg/sync/#Mutex.Unlock]

We can protect a block of code by surrounding it with a call to `Lock` and `Unlock` as shown on the `protected()` function below. It's good practice to structure the protected code within a function so that `defer` can be used to ensure that we never forget to unlock the mutex.
```
func protected(){
    mu.Lock()
    defer mu.Unlock()
    // the rest of the function is protected
    // any other calls to `mu.Lock()` will block
}
```
Mutexes are powerful. Like most powerful things, they can also cause many bugs if used carelessly.

Note: 
Maps Are Not Thread-Safe!!! Maps are not safe for concurrent use! If you have multiple goroutines accessing the same map, and at least one of them is writing to the map, you must lock your maps with a mutex.

# RW Mutex
The standard library also exposes a `sync.RWMutex` [https://golang.org/pkg/sync/#RWMutex]. In addition to the `Lock()` and `Unlock()` methods the `sync.RWMutex` also has these methods for concurrent reads:
 - `RLock()` [https://golang.org/pkg/sync/#RWMutex.RLock]
 - `RUnlock()` [https://golang.org/pkg/sync/#RWMutex.RUnlock]

The `sync.RWMutex` improves performance in read-intensive processes. Multiple goroutines can safely read from the map simultaneously, as *many* `RLock()` calls can occur *at the same time*. However, only one goroutine can hold a `Lock()`, and during this time, all `RLock()` operations are blocked.

# Generics in Go
As we've mentioned, Go does not support classes. For a long time, that meant that Go code couldn't easily be reused in many cases. For example, imagine some code that splits a slice into 2 equal parts. The code that splits the slice doesn't care about the *types of values* stored in the slice. Before generics, we needed to write the same code for each type, which is a very un-DRY thing to do.
```
func splitIntSlice(s []int) ([]int, []int) {
    mid := len(s)/2
    return s[:mid], s[mid:]
}

func splitStringSlice(s []string) ([]string, []string) {
    mid := len(s)/2
    return s[:mid], s[mid:]
}
```
In Go 1.18 however, support for [generics ](https://blog.boot.dev/golang/how-to-use-golangs-generics/) was released, effectively solving this problem!

 - Type Parameters
Put simply, generics allow us to use variables to refer to specific types. This is an amazing feature because it allows us to write abstract functions that drastically reduce code duplication.
```
func splitAnySlice[T any](s []T) ([]T, []T) {
    mid := len(s)/2
    return s[:mid], s[mid:]
}
```
In the example above, `T` is the name of the type parameter for the `splitAnySlice` function, and we've said that it must match the `any` constraint, which means it can be anything. This makes sense because the body of the function *doesn't care* about the types of things stored in the slice.
```
firstInts, secondInts := splitAnySlice([]int{0, 1, 2, 3})
fmt.Println(firstInts, secondInts)
```

# Why Generics?
 - Generics Reduce Repetitive Code
You should care about generics because they mean you don't have to write as much code! It can be frustrating to write the same logic over and over again, just because you have some underlying data types that are slightly different.

- Generics Are Used More Often in Libraries and Packages
Generics give Go developers an elegant way to write amazing utility packages. While you will see and use generics in application code, I think it will be much more common to see generics used in libraries and packages. Libraries and packages contain importable code intended to be used in many applications, so it makes sense to write them in a more abstract way. Generics are often the way to do just that!

 - Why Did It Take So Long to Get Generics?
Go places an emphasis on simplicity. In other words, Go has purposefully left out many features to provide its best feature: being simple and easy to work with.
According to historical data from Go [surveys ](https://go.dev/blog/survey2020-results), Go’s lack of generics has always been listed as one of the top three biggest issues with the language. At a certain point, the drawbacks associated with the lack of a feature like generics justify adding complexity to the language.

# Constraints
Sometimes you need your generic function to know *something* about the types it operates on. The example we used in the first exercise didn't need to know *anything* about the types in the slice, so we used the built-in `any` constraint:
```
func splitAnySlice[T any](s []T) ([]T, []T) {
    mid := len(s)/2
    return s[:mid], s[mid:]
}
```
Constraints are just interfaces that allow us to write generics that only operate within the constraints of a given interface type. In the example above, the `any` constraint is the same as the empty interface because it means the type in question can be anything.

# Creating a Custom Constraint
Let's take a look at the example of a `concat` function. It takes a slice of values and concatenates the values into a string. This should work with *any type that can represent itself as a string*, even if it's not a string under the hood. For example, a `user` struct can have a `.String()` that returns a string with the user's name and age.
```
type stringer interface {
    String() string
}

func concat[T stringer](vals []T) string {
    result := ""
    for _, val := range vals {
        // this is where the .String() method
        // is used. That's why we need a more specific
        // constraint instead of the any constraint
        result += val.String()
    }
    return result
}
```

# Interface Type Lists
When generics were released, a new way of writing interfaces was also released at the same time! Traditional interfaces in Go are *method-based*: a type satisfies an interface if it has the required methods.
With generics, we also got *type-set (type-list)* interfaces. Instead of listing methods, they list the concrete (or underlying) types that are allowed. These are mostly used as *constraints on type parameters*.
For example, to use `<` and `>` on a type parameter `T`, the compiler must know `T` is ordered. A type-list interface spells out exactly which types count as ordered:
```
// Ordered matches any type that supports <, <=, >, and >=.
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
        ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr |
        ~float32 | ~float64 |
        ~string
}

// Because T is constrained by Ordered, the compiler knows
// that < is valid for any T used with this function.
func Min[T Ordered](a, b T) T {
    if a < b {
        return a
    }
    return b
}
```

# Parametric Constraints
Your interface definitions, which can later be used as constraints, can accept type [parameters ](https://go.dev/tour/generics/1) as well.
```
// The store interface represents a store that sells products.
// It takes a type parameter P that represents the type of products the store sells.
type store[P product] interface {
	Sell(P)
}

type product interface {
	Price() float64
	Name() string
}

type book struct {
	title  string
	author string
	price  float64
}

func (b book) Price() float64 {
	return b.price
}

func (b book) Name() string {
	return fmt.Sprintf("%s by %s", b.title, b.author)
}

type toy struct {
	name  string
	price float64
}

func (t toy) Price() float64 {
	return t.price
}

func (t toy) Name() string {
	return t.name
}

// The bookStore struct represents a store that sells books.
type bookStore struct {
	booksSold []book
}

// Sell adds a book to the bookStore's inventory.
func (bs *bookStore) Sell(b book) {
	bs.booksSold = append(bs.booksSold, b)
}

// The toyStore struct represents a store that sells toys.
type toyStore struct {
	toysSold []toy
}

// Sell adds a toy to the toyStore's inventory.
func (ts *toyStore) Sell(t toy) {
	ts.toysSold = append(ts.toysSold, t)
}

// sellProducts takes a store and a slice of products and sells
// each product one by one.
func sellProducts[P product](s store[P], products []P) {
	for _, p := range products {
		s.Sell(p)
	}
}

func main() {
	bs := bookStore{
		booksSold: []book{},
	}

    // By passing in "book" as a type parameter, we can use the sellProducts function to sell books in a bookStore
	sellProducts[book](&bs, []book{
		{
			title:  "The Hobbit",
			author: "J.R.R. Tolkien",
			price:  10.0,
		},
		{
			title:  "The Lord of the Rings",
			author: "J.R.R. Tolkien",
			price:  20.0,
		},
	})
	fmt.Println(bs.booksSold)

    // We can then do the same for toys
	ts := toyStore{
		toysSold: []toy{},
	}
	sellProducts[toy](&ts, []toy{
		{
			name:  "Lego",
			price: 10.0,
		},
		{
			name:  "Barbie",
			price: 20.0,
		},
	})
	fmt.Println(ts.toysSold)
}
```

# Naming Generic Types
Let's look at this simple example again:
```
func splitAnySlice[T any](s []T) ([]T, []T) {
    mid := len(s)/2
    return s[:mid], s[mid:]
}
```
Remember, `T` is just a variable name, We could have named the type parameter *anything*. `T` happens to be a fairly common convention for a type variable, similar to how `i` is a convention for index variables in loops. This is just as valid:
```
func splitAnySlice[MyAnyType any](s []MyAnyType) ([]MyAnyType, []MyAnyType) {
    mid := len(s)/2
    return s[:mid], s[mid:]
}
```

# Generic Structs
A `generic struct`[https://go.dev/tour/generics/2] lets us reuse the same fields with different types:
```
type batch[T any] struct {
	items []T
	owner string
}
```
Just like a generic function, the struct declares a type parameter in square brackets. Here, `T` determines what goes in the `items` slice.

To use the struct, supply a type argument:
```
names := batch[string]{
	items: []string{"Ada", "Grace"},
	owner: "Elrond",
}
counts := batch[int]{
	items: []int{100, 250, 500},
	owner: "Elros",
}
```
`names.items` is a `[]string`, and `counts.items` is a `[]int`. We wrote one definition, but Go still checks the types of the values we put in each batch. Trying to put an `int` in `names.items` won't compile.

Unlike generic function calls, *generic struct literals* need **explicit type arguments**: they can't be inferred. That said, the argument can be a type parameter that's already in scope. For example, inside a generic function, we can create a new `batch[T]`.

#Generic Methods

You can also make `generic methods`[https://go.dev/doc/go1.27#language] on non-generic structs in Go 1.27. Say we have this `repeater` struct:
```
type repeater struct {
	count int
}
```
It has a `Repeat` method that creates a new slice with `count` instances of the given value:
```
func (r repeater) Repeat[T any](value T) []T {
	result := make([]T, r.count)
	for i := range result {
		result[i] = value
	}
	return result
}
```
Now we can reuse it to create slices of different types:

```
r := repeater{count: 3}
fmt.Println(r.Repeat("Go"))
// [Go Go Go]
fmt.Println(r.Repeat(42))
// [42 42 42]
```
The struct isn't generic, only the method is!

# Generic Methods and Interfaces

Our `repeater` repeats strings, so you'd expect it to satisfy this interface:
```
type stringRepeater interface {
	Repeat(string) []string
}
```
Let's try it:
```
r := repeater{count: 3}
fmt.Println(r.Repeat("Go"))
// [Go Go Go]

var words stringRepeater = r
// doesn't compile
```
The call works, but the assignment doesn't! `Repeat[T any](T) []T` doesn't match `Repeat(string) []string`. Go infers type arguments for calls, not for implementing interfaces.

Fix the Type on the Struct
Move the type parameter to the struct:

type typedRepeater[T any] struct {
	count int
}

func (r typedRepeater[T]) Repeat(value T) []T {
	result := make([]T, r.count)
	for i := range result {
		result[i] = value
	}
	return result
}

The receiver's [T] brings the struct's type parameter into scope. The method declares none of its own, so typedRepeater[string] has the required Repeat(string) []string method:

var words stringRepeater = typedRepeater[string]{count: 3}
fmt.Println(words.Repeat("Go"))
// [Go Go Go]

An interface can have type parameters too, but its methods can't declare their own.

# Lack of Enums
My least favorite part of Go? Glad you asked. It's Go's lack of [enums ](https://en.wikipedia.org/wiki/Enumerated_type), sum [types ](https://en.wikipedia.org/wiki/Algebraic_data_type), tagged [unions ](https://en.wikipedia.org/wiki/Tagged_union), etc. Compared to other statically typed languages like Rust, TypeScript or OCaml, Go's type system just isn't as powerful. It's more similar to C's type system than it is to Rust's. It's more concerned with simplicity than it is with expressiveness.

 - Error Handling
In Rust, like Go, errors are just values. In Go, we write something like this:
```
user, err := getUser()
if err != nil {
    return fmt.Errorf("failed to get user: %w", err)
}
// do something with user
```
In Rust, we can do something like this:
```
let user_result = get_user();
let user = match user_result {
    Ok(user) => user,
    Err(error) => return Err(format!("failed to get user: {}", error)),
};
```
In Rust, the `get_user` function returns a `Result` [https://doc.rust-lang.org/std/result/enum.Result.html] type: a type that is either an `Ok` or an `Err`. The compiler *forces* the developer to handle the error case before they can continue with the happy path (using the user data).
In Go, the developer can choose to happily ignore the error value if they choose and use the user data, even if it's invalid (probably `nil` or an empty struct).

# Type Definitions
For all its faults, TypeScript does have a pretty incredible type system. Here's one of the things it can do that I often miss in Go:
```
type sendingChannel = "email" | "sms" | "phone";

function sendNotification(ch: sendingChannel, message: string) {
  // send the message
}
```
This `sendingChannel` type that we've created is a union [type ](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types). It can *only be one of the three strings* that we've defined. That means when a developer calls `sendNotification()` they can't accidentally pass an invalid `sendingChannel` like "slack" or even a misspelled "emil". The TypeScript compiler will catch that mistake at compile time.

In Go, we don't have these nice things. We embrace the `Grug` [https://grugbrain.dev/] mentality. The closest thing we have to a union type is a `type definition` [https://go.dev/ref/spec#Type_definitions]:
```
type sendingChannel string

const (
    Email sendingChannel = "email"
    SMS   sendingChannel = "sms"
    Phone sendingChannel = "phone"
)

func sendNotification(ch sendingChannel, message string) {
    // send the message
}
```
It's a bit safer than using a plain old string in Go, but it's not completely safe. Go will stop us from doing this:
```
sendingCh := "slack"
sendNotification(sendingCh, "hello") // string is not sendingChannel
```
But it *will not stop* us from doing this:
```
// "slack" is automatically implied as a sendingChannel
sendNotification("slack", "hello")
```
And *will also not stop* us from doing this:
```
sendingCh := "slack"
convertedSendingCh := sendingChannel(sendingCh)
sendNotification(convertedSendingCh, "hello")
```
The `sendingChannel` type is just a wrapper for `string`, and because we made some constants of that type, most developers will just use those constants: we've made it easy to do the right thing. That said, Go still doesn't force us to do the right thing like TypeScript does.

# Iota
Go has a language feature, that when used with a type definition (and if you squint really hard), kinda looks like an enum (but it's not). It's called `iota`.
```
type sendingChannel int

const (
    Email sendingChannel = iota
    SMS
    Phone
)
```
The `iota` keyword is a special keyword in Go that creates a sequence of numbers. It starts at 0 and increments by 1 for each constant in the `const` block. So in the example above, Email is 0, SMS is 1, and Phone is 2.

Go developers sometimes use `iota` to create a sequence of constants to represent a set of related values, much like you would with an enum in other languages. But remember, *it's not an enum. It's just a sequence of numbers*.

# Go Proverbs
Similar to the Zen of [Python ](https://peps.python.org/pep-0020/) that we covered in the "Learn Python" course, the Go [Proverbs ](https://go-proverbs.github.io/) are a beautiful collection of wise words from Rob Pike, one of Go's creators.

 - Don't communicate by sharing memory, share memory by communicating.
 - Concurrency is not parallelism.
 - Channels orchestrate; mutexes serialize.
 - The bigger the interface, the weaker the abstraction.
 - Make the zero value useful.
 - interface{} says nothing.
 - Gofmt's style is no one's favorite, yet gofmt is everyone's favorite.
 - A little copying is better than a little dependency.
 - Syscall must always be guarded with build tags.
 - Cgo must always be guarded with build tags.
 - Cgo is not Go.
 - With the unsafe package there are no guarantees.
 - Clear is better than clever.
 - Reflection is never clear.
 - Errors are values.
 - Don't just check errors, handle them gracefully.
 - Design the architecture, name the components, document the details.
 - Documentation is for users.
 - Don't panic.

Watch Gopherfest 2015 Go Proverbs with Rob [Pike ](https://www.youtube.com/watch?v=PAAkCSZUG1c&ab_channel=TheGoProgrammingLanguage).