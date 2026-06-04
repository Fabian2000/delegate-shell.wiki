# Getting Started

This page gives you a quick tour of Delegate Shell. After reading it, you will understand the core concepts and be ready to write your first scripts.

## Running dgsh

```dgsh
# Run a script file
dgsh script.dgsh

# Run a compiled bytecode file
dgsh script.dgbc

# Execute a one-liner
dgsh -c 'println!!("Hello!")'

# Start the interactive REPL
dgsh
```

The REPL provides syntax highlighting, tab completion, and persistent history. It loads `~/.config/dgsh/init.dgsh` on startup if present.

### CLI Flags

| Flag | Effect |
| --- | --- |
| `-c '<code>'` | Execute a code string |
| `-migrate <file>` | Convert a Bash script to dgsh (experimental) |
| `--vm` | Force bytecode VM execution |
| `--jit` | Force JIT compilation |
| `--tw` | Force tree-walk interpretation |
| `--compile <file>` | Compile to standalone native binary |
| `--compile exe <file>` | Same as `--compile` (explicit) |
| `--compile bc <file>` | Compile to bytecode file (.dgbc) |
| `--debug` | Force TreeWalk with interactive stepping |
| `--version` / `-v` | Show version |
| `--help` / `-h` | Show help |

## Hello World

```dgsh
println!!("Hello, World!")
```

No boilerplate, no imports, no semicolons.

## Variables

Variables are created by assignment. No keywords needed.

```dgsh
name = "Alice"
age = 30
pi = 3.14
active = true
```

Variables are **typed at first assignment**. You cannot change the type later:

```dgsh
x = 42
x = 100      # OK; still an int
x = "hello"  # ERROR; x is already typed as int
```

To reuse a variable name with a different type, erase it first with `free`. This removes the variable as if it was never declared:

```dgsh
x = 42
free x
x = "hello"  # OK
```

### Dynamic Variables

The `dyn` keyword marks a variable whose type cannot be determined statically. At runtime, the type is set on first assignment and stays fixed, just like normal variables. `dyn` is a marker for future static analysis tools.

```dgsh
dyn x = from_json(data)   # type depends on the JSON content
```

### Type Annotations

You can annotate variables with explicit types. The inference priority is: annotation, then body, then call-site.

```dgsh
count: int = 0
name: string = "Alice"
```

**Code is case-sensitive.** `name` and `Name` are different variables. Keywords (`if`, `while`, `return`, etc.) are case-insensitive.

```dgsh
name = "Alice"
println(name)      # prints "Alice"
println(Name)      # error: Undefined variable: 'Name'
```

## Functions

Functions are defined by writing their name followed by an indented block. No `def`, `fn`, or `function` keyword.

```dgsh
greet(name)
    println("Hello, {name}!")

greet("World")     # prints "Hello, World!"
```

The rule is simple: if a deeper indentation follows, it is a definition. Otherwise, it is a call.

```dgsh
# Definition (indented block follows)
add(a, b)
    return a + b

# Call (no indented block)
result = add(3, 4)
println("{result}")    # prints "7"
```

### Type Annotations on Functions

Parameters and return types can be annotated:

```dgsh
add(a: int, b: int): int
    return a + b
```

Use `dyn` on parameters or return types to accept different types per call:

```dgsh
identity(dyn x)
    dyn return x
```

### Optional Parameters

Wrap a parameter name in angle brackets to make it optional. Check whether it was provided with `<param>`:

```dgsh
greet(name, <title>)
    if <title>
        println("Hello, {title} {name}!")
    else
        println("Hello, {name}!")

greet("Alice")              # prints "Hello, Alice!"
greet("Alice", "Dr.")       # prints "Hello, Dr. Alice!"
```

## Running External Programs

Every external program is called like a function. The result is always an object with `status`, `out`, and `err`:

```dgsh
result = git("status")
println(result.out)          # stdout
println(result.err)          # stderr
println(str(result.status))  # exit code
```

Use `run(@executable())` to run interactive programs that need stdin/stdout access.

## Function Resolution (`!` and `!!`)

When you call a function, dgsh looks for it in this order:

| Syntax | Search Order |
| --- | --- |
| `fn()` | alias, then executable, then your function, then builtin |
| `fn!()` | your function, then builtin (skip executables) |
| `fn!!()` | builtin only |

This matters when names collide. For example, `ls` exists as both an executable and a builtin:

