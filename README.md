LumoLang is a lightweight scripting language designed to be simple yet powerful. It allows you to write scripts with Python-like syntax and run them using a custom interpreter. The language supports variables, input/output, conditionals, loops, functions, exception handling, and pattern matching. It includes built-in functions for common operations such as string manipulation, list and dictionary handling, mathematics, and random number generation. LumoLang is ideal for learning programming concepts, quick scripting tasks, and experimenting with a small, self-contained language. The syntax is designed to be readable, concise, and consistent, using keywords like vr for variables, out for printing, inp for input, lum for functions, and loop/floop for iteration.

Examples of usage in LumoLang:

Variable declaration and printing:
vr x = 10
out x

Input from user:
vr name = inp "Enter your name: "
out "Hello, " + name

Conditional statements:
vr x = 5
if x > 10 {
out "Greater than 10"
} elif x == 10 {
out "Equal to 10"
} else {
out "Less than 10"
}

While loop:
vr i = 0
loop i < 5 {
out i
i = i + 1
}

For loop:
floop item in [1,2,3,4] {
out item
}

Function definition and call:
lum add(a, b) {
return a + b
}
vr sum = add(5, 7)
out sum

Exception handling:
try {
vr x = 1 / 0
} catch {
out "Division by zero!"
}

Pattern matching:
vr x = 2
match x {
case 1 { out "One" }
case 2 { out "Two" }
_ { out "Other" }
}

Lists and dictionaries:
vr myList = [10, 20, 30]
vr myDict = {"name": "Alice", "age": 30}
out len(myList)
out keys(myDict)

Boolean logic and ternary expressions:
vr a = true
vr b = false
out a and b
vr max = (10 > 5) ? 10 : 5
out max
