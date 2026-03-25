# FAQ and Troubleshooting

---

## Frequently Asked Questions

### What is the file extension for dgsh scripts?

`.dgsh` is the standard extension.

### Is dgsh POSIX-compatible?

No. dgsh is a completely new language, not a Bash replacement. It does not aim for POSIX compatibility. However, the experimental `-migrate` tool can help convert existing Bash scripts.

### Can I call any program from dgsh?

Yes. Any executable in your PATH can be called as a function:

```dgsh
git("status")
docker("compose", "up", "-d")
python3("script.py")
```

### How fast is dgsh compared to other languages?

dgsh has four execution modes: **Auto** (default), **TreeWalk**, **VM**, and **JIT**. Auto selects the best backend automatically. JIT compilation produces the fastest results for compute-heavy work.

Representative benchmarks (unified: fib35+primes50k+qsort3000+collatz5000):

| Language | Time |
| --- | --- |
| Zig | 0.036s |
| C# | 0.087s |
| Java | 0.094s |
| Node.js | 0.203s |
| dgsh AOT | 0.204s |
| dgsh JIT | 0.214s |
| Python | 1.384s |
| PowerShell | 7m26s |

On typical scripting workloads (loops, string ops, file processing), dgsh is 2-9x faster than Bash. On recursive and compute-heavy tasks, the JIT and AOT backends can be orders of magnitude faster. dgsh AOT and JIT are competitive with Node.js and significantly faster than Python.

### How do I choose an execution mode?

Auto mode (the default) picks the best backend for each script. You can force a specific mode with flags:

```sh
dgsh script.dgsh        # Auto (default)
dgsh --tw script.dgsh   # Force tree-walk interpreter
dgsh --vm script.dgsh   # Force VM bytecode
dgsh --jit script.dgsh  # Force JIT compilation
```

For most scripts, Auto is the right choice.

### Does dgsh work on Windows?

Yes. dgsh is cross-platform and runs on Linux, macOS, and Windows.

### How do I call C libraries?

Use the `teach` keyword to declare C functions, then call them with `unsafe`:

```dgsh
teach "double sin(double x)" from "libm.so.6" on "linux"
teach "double sqrt(double x)" from "libm.so.6" on "linux"

unsafe println("{sin(1.0)}")
unsafe println("{sqrt(2.0)}")
```

The `teach` syntax copies C header signatures directly. `unsafe` is required for every call to a taught function.

### Can I build a web server?

Yes. The `http_serve` builtin starts an HTTP server directly from dgsh:

```dgsh
handle(req)
    if req.path == "/"
        return {status = 200, body = "<h1>Hello</h1>", headers = {content_type = "text/html"}}
    if req.path == "/api/status"
        return {status = 200, body = to_json!!({ok = true}), headers = {content_type = "application/json"}}
    return {status = 404, body = "Not found"}

http_serve!!(8080, @handle)
```

No external dependencies or frameworks required.

### Are identifiers case-sensitive?

Yes, since v0.2. `myVar` and `myvar` are distinct identifiers. This applies to variable names, function names, and object field names.

### Can I use dgsh as my login shell?

dgsh is primarily a scripting language, not a full interactive shell replacement. The REPL mode works for interactive use, but it is not designed to replace Bash or Zsh as a login shell.

### How do I debug a dgsh script?

Place `debugger()` calls in your code and run with the `--debug` flag:

```dgsh
# my_script.dgsh
x = compute_something()
debugger()                # execution pauses here
println(str(x))
```

```sh
dgsh --debug my_script.dgsh
```

When execution hits `debugger()`, you get an interactive prompt where you can inspect variables, step through code, and continue execution. The `debugger()` function is always available regardless of sandbox settings.

### Can I embed dgsh in a larger application?

Yes. dgsh provides two embedding interfaces:

- A library API for direct integration
- An FFI layer (C-ABI) for calling from C, Python, Go, or any language that supports C interop

Both interfaces support sandboxing to restrict what embedded scripts can do.

### How does sandboxing work?

Sandboxing is controlled by three mechanisms:

- `BuiltinAccess` controls which system functions are available:
  - `All` -- every builtin (default)
  - `Core` -- only types, strings, collections, math, and threads
  - `None` -- no builtins at all, only user-registered functions
- `allow_exec` -- when `false`, disables `exec()`, `exec_in()`, and `env_set()`
- `allow_network` -- when `false`, disables `http_get()`, `http_post()`, `http_put()`, `http_delete()`, `download()`, and `ip()`

