# Language Reference

Complete reference for the Delegate Shell (dgsh) language.

---

## Table of Contents

- [Variables and Types](#variables-and-types)
- [Type Annotations](#type-annotations)
- [The dyn Keyword](#the-dyn-keyword)
- [Operators](#operators)
- [Strings](#strings)
- [Lists](#lists)
- [Objects](#objects)
- [Functions](#functions)
- [Function Resolution](#function-resolution)
- [Optional Parameters](#optional-parameters)
- [Lambda References](#lambda-references)
- [Control Flow](#control-flow)
- [Match](#match)
- [Error Handling](#error-handling)
- [Enums](#enums)
- [Send Operators](#send-operators)
- [Import](#import)
- [Alias](#alias)
- [Use](#use)
- [Free](#free)
- [Atomic](#atomic)
- [Scope](#scope)
- [Debugger](#debugger)
- [One-Liner Syntax](#one-liner-syntax)
- [External Programs](#external-programs)
- [Teach (FFI)](#teach-ffi)
- [Unsafe](#unsafe)
- [Void](#void)
- [Events](#events)
- [Threads](#threads)
- [Comments and Shebang](#comments-and-shebang)
- [Operator Precedence](#operator-precedence)

---

## Variables and Types

Variables are created by assignment. No declaration keyword is needed.

```dgsh
name = "Alice"
count = 0
ratio = 3.14
active = true
```

Variables are typed at first assignment. The type cannot change unless the variable is freed first.

```dgsh
x = 42
x = 100        # OK -- int to int
x = "hello"    # ERROR -- int to string
```

### Supported Types

| Type | Example | Description |
| --- | --- | --- |
| `int` | `42`, `0xFF`, `0b1010`, `0o77` | 64-bit signed integer |
| `float` | `3.14` | 64-bit floating point |
| `string` | `"hello"` | Text (immutable, reference-counted) |
| `bool` | `true`, `false` | Boolean |
| `list` | `[1, 2, 3]` | Mutable ordered collection |
| `object` | `{ name = "Alice" }` | Key-value structure, structural typing |
| `lambda` | `@println` | Function reference |
| `handle` | `<handle 0x...>` | Opaque C pointer from teach/FFI |
| `void` | (no value) | Null / empty value |

Additional runtime types: `result` (from external commands, with fields `status`, `out`, `err`), `bytes` (from `to_bytes()`), `thread` (from `thread()`), `filehandle` (from `open_file()`), `atomic` (from `atomic`).

### Numeric Literals

Integers support different bases and underscores for readability:

```dgsh
decimal = 1_000_000
hex = 0xFF
binary = 0b10101010
octal = 0o777
```

### Type Checking and Conversion

```dgsh
type(42)          # "int"
type("hello")     # "string"
type([1, 2])      # "list"

str(42)           # "42"
int("42")         # 42
float("3.14")     # 3.14
bool(0)           # false
bool(1)           # true
```

### Type-Strict Comparisons

Comparisons between different types are an error:

```dgsh
1 == 1            # true
1 == "1"          # ERROR -- type mismatch: int vs string
str(1) == "1"     # true
```

### Case Sensitivity

All identifiers are case-sensitive. `name` and `Name` are different variables. Keywords (`if`, `while`, `return`, `for`, `match`, etc.) are case-insensitive.

```dgsh
name = 10
println(str(name))    # prints "10"
println(str(Name))    # error: Undefined variable: 'Name'
```

---

## Type Annotations

Type annotations go on the left side of an assignment (the declaration), never on the right side (the value).

```dgsh
x: int = 42
name: string = "Alice"
active: bool = true
ratio: float = 3.14
items: list = [1, 2, 3]
```

Annotations are enforced at assignment time. Assigning a value that does not match the declared type is an error:

```dgsh
x: int = "hello"    # ERROR -- expected int, got string
```

### Function Parameter Annotations

Parameters and return types can be annotated:

```dgsh
add(a: int, b: int): int
    return a + b

greet(name: string): void
    println("Hello, {name}!")
```

### Object Shape Annotations

Object types can specify their expected field structure:

```dgsh
p: { name: string, age: int } = { name = "Alice", age = 30 }
```

This enables structural typing. Any object with matching field names and types satisfies the annotation.

---

## The dyn Keyword

`dyn` marks a value whose type is determined at the point of assignment. Once assigned, the type is fixed. The difference to normal variables: a `dyn` parameter gets a fresh assignment on every function call, so each call can pass a different type. But within that call, the type is locked.

### dyn Variables

```dgsh
dyn x = from_json(data)   # type depends on JSON content at runtime
```

At runtime, `dyn` variables behave identically to normal variables. The type is locked after first assignment.

### dyn Parameters

```dgsh
log_value(dyn val)
    println(str(val))

log_value(42)
log_value("hello")
log_value([1, 2])
```

Each call assigns a fresh value to a `dyn` parameter, so different calls can pass different types. Within the function body, the parameter has a concrete type. `dyn` and a type annotation on the same parameter are incompatible.

### dyn Return

Each call to a function with `dyn return` can return a different type. The returned value still has a concrete type; the caller decides how to handle it.

```dgsh
parse(input: string)
    if input == "true"
        dyn return true
    if input == "42"
        dyn return 42
    dyn return input
```

All returns in a function must be either all `dyn return` or all plain `return`. Mixing the two is an error.

---

## Operators

### Arithmetic

| Operator | Description | Example |
| --- | --- | --- |
| `+` | Addition / string concatenation | `1 + 2` gives `3` |
| `-` | Subtraction | `5 - 3` gives `2` |
| `*` | Multiplication | `4 * 3` gives `12` |
| `/` | Division | `10 / 3` gives `3` |
| `%` | Modulo | `10 % 3` gives `1` |
| `**` | Exponentiation (right-associative) | `2 ** 10` gives `1024` |

### Comparison

| Operator | Description |
| --- | --- |
| `==` | Equal (type-strict) |
| `!=` | Not equal (type-strict) |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less or equal |
| `>=` | Greater or equal |

### Logical

| Operator | Description |
| --- | --- |
| `&&` | Logical AND (short-circuit) |
| `\|\|` | Logical OR (short-circuit) |
| `!` | Logical NOT (prefix) |

### Bitwise

| Operator | Description |
| --- | --- |
| `&` | Bitwise AND |
| `\|` | Bitwise OR |
| `^` | Bitwise XOR |
| `~` | Bitwise NOT (prefix) |
| `<<` | Left shift |
| `>>` | Right shift |

### Assignment

| Operator | Description |
| --- | --- |
| `=` | Assign |
| `+=` | Add and assign |
| `-=` | Subtract and assign |
| `*=` | Multiply and assign |
| `/=` | Divide and assign |
| `%=` | Modulo and assign |
| `**=` | Exponentiate and assign |
| `&=` | Bitwise AND and assign |
| `\|=` | Bitwise OR and assign |
| `^=` | Bitwise XOR and assign |
| `<<=` | Left shift and assign |
| `>>=` | Right shift and assign |

### Error-Tolerant Assignment

`?=` catches errors instead of crashing. See [Error Handling](#error-handling).

```dgsh
result? = risky_function()
```

### Increment and Decrement

`++` and `--` work as both expressions and statements, in both prefix and postfix position.

```dgsh
x = 5
y = x++    # y is 5, x is 6 (post-increment returns old value)
z = ++x    # z is 7, x is 7 (pre-increment returns new value)
x--        # x is 6
--x        # x is 5
```

### String Concatenation

The `+` operator concatenates strings:

```dgsh
greeting = "Hello, " + "World!"    # "Hello, World!"
```

---

## Strings

### Double-Quoted Strings

Double-quoted strings support string interpolation with `{var}` and escape sequences:

```dgsh
name = "World"
println("Hello, {name}!")    # Hello, World!
println("Tab:\there")        # Tab:    here
println("Newline:\nhere")    # two lines
```

**Escape sequences:**

| Sequence | Meaning |
| --- | --- |
| `\n` | Newline |
| `\t` | Tab |
| `\r` | Carriage return |
| `\\` | Literal backslash |
| `\"` | Literal double quote |
| `\{` | Literal `{` (suppress interpolation) |
| `\}` | Literal `}` |

### Single-Quoted (Raw) Strings

Single-quoted strings have no interpolation and no escape processing (except `\'` and `\\`):

```dgsh
println('Hello, {name}!')    # prints: Hello, {name}!
println('C:\Users\test')     # prints: C:\Users\test
```

### Multiline Strings

Triple-quoted strings preserve newlines and support interpolation:

```dgsh
query = """
SELECT *
FROM users
WHERE name = '{name}'
"""
```

The leading newline after `"""` is skipped, and the trailing newline before the closing `"""` is trimmed.

### Tilde Expansion

`~` in strings expands to the home directory:

```dgsh
path = "~/documents"
# expands to /home/user/documents
```

---

## Lists

Lists are mutable, ordered collections. They can span multiple lines:

```dgsh
items = [1, 2, 3]
items[0]              # 1
items[2]              # 3

urls = [
    "https://example.com/a",
    "https://example.com/b",
    "https://example.com/c"
]
```

### Index Assignment

```dgsh
items = [10, 20, 30]
items[1] = 99         # items is now [10, 99, 30]
```

### Mutation

```dgsh
items = [1, 2, 3]
push(items, 4)        # [1, 2, 3, 4]
pop(items)            # returns 4, items is [1, 2, 3]
insert(items, 1, 99)  # [1, 99, 2, 3]
remove(items, 0)      # returns 1, items is [99, 2, 3]
```

### Ranges

The `..` operator creates an inclusive range on both ends:

```dgsh
nums = 1..5           # [1, 2, 3, 4, 5]
```

The `range()` function provides more control:

```dgsh
range(0, 10)          # [0, 1, 2, ..., 10]
range(0, 10, 2)       # [0, 2, 4, 6, 8, 10]
range(10, 0, -1)      # [10, 9, 8, ..., 0]
```

### Trailing Commas

Trailing commas after the last element are allowed:

```dgsh
items = [
    "apple",
    "banana",
    "cherry",
]
```

---

## Objects

Objects are key-value structures with structural typing. They can span multiple lines:

```dgsh
person = { name = "Alice", age = 30 }
person.name           # "Alice"
person.age            # 30

config = {
    host = "0.0.0.0",
    port = 8080,
    tls = {
        enabled = true,
        cert = "/etc/ssl/cert.pem"
    }
}
```

### Field Assignment

```dgsh
person = { name = "Alice", age = 30 }
person.age = 31       # update a field
```

### Shorthand

When variable names match field names:

```dgsh
name = "Alice"
age = 30
person = { name, age }   # same as { name = "Alice", age = 30 }
```

### Structural Typing

Objects are typed structurally. If two objects have the same fields with the same types, they are compatible. There is no nominal class or interface system.

```dgsh
p: { name: string, age: int } = { name = "Alice", age = 30 }
```

Any object with at least those fields at those types satisfies the constraint.

### Checking and Merging

```dgsh
has(person, "name")    # true
has(person, "email")   # false

a = { x = 1, y = 2 }
b = { y = 3, z = 4 }
c = merge(a, b)        # { x = 1, y = 3, z = 4 }
```

---

## Functions

### Definition

A function is defined by writing its name with parameters, followed by an indented body. If a deeper indentation follows the signature, it is a definition. If not, it is a call.

```dgsh
add(a, b)
    return a + b

add(1, 2)    # call -- returns 3
```

### Return Values

`return` is required to return a value. A function without `return` returns `void`.

```dgsh
multiply(a, b)
    return a * b

log(msg)
    println("[LOG] {msg}")
    # returns void
```

Assigning a void result to a variable is an error:

```dgsh
x = log("test")   # ERROR -- log returns void
```

### Return Type Enforcement

The outermost `return` statement defines the function's return type. All other returns must match:

```dgsh
classify(x)
    if x < 0
        return "negative"
    if x == 0
        return "zero"
    return "positive"     # defines the type: string
```

If there is no outermost return (only returns inside branches), the first return encountered defines the type.

### Typed Parameters and Return

```dgsh
add(a: int, b: int): int
    return a + b

format_name(first: string, last: string): string
    return first + " " + last
```

---

## Function Resolution

dgsh has multiple layers of function lookup. The `!` and `!!` modifiers control where the search starts.

| Syntax | Resolution Order |
| --- | --- |
| `fn()` | alias > exe > user > builtin (normal) |
| `fn!()` | user > builtin (own-first, skips alias and exe) |
| `fn!!()` | builtin only |

If a function is not found at any level, it is a runtime error.

### Example: Name Collision

```dgsh
# "ls" exists as an external program and as a builtin
ls()        # runs /usr/bin/ls -- returns result { status, out, err }
ls!!()      # runs builtin ls -- returns list of objects

# Define your own ls
ls(path)
    return ls!!(path)

ls!("/home")    # runs YOUR ls function (own-first)
ls("/home")     # runs /usr/bin/ls (exe has priority in normal resolution)
ls!!("/home")   # runs builtin (skips your function and exe)
```

### Bubbling

The search always bubbles up from the starting level. `fn!()` starts at user-defined functions, and if not found there, checks builtins. It never goes back down to executables.

---

## Optional Parameters

Optional parameters are wrapped in angle brackets `<>`. They must come after all required parameters.

```dgsh
greet(name, <title>)
    if <title>
        println("Hello, {title} {name}!")
    else
        println("Hello, {name}!")

greet("Alice")            # Hello, Alice!
greet("Alice", "Dr.")     # Hello, Dr. Alice!
```

The `<param>` syntax inside the function body checks whether the optional parameter was provided. It evaluates to `true` if provided, `false` if not.

Optional parameters support type annotations and `dyn`:

```dgsh
connect(host: string, <port: int>, <dyn options>)
    if <port>
        println("Connecting to {host}:{str(port)}")
    else
        println("Connecting to {host}:80")
```

---

## Lambda References

### Unbound Lambdas

`@fn` creates a reference to a function without calling it:

```dgsh
ref = @println
ref("Hello!")          # calls println("Hello!")
```

### Bound Lambdas

`@fn(args)` binds arguments. The function is not called until the lambda is invoked:

```dgsh
greeter = @println("Hello!")
greeter()              # calls println("Hello!")
```

If arguments are already bound, passing additional arguments is an error:

```dgsh
ref = @add(1, 2)
ref()                  # OK -- calls add(1, 2)
ref(3, 4)              # ERROR -- arguments already bound
```

You cannot mix unbound and bound forms. A lambda is either `@fn` (unbound) or `@fn(args)` (bound).

### Resolution Modifiers on Lambdas

Lambdas support `!` and `!!`:

```dgsh
ref = @ls!()           # reference to your own ls function
ref = @ls!!()          # reference to the builtin ls function
```

### Inline Lambdas

`@(params) expr` defines an anonymous function inline:

```dgsh
doubled = map([1, 2, 3], @(n) n * 2)
evens = filter([1, 2, 3, 4], @(n) n % 2 == 0)
total = reduce([1, 2, 3], @(a, b) a + b, 0)
```

The body is a single expression. For multi-line logic, define a named function and use `@name`.

### Lambdas with Collections

```dgsh
numbers = [1, 2, 3, 4, 5]

doubled = map(numbers, @(n) n * 2)
evens = filter(numbers, @(n) n % 2 == 0)
total = reduce(numbers, @(a, b) a + b, 0)
```

---

## Control Flow

### If / Else

```dgsh
if x > 10
    println("big")
else if x > 5
    println("medium")
else
    println("small")
```

**Truthiness rules:**

| Value | Truthy? |
| --- | --- |
| `true` | yes |
| `false` | no |
| `0` | no |
| Any other int | yes |
| `0.0` | no |
| Any other float | yes |
| `""` (empty string) | no |
| Any other string | yes |
| `[]` (empty list) | no |
| Any other list | yes |
| `void` | no |
| Everything else | yes |

### While

```dgsh
i = 0
while i < 10
    println(str(i))
    i++
```

### For..in

```dgsh
for item in [1, 2, 3]
    println(str(item))

for i in 1..10
    println(str(i))

for ch in "hello"
    println(ch)
```

### Break and Continue

```dgsh
for i in 1..100
    if i % 2 == 0
        continue        # skip even numbers
    if i > 20
        break           # exit loop
    println(str(i))
```

### Return

`return` exits the current function with a value. `return` without a value returns `void`.

```dgsh
find_first(items, target)
    for item in items
        if item == target
            return item
    return void
```

### Throw

`throw` raises an error. See [Error Handling](#error-handling).

```dgsh
validate(x)
    if x < 0
        throw "Value must be non-negative"
    return x
```

---

## Match

`match` compares a value against patterns. `default` is the catch-all case.

```dgsh
match x
    1
        println("one")
    2
        println("two")
    42
        println("the answer")
    default
        println("something else")
```

Works with enums:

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
    Color.BLUE
        println("blue")
    default
        println("unknown")
```

---

## Error Handling

### Default Behavior

Errors crash the script immediately:

```dgsh
content = read("nonexistent.txt")   # CRASH -- file not found
println("Never reached")
```

### Error-Tolerant Assignment (?=)

Adding `?` to the variable name catches the error instead of crashing:

```dgsh
content? = read("nonexistent.txt")  # no crash -- content holds the error

if content?                          # true if error, false if OK
    println(content?.error)          # access the error message
else
    println(content)
```

**Rules:**

- `x? = expr` catches errors into the variable
- `if x?` checks if the variable holds an error (true) or a value (false)
- `x?.error` accesses the error message string
- `x = expr` will crash if the right side throws an error

### Throwing Errors

`throw` signals an error from your own functions:

```dgsh
divide(a, b)
    if b == 0
        throw "Division by zero"
    return a / b

result? = divide(10, 0)
if result?
    println(result?.error)    # prints "Division by zero"
else
    println(str(result))
```

### Type Errors

Type errors are non-catchable. They always crash, even with `?=`:

```dgsh
x: int = 42
x? = "hello"   # type error -- crashes regardless of ?=
```

### External Functions (Executables) and Errors

External functions (executables) never throw. They always return a result object:

```dgsh
r = curl("https://nonexistent.example.com")
println(str(r.status))    # exit code
println(r.err)            # stderr output
```

---

## Enums

Enums define a set of named constants. Variants are auto-incrementing integers starting at 0.

```dgsh
enum Direction
    NORTH
    SOUTH
    EAST
    WEST
```

Access variants with dot notation:

```dgsh
dir = Direction.NORTH
println(str(dir))              # prints "0"
println(str(Direction.SOUTH))  # prints "1"
println(str(Direction.WEST))   # prints "3"
```

---

## Send Operators

### -> (Send)

The send operator passes the left-side result to the right side:

```dgsh
ls!!() -> filter($, @is_large) -> sort($) -> println($)
```

`$` refers to the entire sent value. Additional dollar references:

| Syntax | Meaning |
| --- | --- |
| `$` | Entire sent value |
| `$0`, `$1`, `$2` | List index access |
| `$fieldname` | Object field access |
| `$out`, `$err`, `$status` | Result object fields |

Use `$` explicitly to reference the sent value:

```dgsh
[3, 1, 2] -> sort!!($) -> println!!("{$}")
# prints: [1, 2, 3]
```

For external commands, the entire result object is sent (not just `.out`):

```dgsh
git("log", "--oneline") -> println($out)
git("status") -> println("Exit: {$status}")
```

### ?> (Safe Send)

Safe send stops the chain on error instead of crashing:

```dgsh
# -> crashes if any step fails
data = fetch() -> parse($) -> transform($)

# ?> stops and returns the error
data? = fetch() ?> parse($) ?> transform($)
if data?
    println(data)
else
    println("Pipeline failed: " + data?.error)
```

| Operator | On error |
| --- | --- |
| `->` | Crash (script stops) |
| `?>` | Stop chain, return error (catchable with `?`) |

---

## Import

`import` includes another dgsh file. The imported file executes in the current scope. Only files in the current directory or subdirectories are allowed.

```dgsh
import "utils.dgsh"
import "lib/helpers.dgsh"
```

Functions and variables defined in the imported file become available in the importing script.

---

## Alias

`alias` maps a call name to a specific executable string. Aliases are checked before all other resolution.

```dgsh
alias python = "python3.12"
python("script.py")    # runs python3.12 script.py
```

---

## Use

`use` makes executables from a specific path available by name.

```dgsh
# Single executable
use "/opt/tools/custom_tool"
custom_tool("--version")

# All executables in a directory
use "/opt/custom/bin/"

# With alias
use "/usr/local/bin/python3.12" as python
python("script.py")
```

`use` paths are shared across the runtime. Imported files and threads inherit all registered paths.

---

## Free

`free` erases a variable as if it was never declared. The memory is released and the name becomes available for reuse.

```dgsh
data = read("huge_file.txt")
# ... process data ...
free data     # memory freed, variable undefined
```

`free` is required to change a variable's type:

```dgsh
x = 42
free x
x = "now a string"    # OK -- x was freed
```

Accessing a variable after `free` without reassigning it is a runtime error.

---

## Atomic

`atomic` wraps a value for thread-safe sharing. Normal variables are copied when passed to threads. Atomic values are shared.

```dgsh
counter = atomic 0

increment(c)
    c = c + 1

t1 = thread(@increment(counter))
t2 = thread(@increment(counter))
wait(t1)
wait(t2)
println(str(counter))   # correctly shows 2
```

Atomic values are used like normal variables. Synchronization is handled automatically.

---

## Scope

Variables defined inside functions are released automatically when the function returns.

Inner scopes (if, while, for) share the parent scope. Variables created inside an if block or loop are visible in the enclosing function scope:

```dgsh
process()
    if true
        x = 42
    println(str(x))    # OK -- x is visible here
```

In the global scope, variables live until the script ends or until `free` is called.

---

## Debugger

`debugger()` is always available regardless of access level. It pauses execution and activates the interactive debugger.

```dgsh
x = 42
debugger()    # pauses here -- inspect variables, step through code
x = x + 1
```

The debugger supports stepping (step over, step into), inspecting variables, and viewing the call stack.

---

## One-Liner Syntax

`;` acts as a newline. `:` acts as one level of indentation.

```dgsh
# Multi-line
if x > 5
    println("big")
else
    println("small")

# One-liner equivalent
if x > 5; :println("big"); else; :println("small")
```

Function definitions:

```dgsh
greet(name); :println("Hello, {name}!")
```

Multiple colons stack for deeper nesting.

---

## External Programs

Any function name that does not resolve to an alias, user function, or builtin is treated as an external program call:

```dgsh
git("status")
docker("compose", "up", "-d")
curl("https://example.com")
```

The return value is always a result object:

```dgsh
result = git("status")
result.status    # exit code (int)
result.out       # stdout (string)
result.err       # stderr (string)
```

External functions (executables) never throw errors. They always return a result regardless of exit code.

### Dynamic Execution

```dgsh
path = which("python3")
result = exec(path, ["script.py", "--flag"])
```

To pass stdin data:

```dgsh
result = exec_in("grep", ["pattern"], "line1\nline2\nline3")
```

---

## Teach (FFI)

`teach` is the native FFI mechanism for calling C library functions. The syntax copies C header signatures directly, so you can paste prototypes from C documentation.

```dgsh
teach "RETURN_TYPE function_name(PARAMS)" from "library.so" [on "platform"] [as alias]
```

### Type Mapping

C types are automatically mapped to dgsh types:

| C Type | dgsh Type |
| --- | --- |
| `int` | int |
| `double` | float |
| `char*` / `const char*` | string |
| `void` | void |
| Unknown pointer (`T*`) | Typed handle |
| Double pointer (`T**`) | Output parameter |

### Platform Filtering

The optional `on` clause restricts a `teach` declaration to a specific platform. Valid values: `"linux"`, `"macos"`, `"windows"`. On other platforms the declaration is silently skipped.

### Renaming

The optional `as` clause gives the taught function a different name in dgsh.

### Examples

```dgsh
teach "int sqlite3_open(const char *filename, sqlite3 **ppDb)" from "libsqlite3.so.0" on "linux"
teach "int sqlite3_exec(sqlite3 *db, const char *sql, void *callback, void *arg, char **errmsg)" from "libsqlite3.so.0" on "linux"
teach "int sqlite3_close(sqlite3 *db)" from "libsqlite3.so.0" on "linux"

teach "double sin(double x)" from "libm.so.6" on "linux"
teach "double cos(double x)" from "libm.so.6" on "linux"
```

### Output Parameters and Handles

Double-pointer parameters (`T**`) are output parameters. Pass a variable to receive the value, or `void` to discard it:

```dgsh
db = void
unsafe sqlite3_open(":memory:", db)    # db receives the handle
unsafe sqlite3_exec(db, "SQL", void, void, void)
unsafe sqlite3_close(db)
```

Unknown pointer types (like `sqlite3*`) become `handle` values. A handle is an opaque reference that can be passed back into further C calls but cannot be inspected or modified from dgsh code.

All calls to taught functions require the `unsafe` keyword. See [Unsafe](#unsafe).

---

## Unsafe

`unsafe` is required before any call to a taught (FFI) function. Calling a taught function without `unsafe` is a compile error. The keyword signals that external, non-dgsh code is being executed.

```dgsh
unsafe result = sqlite3_open("test.db", db)
unsafe sqlite3_exec(db, "CREATE TABLE t(id INT)", void, void, void)
unsafe println("{sin(1.0)}")
```

Only taught functions require `unsafe`. Built-in functions and user-defined functions do not.

---

## Void

`void` is the null/empty literal. It represents "no value".

```dgsh
x = void
unsafe sqlite3_exec(db, "SQL", void, void, void)
```

Functions that do not contain a `return` statement return `void` implicitly.

### Nullable Typing

`void` can be assigned to any variable. The type is preserved internally:

```dgsh
x = 42       # type locked to int
x = void     # value is null, but type stays int
x = 99       # OK (int matches)
x = "hi"     # ERROR (int != string)
```

A variable starting as `void` locks its type on the first non-void assignment:

```dgsh
db = void                        # type unknown
unsafe sqlite3_open(":memory:", db)  # type locked to handle
db = void                        # still handle-typed
db = 42                          # ERROR (handle != int)
```

Type annotations lock the type immediately, even when the initial value is void:

```dgsh
x: int = void    # type is int from the start
x = "hi"         # ERROR
x = 42           # OK
```

---

## Events

Register event handlers with `on_event!!()`. Handlers fire automatically when the corresponding event occurs:

```dgsh
cleanup()
    println("cleaning up...")

on_event!!("exit", @cleanup)     # fires on normal script exit
on_event!!("cancel", @cleanup)   # fires on Ctrl+C
```

| Event | When it fires |
| --- | --- |
| `"exit"` | Script ends normally or via `exit()` |
| `"cancel"` | Ctrl+C / cancellation |

Multiple handlers can be registered for the same event. They fire in registration order.

---

## Threads

### Spawning

Use `thread()` with a lambda reference:

```dgsh
worker()
    return http_get("https://api.example.com")

t = thread(@worker)
result = wait(t)
println(result.body)
```

### Parallel Execution

```dgsh
t1 = thread(@http_get("https://api1.example.com"))
t2 = thread(@http_get("https://api2.example.com"))
t3 = thread(@http_get("https://api3.example.com"))

results = wait_all([t1, t2, t3])
```

`wait_any()` returns the first thread that finishes:

```dgsh
fastest = wait_any([t1, t2, t3])
```

---

---

## Comments and Shebang

Lines starting with `#` are comments:

```dgsh
# This is a comment
x = 42  # inline comment
```

The first line can be a shebang:

```dgsh
#!/usr/bin/env dgsh
println("Hello!")
```

---

## Operator Precedence

From lowest to highest:

| Precedence | Operators | Associativity |
| --- | --- | --- |
| 1 | `->`, `?>` (send) | Left |
| 2 | `\|\|` (logical OR) | Left |
| 3 | `&&` (logical AND) | Left |
| 4 | `\|` (bitwise OR) | Left |
| 5 | `^` (bitwise XOR) | Left |
| 6 | `&` (bitwise AND) | Left |
| 7 | `==`, `!=` (equality) | Left |
| 8 | `<`, `>`, `<=`, `>=` (comparison) | Left |
| 9 | `<<`, `>>` (shift) | Left |
| 10 | `+`, `-` (addition) | Left |
| 11 | `*`, `/`, `%` (multiplication) | Left |
| 12 | `**` (exponentiation) | **Right** |
| 13 | `..` (range) | Left |
| 14 | `!`, `-`, `~` (unary prefix) | -- |

Parentheses `()` override precedence.