```dgsh
ls()       # runs /usr/bin/ls, returns CommandResult
ls!!()     # runs the built-in ls, returns structured list of objects
```

## Strings

**Regular strings** use double quotes and support interpolation with `{}`:

```dgsh
name = "Alice"
println("Hello, {name}!")   # prints "Hello, Alice!"
```

**Raw strings** use single quotes with no interpolation:

```dgsh
println('Hello, {name}!')   # prints "Hello, {name}!" literally
```

**Multiline strings** use triple quotes:

```dgsh
sql = """
SELECT *
FROM users
WHERE active = true
"""
```

## Lists

```dgsh
fruits = ["apple", "banana", "cherry"]
println(fruits[0])     # prints "apple"

push(fruits, "date")   # adds to the list in-place
println(str(len(fruits)))   # prints "4"
```

Lists are **mutable**. `push`, `pop`, `insert`, and `remove` modify the list directly.

## Objects

```dgsh
person = { name = "Alice", age = 30 }
println(person.name)        # prints "Alice"
println(str(person.age))    # prints "30"
```

Shorthand when variable names match field names:

```dgsh
name = "Alice"
age = 30
person = { name, age }   # same as { name = "Alice", age = 30 }
```

Objects use **structural typing**: two objects are type-compatible when their field names and field types match.

## Control Flow

### If / Else

```dgsh
x = 10
if x > 5
    println("big")
else
    println("small")
```

### For Loops

```dgsh
for fruit in ["apple", "banana", "cherry"]
    println(fruit)

for i in 1..5
    println(str(i))   # prints 1, 2, 3, 4, 5
```

Ranges are inclusive on both ends.

### While Loops

```dgsh
count = 0
while count < 5
    println(str(count))
    count++
```

## One-Liners

Use `;` as a newline and `:` as an indent:

```dgsh
if x > 5; :println("big"); else; :println("small")
```

## Send (`->`)

The send operator passes a result to the next function. It replaces traditional pipes:

```dgsh
git("log", "--oneline") -> println($out)
```

`$` refers to the entire sent value. You can also access specific fields:

```dgsh
git("status") -> println($out)         # stdout only
git("status") -> println($err)         # stderr only
git("status") -> println(str($status)) # exit code only
```

## Error Handling

By default, errors crash the script immediately. Use `?=` to catch them:

```dgsh
# This crashes if the file does not exist:
content = read("missing.txt")

# This catches the error:
content? = read("missing.txt")
if content?
    println(content)
else
    println(content?.error)
```

You can throw your own errors:

```dgsh
validate(x)
    if x < 0
        throw "x must be positive"
    return x * 2
```

## Safe Send (`?>`)

`->` crashes on error. `?>` stops the chain and returns the error:

```dgsh
result? = fetch_data() ?> parse($) ?> transform($)
if result?
    println(result)
else
    println("Failed: " + result?.error)
```

## Lambda References (`@`)

`@fn` creates a reference to a function without calling it. `@fn(args)` creates a reference with bound arguments:

```dgsh
ref = @println
ref("Hello!")    # calls println("Hello!")

# With bound arguments
greeter = @println("Hello!")
greeter()        # calls println("Hello!")
```

A lambda can either have bound arguments or receive arguments at call time, not both.

## Threads

```dgsh
t1 = thread(@http_get("https://api1.example.com"))
t2 = thread(@http_get("https://api2.example.com"))

r1 = wait(t1)
r2 = wait(t2)
```

For shared state between threads, use the `atomic` keyword:

```dgsh
counter = atomic 0
t = thread(@worker(counter))
# counter is shared, not copied
```

## Enums and Match

`match` works with enums, strings, ints, and bools. `default` handles all unmatched cases:

```dgsh
enum Color
    RED
    GREEN
    BLUE

c = Color.RED

match c
    Color.RED
        println("red")
    Color.GREEN
        println("green")
    default
        println("other")
```

```dgsh
x = 2
match x
    1
        println("one")
    2
        println("two")
    default
        println("other")
```

## Debugging

The `debugger()` builtin is always available regardless of access level. Call it anywhere to pause execution:

```dgsh
x = compute_something()
debugger()   # pauses here; inspect variables
process(x)
```

Run with `--debug` to enable interactive stepping. The debugger shows source context, variable values, and the call stack.

## What is Next?

- Read the **[Language Reference](Language-Reference)** for complete documentation of every feature
- Browse the **[System Functions](System-Functions)** to see all built-in functions
- Check out **[Examples](Examples)** for real-world scripts