With `Core` access and both flags set to `false`, scripts cannot touch the filesystem, network, or spawn processes.

---

## Troubleshooting

### "Undefined variable" after assignment

Variables must be assigned before use:

```dgsh
# Wrong
println(name)          # ERROR -- name not defined

# Correct
name = "Alice"
println(name)
```

### "Type mismatch" on comparison

dgsh is type-strict. You cannot compare different types:

```dgsh
# Wrong
if x == "1"            # ERROR if x is an int

# Correct
if str(x) == "1"       # convert first
if x == int("1")       # or convert the other way
```

### "Type mismatch" on reassignment

Variables keep their type from first assignment:

```dgsh
x = 42
x = "hello"            # ERROR -- x is typed as int
```

Use `free` to change types:

```dgsh
x = 42
free x
x = "hello"            # OK
```

### Function is calling an external program instead of my function

Without `!`, executables have priority:

```dgsh
ls()                   # calls /usr/bin/ls
ls!()                  # calls YOUR ls function
ls!!()                 # calls the SYSTEM ls function
```

Use `!` to explicitly call your own function.

### "Variable is in error state"

You used `?` to catch an error, but then accessed the variable without checking:

```dgsh
x? = read("missing.txt")
println(x)             # CRASH -- x holds an error

# Correct: x? returns true when x is in an ERROR state, false when OK
if x?
    println("Error: {x?.error}")
else
    println(x)
```

### External command not found

Make sure the program is in your PATH, or use `use` to add its location:

```dgsh
use "/opt/custom/tools/mytool"
mytool("--version")
```

Or use `exec()` with a full path:

```dgsh
exec("/opt/custom/tools/mytool", ["--version"])
```

### "Cannot iterate over" error

Only lists and strings can be iterated with `for`:

```dgsh
# Wrong
for x in 42            # ERROR -- int is not iterable

# Correct
for x in [42]          # wrap in a list
for x in 1..10         # use a range
```

### EOF errors from read_line() or read_chunk()

`read_line()` and `read_chunk()` return an error (not `false`) at end-of-file. The error message contains "EOF". Use `?` error handling to detect it:

```dgsh
fh = open_file("data.txt")
line? = read_line(fh)
while !line?
    println(line)
    line? = read_line(fh)
close_file(fh)
```

Remember: `line?` returns `true` when the variable holds an error, so `!line?` means "line is OK".

The same pattern applies to `input()`, which returns an EOF error when stdin is closed.

### Script crashes on Ctrl+C without cleanup

Ctrl+C is handled by the runtime. During interactive programs started with `run()`, Ctrl+C is forwarded to the child process without terminating dgsh. In normal script execution, Ctrl+C sets a cancellation flag that stops execution at the next statement boundary. If you need cleanup, structure your code so critical operations complete before interruptible ones.

### REPL does not remember previous results

Each REPL line is evaluated independently, but variables persist throughout the session. If you need the result of the last expression, assign it to a variable:

```dgsh
>>> x = 1 + 2
>>> println(str(x))
3
```

### "Lambda already has bound args"

You cannot pass arguments to a lambda that already has bound arguments:

```dgsh
ref = @add(1, 2)
ref()                  # OK -- calls add(1, 2)
ref(3, 4)              # ERROR -- args already bound
```

Create the lambda without bound args if you want to pass them later:

```dgsh
ref = @add
ref(1, 2)              # OK
```

### Performance is slow for recursive functions

Try switching to JIT mode:

```sh
dgsh --jit script.dgsh
```

JIT compilation dramatically improves recursive workloads (e.g. fib(40) runs in 1.2s with JIT). Other options:

- Use iteration instead of recursion
- Offload to an external program with `exec()`
- Use threads for parallel work

### Multiline string has unexpected leading whitespace

The leading newline after `"""` is automatically removed, but indentation inside the string is preserved:

```dgsh
# This has leading spaces on each line:
x = """
    line 1
    line 2
"""

# This does not:
x = """
line 1
line 2
"""
```

If your multiline string is inside a function, the indentation of the string content is relative to the `"""`, not to the function body.

### exec() or env_set() fails with "disabled in sandbox mode"

These functions require `allow_exec` to be `true`. If you are embedding dgsh, make sure sandbox settings permit execution. In standalone mode, exec is enabled by default.

### Network functions fail with "disabled when network access is not allowed"

The HTTP functions and `ip()` require `allow_network` to be `true`. If you are embedding dgsh, configure the interpreter to allow network access. In standalone mode, network is enabled by default.
